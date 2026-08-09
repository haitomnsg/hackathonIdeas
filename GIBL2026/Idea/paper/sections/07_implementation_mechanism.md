# 7. Implementation Mechanism

> **Status:** Draft v1. This section translates the methodology (§6) into concrete component contracts, flows, and deployment plans. Figures F3–F9 referenced here are to be produced in `paper/figures/` during the Figures pass.

Section 6 described *what* Sahayak does and *why*. Section 7 describes *how* it is built. We specify the end-to-end call flow (§7.1), the orchestrator's state machine (§7.2), the tool-use schema for the seven banking actions (§7.3), the authentication ladder (§7.4), the duress-detection pipeline and silent-alert protocol (§7.5), failure-mode handling (§7.6), the deployment topology (§7.7), and the privacy, compliance, and audit posture (§7.8).

## 7.1 End-to-End Call Flow

A complete Sahayak call comprises five phases: call establishment, greeting and profile binding, dialogue loop, tear-down, and post-call processing. The canonical sequence is shown in Figure 6; we describe each phase in prose.

**Call establishment.** The inbound call terminates at the SIP/PSTN gateway, which negotiates a media codec (G.711, AMR-NB, or Opus) with the carrier and normalizes the decoded stream to 8 kHz mono PCM. The gateway emits a `CallStart` event to the Orchestrator with the caller's MSISDN, carrier ID, codec, and a unique call reference. Within ~120 ms of call pickup, the Orchestrator performs a customer lookup against GIBL's CRM and loads the session profile: customer ID, permitted-action scope (some GIBL products restrict transfer limits), preferred language, enrolled voice biometric template, recent transaction risk flags.

**Greeting and profile binding.** The Orchestrator synthesizes a greeting via the TTS agent in the customer's preferred language register, identifies itself as Sahayak, and invites the user to speak. During the greeting, the biometric agent begins accumulating speaker confidence on the caller's first "hello" / "namaste"; a cold session accepts low-confidence reads initially and tightens as the call proceeds.

**Dialogue loop.** Each user turn runs through the per-turn pipeline (§6.2, Figure 2). Loop state is maintained by the Orchestrator state machine (§7.2). The loop terminates when either (i) the LLM Core detects an explicit farewell intent from the user, (ii) the user hangs up, (iii) an unrecoverable failure escalates to the human-agent fallback, or (iv) an idle-timeout (default 15 s) expires twice in succession.

**Tear-down.** On clean termination, the Orchestrator synthesizes a closing farewell, instructs the gateway to release the SIP session, and produces a structured `SessionSummary` event comprising the turn transcript, all tool calls and their results, final safety scores, and the audit trail.

**Post-call processing.** The session summary is persisted to the audit log (§7.8). If a duress alert fired during the call, the summary is additionally routed to the Fraud Ops console with priority. If the Safety Gate issued any fallback actions, a CRM follow-up task is created (e.g., "verify card block with customer via branch visit"). Finally, the anonymized transcript is optionally contributed to the NBIC retraining pool, subject to the customer's opt-in preference captured during KYC.

## 7.2 Orchestrator State Machine

The Orchestrator is the only stateful component in Sahayak. Its state at any instant comprises a session tuple $\sigma = (C, M, S, P, T)$ where:

- $C$ is the customer context (customer ID, permitted-action scope, language preference, risk flags).
- $M$ is the conversation memory: a rolling summary plus the last $k=6$ verbatim turns.
- $S = (b, d)$ is the pair of current safety scores — biometric confidence $b$ and duress score $d$ — each maintained as an exponentially-weighted moving average over the most recent audio window.
- $P$ is the active plan: a list of pending actions the LLM has committed to, each tagged with read-only or state-changing and with its confirmation status.
- $T$ is the current turn token: uniquely identifying the turn and the tools authorized for execution during this turn only.

The state machine has five states: `Idle`, `Listening`, `Processing`, `Acting`, `Speaking`. Transitions are event-driven: `Idle → Listening` on VAD onset; `Listening → Processing` on VAD offset; `Processing → Acting` when the LLM emits a tool call and the Safety Gate approves; `Processing → Speaking` when the LLM emits a reply without tool use or after action completion; `Acting → Speaking` on tool result; `Speaking → Listening` on barge-in or TTS completion; any state `→ Idle` on call termination.

Two invariants the state machine enforces:

1. **At most one tool call in flight at a time per session.** Parallel tool calls are serialized. This simplifies reasoning about race conditions between tool calls and safety-score updates.
2. **Every state-changing tool call passes through a fresh Safety Gate evaluation.** A prior gate approval is not cached across turns; if the user's biometric confidence drops mid-call, subsequent state changes are re-evaluated.

Figure 7 (to be produced) renders the full state machine and transition predicates.

## 7.3 Tool-Use Schema for the Seven Banking Actions

The LLM Core's tool interface is the contract between Sahayak's cognitive layer and the banking backend. Each of the seven supported actions is declared as a structured tool with a JSON schema, an authorization requirement, and a confirmation policy. We list the full set below; implementation-level validation rules are enforced at the Tool Gateway.

```jsonc
// Read-only: biometric ≥ τ_read, no explicit confirmation
{
  "name": "get_balance",
  "description": "Retrieve the current available and ledger balance for the caller's account.",
  "input_schema": {
    "account_type": { "enum": ["primary_savings", "salary", "loan", "fd"], "default": "primary_savings" }
  },
  "auth_level": "read",
  "confirmation": "none"
}

{
  "name": "get_mini_statement",
  "description": "Retrieve the last N transactions on the specified account.",
  "input_schema": {
    "account_type": { "enum": ["primary_savings", "salary"], "default": "primary_savings" },
    "n": { "type": "integer", "minimum": 1, "maximum": 10, "default": 5 }
  },
  "auth_level": "read",
  "confirmation": "none"
}

{
  "name": "get_remittance_status",
  "description": "Retrieve inbound remittance credits received by the caller, optionally filtered by sender country or time window.",
  "input_schema": {
    "sender_country": { "type": "string", "nullable": true },
    "window_days": { "type": "integer", "minimum": 1, "maximum": 90, "default": 30 }
  },
  "auth_level": "read",
  "confirmation": "none"
}

{
  "name": "get_loan_or_fd_info",
  "description": "Retrieve outstanding balance, next EMI / maturity date, and interest rate for a loan or fixed deposit.",
  "input_schema": {
    "product_type": { "enum": ["loan", "fd"] }
  },
  "auth_level": "read",
  "confirmation": "none"
}

// State-changing: biometric ≥ τ_state, duress ≤ δ_max, explicit verbal confirmation
{
  "name": "block_card",
  "description": "Block a debit or credit card belonging to the caller. Irreversible via this channel; reissue requires branch visit or mobile app.",
  "input_schema": {
    "card_id": { "enum": ["primary", "secondary", "credit"] },
    "reason": { "enum": ["lost", "stolen", "suspected_fraud", "other"] }
  },
  "auth_level": "state_change",
  "confirmation": "explicit_verbal",
  "reversible": false
}

{
  "name": "unblock_card",
  "description": "Unblock a card previously blocked as lost or stolen. Subject to risk review; may be deferred to back-office.",
  "input_schema": {
    "card_id": { "enum": ["primary", "secondary", "credit"] }
  },
  "auth_level": "state_change",
  "confirmation": "explicit_verbal"
}

{
  "name": "initiate_fund_transfer",
  "description": "Initiate a fund transfer to a registered beneficiary or new beneficiary. Amount limits apply per NRB and GIBL policy.",
  "input_schema": {
    "beneficiary_ref": { "type": "string", "description": "Saved beneficiary identifier or masked account number." },
    "amount_npr": { "type": "number", "minimum": 1, "maximum": 1000000 },
    "purpose_code": { "type": "string" }
  },
  "auth_level": "state_change",
  "confirmation": "explicit_verbal_with_readback",
  "reversible": false,
  "soft_delay_on_duress": true
}

{
  "name": "log_complaint",
  "description": "Register a formal customer complaint in the CRM.",
  "input_schema": {
    "category": { "enum": ["card", "transfer", "atm", "branch_service", "digital_banking", "other"] },
    "narrative": { "type": "string", "maxLength": 2000 }
  },
  "auth_level": "state_change",
  "confirmation": "explicit_verbal"
}
```

Two design notes on the schema.

First, the `explicit_verbal_with_readback` confirmation policy on `initiate_fund_transfer` is strictly stronger than `explicit_verbal`: before executing, Sahayak reads back the full parameters ("transferring sixty thousand rupees to Ram Bahadur at account ending 4412 — shall I proceed?") and awaits a second affirmative. Readbacks for numeric amounts are also produced in two forms — digit-by-digit and as a spoken numeral — to minimize mis-hearing.

Second, the `soft_delay_on_duress` flag on fund transfers instructs the Tool Gateway to route the action to a back-office hold queue rather than execute in real time, if and only if the session's duress score exceeded $\delta_{\max}$ at any point during the turn in which the action was issued. The caller hears the normal "transfer initiated" response; Fraud Ops reviews the transaction before release.

## 7.4 Authentication Ladder

Authentication in Sahayak proceeds in three tiers, in this order:

1. **MSISDN binding (passive).** The caller's phone number identifies the candidate customer record. This is necessary but not sufficient: SIM-swap fraud and shared-handset usage make MSISDN unreliable as a standalone factor.

2. **Voice biometric verification (passive + active).** The rolling speaker confidence $b$ is compared against the enrolled template. For read-only actions, $b \geq \tau_{\text{read}}$ suffices. For state-changing actions, $b \geq \tau_{\text{state}}$ is required. A liveness challenge ("please say today's day of the week") is inserted at the start of the first state-changing turn to defeat recorded-audio replay attacks.

3. **PIN over DTMF (fallback).** Triggered when $b < \tau_{\text{state}}$ at the moment a state-changing action is requested. The caller is prompted to key in their phone-banking PIN on the keypad; DTMF tones are decoded at the gateway and validated against GIBL's PIN vault. Three failed attempts escalate to the human-agent queue and lock state-changing tools for the remainder of the session.

The design goal of the ladder is that, for the overwhelmingly common legitimate case, the caller never experiences the fallback: the voice-first UX is preserved. The PIN fallback exists for edge cases (caller has a cold, caller is in a noisy environment, caller has never completed voice enrolment) and for the small fraction of illegitimate calls that fail biometric.

Figure 8 (to be produced) renders the full authentication state machine including the ladder and failure terminals.

## 7.5 Duress Detection Pipeline and Silent-Alert Protocol

The duress detection pipeline runs in parallel to the STT pipeline, ingesting the same 8 kHz audio stream. Its output is consumed by the orchestrator at the moment the Safety Gate evaluates a state-changing action.

**Feature extraction.** The pipeline computes, over a rolling 3-second window with 1-second hop:
- **Acoustic features.** Pitch statistics (mean, variance, tremor index), jitter, shimmer, harmonic-to-noise ratio, voice-quality descriptors, pause distribution, and speaking-rate variability — extracted with openSMILE's eGeMAPS feature set [CITE].
- **Lexical/pragmatic cues.** A lightweight classifier over the rolling transcript detects known coercion patterns: unusually formal phrasing from a normally informal caller, hedging language ("I am fine, just transfer"), unnatural urgency, mismatch between stated purpose and transferred amount.
- **Behavioural cues.** Multi-speaker detection via speaker diarization (a second voice in the background), abnormal hesitation patterns before confirmation, and deviation from the caller's historical interaction fingerprint (if available).

**Scoring.** A gradient-boosted fusion model combines the three feature channels into a scalar duress score $d \in [0, 1]$. The fusion model is trained on the NBIC duress subset augmented with cross-lingual duress corpora. The model is intentionally kept small and interpretable (approximately 200 features, GBDT) to support on-line auditability — when a duress alert fires, Fraud Ops can see the dominant contributing features.

**Threshold calibration.** The operating threshold $\delta_{\max}$ is calibrated against a held-out validation set with a cost-weighted objective: the cost of a missed duress (FN) is assigned relative to the cost of a false duress alert (FP), with the ratio set by bank risk policy. We propose a default operating point corresponding to ≤ 1% FP rate on genuine callers, with recall prioritized conditional on that constraint.

**Silent-alert protocol.** When $d > \delta_{\max}$ at the moment a state-changing action is evaluated:

1. The Tool Gateway, not the LLM, receives a side-channel instruction to soft-delay the action: route it to the Fraud Ops hold queue and return a fabricated `{status: "success"}` response to the Action Agent.
2. The Action Agent returns success to the LLM; the LLM composes the normal verbal confirmation to the caller.
3. A structured alert event is pushed to the Fraud Ops console containing the call reference, the duress score trajectory over the call, the dominant features contributing to the score, the user's MSISDN and branch, and the pending action and its parameters.
4. The Orchestrator annotates the audit log with a duress event marker.
5. Fraud Ops reviews the hold-queue item within an SLA (we propose 30 minutes for amounts below NPR 50,000; 10 minutes above). Release or reversal decisions are recorded and fed back to the duress model as labelled training data.

The critical property of this protocol is that **the caller's verbal experience is identical whether or not a duress alert fired**. A coercer listening to the call cannot distinguish a successful transfer from a silently-held one, and therefore cannot retaliate against the victim for triggering an alert.

Figure 8 (to be produced) renders the duress-alert flow.

## 7.6 Failure Modes and Graceful Degradation

A voice banking assistant will encounter component failures in production; the design must handle them predictably. Table 5 enumerates the major failure modes and Sahayak's response.

| Failure | Detection | Response |
|---|---|---|
| STT returns low-confidence transcript | STT internal confidence | LLM Core asks clarifying question in the user's language register |
| STT fails completely (e.g., network drop to ASR service) | Timeout ≥ 800 ms | Fallback to a rule-based keyword spotter; if still failing, escalate to human agent |
| NLU returns no intent | Confidence < threshold | Open-ended clarification: "I did not understand; could you say it another way?" |
| LLM Core timeout or error | Timeout ≥ 1500 ms | Canned NepGlish apology + repeat of last user utterance as a mirror-back |
| Tool call timeout (core banking slow) | Timeout per-tool (default 3 s) | Inform caller: "system is busy, please hold"; retry once; if still failing, log complaint ticket and inform caller to try later |
| Tool returns business error (e.g., insufficient funds) | Structured error code | LLM Core explains the error in natural language, suggests alternatives |
| Biometric service unavailable | Health check | Skip biometric; require PIN-over-DTMF for any state-changing action |
| Duress service unavailable | Health check | Conservative default: treat duress as "elevated"; state-changing actions are soft-delayed regardless |
| Gateway / carrier audio dropout | Silence > 8 s mid-turn | Attempt to reconnect; if the caller calls back within 5 minutes, the Orchestrator resumes from the checkpointed session state |

**Table 5.** Failure modes and Sahayak's graceful-degradation responses. The design invariant is that no failure ever causes a state-changing action to be executed with stale or missing safety signals; when in doubt, the system degrades to either a clarifying question, a human hand-off, or a deterministic refusal — never to silent execution.

## 7.7 Deployment Topology

Figure 9 (to be produced) renders the production deployment. The components are organized into three zones:

**DMZ (customer-facing).** The SIP/PSTN gateway and media server. This is the only zone exposed to carrier peering. No customer data is stored here; the media server keeps audio frames only in RAM during the call and drops them on tear-down.

**Application zone.** The Orchestrator, Core Pipeline agents (STT, NLU, LLM Core, Action, TTS), and Safety Layer agents (Biometric, Duress). These are horizontally-scalable stateless services behind a session-affinity load balancer keyed on call reference, so that all turns of a single call land on the same Orchestrator instance (state locality). The LLM Core is the largest-footprint component; for cost control, we recommend a hybrid deployment with a smaller on-premise model (e.g., Llama-3.1-70B Nepali-tuned) handling the majority of turns and a frontier API (Claude / GPT-4o) reserved for complex multi-intent or ambiguous turns, selected by an orchestrator-side router.

**Core banking zone.** The Tool Gateway (in front of core banking), the audit log, the CRM integration, the biometric template vault, and the Fraud Ops console. This zone is subject to GIBL's existing security posture (network segmentation, HSM for key material, database encryption at rest, privileged-access management). The Tool Gateway is the only application-zone service with credentials into core banking; all other components are blind to banking APIs.

**Observability.** Every component emits structured logs, Prometheus-compatible metrics, and OpenTelemetry traces correlated by call reference. Key SLI dashboards: per-turn latency (§6.3 budgets), WER proxy (STT internal confidence distribution), tool-call success rate per action, biometric FAR/FRR tracked daily, duress alert precision/recall validated against Fraud Ops labels.

## 7.8 Privacy, NRB Compliance, and Audit

Sahayak is designed for deployment within a commercial bank regulated by Nepal Rastra Bank. The compliance posture is therefore a first-class design concern, not an afterthought.

**Data handling.** Voice audio is processed in volatile memory during the call; no persistent audio recording is retained by default. If the customer has opted in (during KYC refresh) to contribute audio to NBIC retraining, the anonymized audio is transferred to a secured training store with speaker embeddings stripped and MSISDN hashed. Transcripts are persisted to the audit log in structured form, redacted of PII by a Named-Entity Recognition pass that masks account numbers, other-party names, and numeric amounts below a policy threshold.

**Authorization and authentication of the system itself.** All inter-service calls use mTLS with certificates issued from GIBL's internal PKI. The Tool Gateway enforces scope-bound short-lived tokens produced per session by the Orchestrator and signed with a rotating key held in HSM. No service has standing credentials to core banking; every tool call is authenticated *to the session*, not *to the service*.

**Audit logging.** Every state-changing tool call produces an immutable audit record comprising: call reference, caller MSISDN (hashed), customer ID, timestamp, action name, parameters, biometric confidence at time of gate evaluation, duress score at time of gate evaluation, confirmation method, tool result. Audit records are append-only, cryptographically chained, and retained for the regulatory period (7 years per current NRB guidance, to be verified during finalization).

**Regulatory touchpoints.** Voice biometric enrolment is covered under GIBL's existing KYC framework with explicit customer consent for biometric processing. NBIC corpus collection requires separate research consent, collected in-branch at the point of participation. Cross-border LLM inference (if using a frontier API) requires a data-processing agreement with the vendor and masking of personally-identifying information at the orchestrator before prompts are sent; this constraint shapes the hybrid-deployment recommendation in §7.7.

**Fraud reporting.** Duress alerts and confirmed coercion cases feed GIBL's regulatory fraud-reporting obligations to NRB's Financial Information Unit, with anonymized trend data contributed to Nepal Police's Cyber Bureau in accordance with existing reporting MoUs.

---

Sections 6 and 7 together specify Sahayak at a level of detail sufficient for a capable engineering team to begin implementation. Section 8 turns forward to what would come next — extensions and generalizations this work enables.
