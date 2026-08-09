# F7 — Authentication State Machine

**Purpose:** Make the 3-tier authentication ladder deterministic and inspectable. The committee should be able to trace every path a caller can take and see that Sahayak never executes a state-changing action with stale or missing authentication.

**Caption:** *Figure 7. Authentication state machine. A session enters at Unauthenticated on call pickup. MSISDN binding identifies a candidate customer; biometric scoring proceeds continuously in the background. Read-only actions are served as soon as biometric exceeds τ_read (with disclosure caps if confidence is low). State-changing actions require biometric ≥ τ_state; on shortfall the caller is routed through PIN-over-DTMF, and on further failure to a human agent. Every transition into or out of State-Change-Authorized is logged.*

```mermaid
stateDiagram-v2
    [*] --> Unauthenticated : call established

    Unauthenticated --> MSISDN_Bound : CRM lookup succeeds
    Unauthenticated --> HumanAgent : no matching customer

    MSISDN_Bound --> ReadAuthorized : b ≥ τ_read
    MSISDN_Bound --> ReadLimited : b < τ_read (capped disclosure)

    ReadLimited --> ReadAuthorized : b rises above τ_read
    ReadAuthorized --> ReadLimited : b drops below τ_read

    state "State-Change Request" as SCR
    ReadAuthorized --> SCR : LLM emits state-change tool
    ReadLimited --> SCR : LLM emits state-change tool

    SCR --> StateAuthorized : b ≥ τ_state AND d ≤ δ_max AND confirmed
    SCR --> StateSoftDelayed : b ≥ τ_state AND d > δ_max AND confirmed
    SCR --> LivenessChallenge : b ≥ τ_state AND liveness not yet done
    SCR --> PIN_Fallback : b < τ_state

    LivenessChallenge --> StateAuthorized : challenge passed, d ≤ δ_max
    LivenessChallenge --> StateSoftDelayed : challenge passed, d > δ_max
    LivenessChallenge --> PIN_Fallback : challenge failed

    PIN_Fallback --> StateAuthorized : PIN correct, d ≤ δ_max
    PIN_Fallback --> StateSoftDelayed : PIN correct, d > δ_max
    PIN_Fallback --> PIN_Fallback : incorrect, attempts < 3
    PIN_Fallback --> HumanAgent : 3 failed attempts

    StateAuthorized --> ReadAuthorized : action executed, session continues
    StateSoftDelayed --> ReadAuthorized : action queued, dialogue continues\n(caller hears success)

    HumanAgent --> [*] : handed off
    ReadAuthorized --> [*] : call ends
    ReadLimited --> [*] : call ends
```

**Design claims:**
1. **Unauthenticated never leads directly to state change.** Every path to `StateAuthorized` or `StateSoftDelayed` passes through biometric evaluation and explicit confirmation.
2. **Read-limited is a first-class state.** A caller whose biometric is inconclusive is not refused service — they receive capped information (rounded balance, redacted counterparty names). This preserves UX for cold sessions and noisy environments.
3. **Liveness challenge is a one-shot per session.** Once passed, it is not reissued for subsequent state changes. This keeps the UX smooth for multi-action sessions.
4. **Duress does not terminate the call.** The `StateSoftDelayed` branch returns to `ReadAuthorized` exactly like `StateAuthorized` would, and the caller hears the same verbal confirmation. Only the back-office knows the transaction is on hold.
5. **PIN fallback caps at 3 attempts.** No unbounded retry loop; after 3 the session is frozen for state-changes and handed to a human.
