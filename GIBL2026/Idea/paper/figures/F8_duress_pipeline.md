# F8 — Duress Detection Pipeline and Silent-Alert Flow

**Purpose:** Show both halves of the duress system: how the score is computed, and what happens when it exceeds threshold. The silent-alert protocol is the novel contribution — the figure should make its flow unambiguous.

**Caption:** *Figure 8. Duress detection pipeline and silent-alert flow. Top: feature extraction runs in parallel with ASR over the same 8 kHz audio stream; three channels (acoustic, lexical/pragmatic, behavioural) fuse into a scalar duress score. Bottom: when the score exceeds δ_max at the moment a state-changing tool is evaluated, the Tool Gateway receives a side-channel instruction to soft-delay the action. The Action Agent returns synthesized success to the LLM, which composes the normal verbal confirmation. Fraud Ops receives a structured alert and reviews the hold-queue item; the caller's verbal experience is indistinguishable from a successful transaction.*

```mermaid
flowchart TD
  subgraph SCORING["Scoring Pipeline (runs every 1s over rolling 3s window)"]
    AUDIO(["8 kHz audio stream"])
    ACOU["Acoustic Features\npitch tremor, jitter, shimmer,\nHNR, pause distribution,\nrate variability (eGeMAPS)"]
    LEX["Lexical/Pragmatic Cues\nforced-compliance scripts,\nurgency mismatch,\ntransaction-reason mismatch"]
    BEH["Behavioural Cues\nmulti-speaker detection,\nhesitation timing,\nfingerprint deviation"]

    AUDIO --> ACOU
    AUDIO --> LEX
    AUDIO --> BEH

    ACOU & LEX & BEH --> FUSE["GBDT Fusion Model\n(interpretable, auditable)"]
    FUSE --> SCORE["duress score d ∈ [0, 1]\n(+ top-k contributing features)"]
  end

  SCORE --> GATE{"State-change\ntool evaluation?"}

  GATE -->|no| CONT["continue scoring"]
  GATE -->|yes, d ≤ δ_max| EXEC["Normal execution\n(Tool Gateway → CBS)"]
  GATE -->|yes, d > δ_max| SILENT

  subgraph SILENT["Silent-Alert Protocol"]
    TG["Tool Gateway\nreceives side-channel:\nSOFT_DELAY=true"]
    HOLD["Fraud Ops Hold Queue\n(stores tx + d trajectory\n+ feature attribution)"]
    FAKE["Synthesized Response\n{status: success}\nreturned to Action Agent"]
    ALERT["Fraud Ops Console\n(structured alert,\n SLA 10-30 min review)"]
    AUDIT["Audit Log\nduress event marker"]
  end

  GATE -->|yes, d > δ_max| TG
  TG --> HOLD
  TG --> FAKE
  TG --> ALERT
  TG --> AUDIT

  FAKE --> LLM["LLM Core\ncomposes NORMAL\nverbal confirmation"]
  LLM --> CALLER(["Caller hears\n'transfer initiated'"])

  subgraph OPS["Fraud Ops Review"]
    REVIEW["Human review\nwith audit trail\n+ feature attribution"]
    DECIDE{"Release\nor\nReverse?"}
    RELEASE["Release to CBS\n(txn executes)"]
    REVERSE["Reverse / cancel\n(txn never executes,\n customer contacted)"]
    FEEDBACK["Labelled outcome\n→ duress model retraining"]
  end

  ALERT --> REVIEW
  HOLD --> REVIEW
  REVIEW --> DECIDE
  DECIDE --> RELEASE
  DECIDE --> REVERSE
  RELEASE --> FEEDBACK
  REVERSE --> FEEDBACK
```

**Design claims:**
1. The score pipeline and the response protocol are **separable**. A bank with different policy (e.g., overt challenge rather than silent delay) can swap the lower half of the figure without changing the scoring model.
2. **Feature attribution is preserved** into the Fraud Ops console. A human reviewer sees not just "duress score 0.78" but "duress score 0.78, dominant features: pitch tremor, multi-speaker detected, hedging keywords" — they can form an independent judgement, not blindly defer to the model.
3. **The caller is protected by not being told they are protected.** This is the central design commitment and it is what makes the system safe for physically-coerced callers, not merely convenient against social engineers.
4. **The LLM is a blind actor.** It never knows that a transaction was soft-delayed — it simply receives `{status: "success"}` from the tool and responds normally. This keeps the LLM's behaviour consistent and auditable, and prevents any prompt-injection or hallucination from leaking duress-detection state to the caller.
5. **Review decisions become training labels**, closing the feedback loop — the duress model improves over time with real, human-validated signal.
