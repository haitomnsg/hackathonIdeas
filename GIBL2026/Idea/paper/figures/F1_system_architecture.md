# F1 — High-Level System Architecture

**Purpose:** Show how a phone call from any handset in Nepal reaches Sahayak, flows through the AI stack, touches core banking, and returns — with the safety layer watching in parallel.

**Caption (for paper):** *Figure 1. Sahayak end-to-end architecture. A caller on any phone (feature phone, smartphone, landline) reaches Sahayak via the PSTN/SIP telephony gateway. The Voice Agent Orchestrator coordinates the STT → NLU → LLM Core → Action → TTS pipeline over narrowband 8 kHz audio. A parallel Safety Layer (voice biometric verification + duress detection) runs on every inbound frame and can halt or gate downstream actions. All state-changing banking actions are executed through an authenticated Tool Gateway that enforces NRB compliance, audit logging, and core-banking API contracts.*

```mermaid
flowchart LR
  subgraph CALLER["Caller Channel (any phone)"]
    FP["Feature Phone\n(2G, narrowband)"]
    SP["Smartphone\n(VoLTE / VoIP)"]
    LL["Landline / PSTN"]
  end

  subgraph TELE["Telephony Edge"]
    SIP["SIP / PSTN Gateway\n(Asterisk / FreeSWITCH)"]
    MEDIA["Media Server\n8 kHz stream + DTMF"]
  end

  subgraph ORCH["Voice Agent Orchestrator"]
    SM["Session State Machine\n(turn, context, policy)"]
    ROUTE["Agent Router\n(tool-use decisions)"]
  end

  subgraph PIPE["Core Pipeline"]
    STT["STT Agent\nNepali/NepGlish ASR\n(fine-tuned Whisper, 8 kHz)"]
    NLU["NLU Agent\nIntent + Entity\n(IndicNLP + custom NepGlish)"]
    LLM["LLM Core\nContext + Tool-use\n(Claude / GPT-4o)"]
    ACT["Action Agent\nBanking Tool Executor"]
    TTS["TTS Agent\nNepGlish Voice Synthesis"]
  end

  subgraph SAFE["Safety Layer (parallel)"]
    BIO["Voice Biometric Agent\nSpeaker Verify + Liveness"]
    DUR["Duress Detection Agent\nProsody + Stress + Coercion"]
    FALL["Fallback Auth\nPIN over DTMF"]
  end

  subgraph BANK["GIBL Core Banking"]
    TOOL["Tool Gateway\n(AuthN/Z + Audit + Rate Limit)"]
    CBS["Core Banking System\n(accounts, cards, txn)"]
    REM["Remittance System"]
    CRM["Complaint / CRM"]
    ALERT["Fraud Ops Console\n(silent duress alert)"]
  end

  subgraph DATA["Knowledge & Memory"]
    NBIC["NBIC Corpus\n(intent + dialect)"]
    KB["Product KB\n(rates, FAQs)"]
    SESS["Session Memory\n(multi-turn context)"]
    AUDIT["Audit Log\n(NRB compliance)"]
  end

  FP & SP & LL --> SIP --> MEDIA
  MEDIA -->|audio frames| STT
  MEDIA -->|audio frames| BIO
  MEDIA -->|audio frames| DUR
  MEDIA <-->|DTMF| FALL

  STT --> NLU --> SM
  SM <--> LLM
  LLM <--> ROUTE
  ROUTE -->|tool call| ACT
  ACT --> TOOL
  TOOL --> CBS & REM & CRM
  ACT -->|result| LLM
  LLM --> TTS --> MEDIA

  BIO -.->|identity\nconfidence| SM
  DUR -.->|duress\nscore| SM
  FALL -.->|PIN verified| SM
  SM -.->|silent alert| ALERT

  SM <--> SESS
  LLM <--> KB
  NLU <--> NBIC
  TOOL --> AUDIT
```

**Key design claims encoded here (for Methodology prose):**
1. The caller channel is phone-agnostic — no assumption of smartphone, app, or data.
2. Safety Layer runs in **parallel** with the main pipeline, not in series — duress/biometric signals gate state changes without blocking dialogue.
3. The LLM never directly touches the banking APIs — all state changes route through an authenticated **Tool Gateway** (audit, rate limit, AuthZ).
4. Session memory is centralized at the Orchestrator so any agent can reference prior turns.
5. NBIC is a first-class artifact, not buried in training data — it powers the NLU agent and can be published as an independent contribution.
