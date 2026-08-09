# F9 — Deployment Topology

**Purpose:** Show the production deployment with clear security zones and the hybrid LLM routing strategy. The committee should see that Sahayak slots into GIBL's existing security posture rather than forcing a re-architecture.

**Caption:** *Figure 9. Deployment topology. Three security zones: the DMZ hosts the carrier-facing telephony edge; the Application zone hosts the Orchestrator, stateless agents, and safety models; the Core Banking zone hosts the Tool Gateway and the bank's systems of record. A hybrid LLM router directs most turns to an on-premise Nepali-tuned open model (Llama-3.1-70B or equivalent) and reserves frontier API calls (Claude / GPT-4o) for complex or ambiguous turns, with PII masking at the egress point for cross-border requests. mTLS, scope-bound tokens, and per-session signing keys enforce that no component can call core banking without explicit authorization.*

```mermaid
flowchart TB
  subgraph DMZ["DMZ (carrier-facing)"]
    SIP["SIP/PSTN Gateway\n(Asterisk / FreeSWITCH)"]
    MEDIA["Media Server\n8 kHz PCM in RAM only"]
  end

  subgraph APP["Application Zone (stateless, horizontal)"]
    LB["Session-affinity LB\nkey = call_ref"]
    ORC["Orchestrator\n(stateful session)"]
    STT["STT Agent"]
    NLU["NLU Agent"]
    ROUTER["LLM Router"]
    LLM_LOCAL["Local LLM\nLlama-3.1-70B Nepali-tuned\n(GPU cluster on-prem)"]
    LLM_FRONTIER["Frontier API\nClaude / GPT-4o\n(PII-masked egress)"]
    ACT["Action Agent"]
    TTS["TTS Agent"]
    BIO["Biometric Agent"]
    DUR["Duress Agent"]
    PIIMASK["PII Mask\n(egress-only)"]
  end

  subgraph CORE["Core Banking Zone"]
    TG["Tool Gateway\n+ AuthZ + Rate Limit + Audit"]
    CBS["Core Banking System"]
    CRM["CRM"]
    VAULT["Biometric Template Vault\n(HSM-backed)"]
    PIN["PIN Vault\n(HSM-backed)"]
    AUDITDB["Audit Log DB\n(append-only, chained)"]
    FRAUDOPS["Fraud Ops Console"]
  end

  subgraph OBS["Observability"]
    METRICS["Prometheus\n+ Grafana"]
    TRACES["OpenTelemetry\n(correlated by call_ref)"]
    LOGS["Structured Logs"]
  end

  SIP <--> MEDIA
  MEDIA <-->|8kHz frames + DTMF| LB
  LB --> ORC
  ORC <--> STT & NLU & ACT & TTS
  ORC --> BIO & DUR
  ORC --> ROUTER
  ROUTER -->|simple/common| LLM_LOCAL
  ROUTER -->|complex/ambig| PIIMASK
  PIIMASK -->|masked prompt| LLM_FRONTIER

  ACT -->|mTLS + session token| TG
  TG --> CBS & CRM
  TG --> AUDITDB
  BIO <-->|template lookup| VAULT
  ORC -->|PIN check| PIN
  DUR -.->|alert| FRAUDOPS

  ORC & STT & NLU & LLM_LOCAL & ACT & TTS & BIO & DUR & TG -.-> METRICS
  ORC & STT & NLU & LLM_LOCAL & ACT & TTS & BIO & DUR & TG -.-> TRACES
  ORC & STT & NLU & LLM_LOCAL & ACT & TTS & BIO & DUR & TG -.-> LOGS
```

**Design claims:**
1. **Three zones mapped to three trust levels.** DMZ holds no customer data; Application zone is stateless with session-scoped tokens; Core Banking zone is the only place sensitive data rests. This is standard for banking infrastructure and Sahayak respects it.
2. **Hybrid LLM for cost control.** Most turns are handled on-premise with no cross-border data transfer. Only the complex tail — typically <15% of turns in our latency budget — reaches a frontier API, and only with PII masked at egress. This balance is where the latency/cost/compliance triangle is actually resolvable in Nepal today.
3. **mTLS + scope-bound tokens** means no service holds standing credentials. Even a compromised Agent cannot move money — only the Tool Gateway can, and only against a fresh, session-signed token.
4. **Audit log is append-only and chained.** Tamper-evident in the standard sense; every state-changing action is traceable to the exact biometric and duress scores at the time of evaluation.
5. **Observability is correlated by `call_ref`.** One identifier threads metrics, traces, and logs — critical for post-incident investigation of any single call.
