# F6 — End-to-End Call Sequence Diagram

**Purpose:** Walk a concrete scenario end-to-end so reviewers see the full choreography: caller → telephony → pipeline → safety → banking → response. Uses the problem-statement scenario (Bikash: "Mero card harayo, block garnus — ani last 5 transactions pani bataunu") and threads it through every component.

**Caption (for paper):** *Figure 3. End-to-end call sequence for a code-switched, multi-intent request with a sensitive (state-changing) action. Bikash calls from a feature phone to block his lost card and request a mini-statement. The sequence demonstrates (i) telephony-edge narrowband handling, (ii) NepGlish STT + multi-intent NLU, (iii) parallel biometric verification, (iv) LLM-orchestrated tool use with explicit confirmation, (v) audit-logged banking action, and (vi) NepGlish response in the caller's register. Duress detection runs throughout but fires negative here.*

```mermaid
sequenceDiagram
  autonumber
  participant U as Bikash (Caller)
  participant GW as SIP/PSTN Gateway
  participant ORC as Orchestrator
  participant STT as STT Agent
  participant BIO as Biometric Agent
  participant DUR as Duress Agent
  participant NLU as NLU Agent
  participant LLM as LLM Core
  participant ACT as Action Agent
  participant TG as Tool Gateway
  participant CBS as Core Banking
  participant TTS as TTS Agent
  participant LOG as Audit Log

  U->>GW: Dial Sahayak hotline (PSTN)
  GW->>ORC: Call established (8 kHz, caller MSISDN)
  ORC->>TTS: "Namaste, ma Sahayak hun. Kasari\nsahayog garna sakchu?"
  TTS-->>U: Greeting (NepGlish, formal register)

  U->>GW: "Mero card harayo, please card\nband garnus — ani mero last 5\ntransactions pani bataunu."
  GW->>ORC: Audio stream (turn 1)

  par Parallel safety
    ORC->>BIO: Frame stream
    BIO-->>ORC: speaker_conf=0.91 (MSISDN match)
    ORC->>DUR: Frame stream
    DUR-->>ORC: duress_score=0.08 (low)
  and Core pipeline
    ORC->>STT: Frame stream
    STT-->>ORC: Transcript +\ndialect=KTM, register=formal
    ORC->>NLU: Transcript
    NLU-->>ORC: intents=[block_card, mini_statement]\nentities={card=primary, N=5}
  end

  ORC->>LLM: Context + intents + safety scores
  LLM-->>ORC: Plan: (1) confirm block, (2) after block\nread mini-statement

  ORC->>TTS: "Tapai ko primary card block garne?\nHajur bhannus 'ha' confirm garna."
  TTS-->>U: Confirmation prompt

  U->>GW: "Ha, block garnus."
  GW->>ORC: Audio (turn 2)
  ORC->>STT: Frame stream
  STT-->>ORC: "Ha, block garnus."
  ORC->>NLU: Transcript
  NLU-->>ORC: intent=confirm(block_card)

  ORC->>LLM: Confirmed + safety gate OK
  LLM->>ACT: call(block_card, cust_id)
  ACT->>TG: POST /card/block (AuthZ token)
  TG->>CBS: Block card primary
  CBS-->>TG: OK, new_status=BLOCKED
  TG->>LOG: audit{action, actor, conf, ts}
  TG-->>ACT: {status: BLOCKED, ref: BLK-8821}
  ACT-->>LLM: Block success

  LLM->>ACT: call(mini_statement, N=5)
  ACT->>TG: GET /txn/recent?n=5
  TG->>CBS: Fetch last 5 txn
  CBS-->>TG: Txn list
  TG->>LOG: audit{read, actor, ts}
  TG-->>ACT: txns[]
  ACT-->>LLM: Statement ready

  LLM->>TTS: "Tapai ko card block bhayo, reference\nBLK-8821. Last 5 transactions:\n..."
  TTS-->>U: Combined response (NepGlish, formal)

  U->>GW: "Dhanyabad."
  GW->>ORC: Audio (turn 3)
  ORC->>STT: Frame
  STT-->>ORC: "Dhanyabad."
  ORC->>LLM: Closing intent
  LLM->>TTS: "Swagat cha. Ramro din."
  TTS-->>U: Farewell
  ORC->>GW: End call
  ORC->>LOG: Session summary
```

**Design claims encoded:**
1. Multi-intent utterances are handled in one turn (block + mini-statement extracted together, executed sequentially with confirmation gating only the state-change).
2. Safety checks run **during** STT, not after — biometric + duress scores are ready by the time NLU finishes.
3. Every tool call produces an audit record before returning — NRB compliance baked in.
4. The LLM plans a multi-step action but surfaces **only the state-changing step** for confirmation — read-only actions don't interrupt UX.
5. Response register (formal "tapai") is carried from NLU output into TTS — the user hears the same politeness level they used.
6. Reference numbers (BLK-8821) are surfaced in the spoken reply — critical for feature-phone users who cannot see a screen.
