# F2 — Agent Pipeline (per-turn processing)

**Purpose:** Zoom into what happens on every conversational turn. Shows the data flow, the agents involved, the decision points, and where the safety layer intervenes.

**Caption (for paper):** *Figure 2. Per-turn agent pipeline. Each user utterance is processed by the core pipeline (STT → NLU → LLM Core → Action Router → TTS) while the Safety Layer consumes the same audio frames in parallel. The LLM Core decides between three turn types: (a) clarification/chit-chat (no tool call), (b) information tool call (read-only), or (c) state-changing tool call (gated by explicit confirmation + biometric/duress checks). Dashed arrows indicate control signals; solid arrows indicate data.*

```mermaid
flowchart TD
  START(["Audio Frame In\n8 kHz PCM"])

  START --> VAD["Voice Activity\nDetection"]
  VAD -->|speech| STT["STT Agent\nWhisper-NepGlish-8k\n+ dialect adapter"]
  VAD -->|silence| WAIT["Wait / barge-in listener"]

  START -.->|parallel| BIO["Biometric Agent\nspeaker embedding\n+ liveness"]
  START -.->|parallel| DUR["Duress Agent\nprosody + stress\n+ keyword cues"]

  STT --> TEXT["Transcript\n(NepGlish, Devanagari+Latin)"]
  TEXT --> NLU["NLU Agent\nintent + entities\n+ register + dialect tag"]

  NLU --> CTX["Context Fusion\nprior turns + user profile\n+ session memory"]
  CTX --> LLM["LLM Core\nreasoning + planning"]

  BIO -.->|conf score| LLM
  DUR -.->|duress score| LLM

  LLM --> DECIDE{"Turn Type?"}

  DECIDE -->|chit-chat /\nclarify| RESP1["Compose reply\n(no tool)"]
  DECIDE -->|read-only\ntool| TOOL_R["Tool: balance,\nmini-statement,\nremittance status,\nloan/FD inquiry"]
  DECIDE -->|state-change\ntool| GATE{"Safety Gate"}

  GATE -->|biometric OK\n+ duress OK\n+ user confirmed| TOOL_W["Tool: card block/unblock,\nfund transfer,\ncomplaint logging"]
  GATE -->|biometric fail| FALLBACK["Escalate:\nPIN over DTMF"]
  GATE -->|duress high| SILENT["Silent alert to\nFraud Ops +\nsoft-delay txn"]
  GATE -->|user not\nconfirmed| CONFIRM["Ask explicit\nconfirmation"]

  FALLBACK -->|PIN ok| TOOL_W
  FALLBACK -->|PIN fail| DENY["Deny + log"]
  CONFIRM --> LLM

  TOOL_R --> RESULT["Tool Result"]
  TOOL_W --> RESULT
  SILENT --> RESULT
  RESULT --> LLM2["LLM Core\ncompose response\nin user's register"]

  RESP1 --> TTS
  LLM2 --> TTS["TTS Agent\nNepGlish synthesis\n8 kHz output"]
  DENY --> TTS

  TTS --> OUT(["Audio Frame Out"])

  CTX <--> MEM[("Session Memory")]
  NLU <--> NBIC[("NBIC")]
  TOOL_R --> GW[("Tool Gateway\n→ Core Banking")]
  TOOL_W --> GW
```

**Design claims encoded:**
1. **Three turn types** — explicit taxonomy lets us reason about safety: only state-changing turns pass through the Safety Gate.
2. **Barge-in supported** — VAD runs continuously so the user can interrupt TTS (critical for Nepali users who may repeat themselves).
3. **Confirmation is a turn, not a flag** — the LLM goes back through the loop after asking "do you confirm?" rather than having a side-channel confirmation.
4. **Duress does not halt the call** — it silently alerts Fraud Ops and soft-delays the transaction; the caller continues to hear a normal dialogue (coercer doesn't know).
5. **PIN-over-DTMF is only invoked on biometric failure**, keeping voice-first as the primary UX.
6. **Register + dialect tags flow forward** to TTS so the response matches the caller's speech style (tapai vs timi, Kathmandu vs Terai prosody).
