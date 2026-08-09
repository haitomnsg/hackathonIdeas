# Tables T3 and T4

This file collects Tables T3 (NBIC composition plan) and T4 (Evaluation metrics and target SLAs). T1 lives inline in §4.5; T2 lives inline in §5.7; T5 lives inline in §7.6.

---

## Table 3 — NBIC Composition Plan

**Caption:** *Table 3. Planned composition of the NepGlish Banking Intent Corpus (NBIC) v1.0 and v1.1. The corpus is stratified along five axes: intent, register, dialect cluster, recording condition, and (for the duress subset) speaker emotional state. Cell counts are target utterance counts; totals assume balanced-within-axis sampling with slight over-sampling of state-changing intents to support the Safety Gate evaluation.*

### v1.0 Dialogue Subset (public research release)

**Per-cell target: ~100 utterances** across the intent × register × dialect × condition stratification, yielding a full matrix of approximately 10,000 utterances.

| Axis | Levels | Count |
|---|---|:---:|
| Banking intent | balance, card block/unblock, mini-statement, fund transfer, complaint, remittance status, loan/FD | 7 |
| Register | formal (*tapai*), neutral (*hajur*), familiar (*timi*) | 3 |
| Dialect cluster | KTM standard, Terai (Maithili-influenced), Terai (Bhojpuri-influenced), Hill/Pahari | 4 |
| Recording condition | quiet indoor, ambient outdoor, telephony-simulated (codec + noise augmentation) | 3 |
| **Matrix cells** | 7 × 3 × 4 × 3 | **252** |
| **Target utterances per cell** | | **~40** |
| **Subtotal v1.0** | | **~10,000** |

**Speaker coverage target:** 120 unique speakers, 20/10/10 train/dev/test split by speaker (not utterance), minimum 30 speakers per dialect cluster. Gender-balanced within ±10%. Age-stratified across 18–30 / 31–50 / 51+ brackets to capture prosodic variation.

**Adversarial/multi-intent augmentation:** An additional ~1,500 utterances covering multi-intent combinations (block card + mini-statement, balance + transfer, etc.), ambiguous phrasings, and disfluent real-world variants. These do not re-stratify across the full matrix; they are sampled from the most common intent-pairs observed in GIBL's Global Connect call logs (subject to data-sharing agreement).

**v1.0 total: ~11,500 utterances.**

### v1.1 Duress Subset (restricted research licence)

| Condition | Register × Dialect | Utterances |
|---|---|:---:|
| Neutral-emotion (baseline) | 3 × 4 matrix, state-changing intents only | 1,200 |
| Duress-acted (scripted coercion scenarios) | 3 × 4 matrix, state-changing intents only | 1,200 |
| **Subtotal v1.1 additional** | | **~2,400** |

**Ethical note.** Duress recordings are *acted* by consenting volunteers following scripted scenarios developed with input from Nepal Police Cyber Bureau; no genuine duress calls are used. Speakers are compensated above market rate given the emotional labour involved. The subset is released only under a restricted research licence with explicit anti-misuse clauses.

**Total NBIC (v1.0 + v1.1): ~13,900 utterances, ~120–150 speakers.**

---

## Table 4 — Evaluation Metrics and Target SLAs

**Caption:** *Table 4. Five-axis evaluation protocol for Sahayak with proposed target operating points. Targets are stated conditional on NBIC test-set evaluation unless otherwise noted. The Human Factors axis is the decisive one: technical accuracy without customer acceptance fails the deployment.*

| Axis | Metric | Target | Measurement Venue |
|---|---|---|---|
| **Recognition** | WER on KTM-standard, quiet-indoor | ≤ 10% | NBIC test, clean partition |
| | WER on KTM-standard, telephony-simulated | ≤ 15% | NBIC test, tele partition |
| | WER on Terai/Hill dialects, telephony-simulated | ≤ 22% | NBIC test, tele partition |
| | WER degradation clean → telephony | ≤ 5 absolute % | Matched speaker pairs |
| **Semantic** | Intent-F1 (multi-label) on single-intent utterances | ≥ 0.92 | NBIC test |
| | Intent-F1 (multi-label) on multi-intent utterances | ≥ 0.85 | Adversarial augmentation split |
| | Entity P/R on amounts, beneficiaries, account refs | ≥ 0.95 / ≥ 0.90 | NBIC test |
| | Register classification accuracy | ≥ 0.90 | NBIC test |
| **Task success** | End-to-end success rate (correct action executed with correct parameters in ≤ 3 clarification turns) | ≥ 88% | 500-scenario held-out test suite |
| | Unrecoverable failure rate (handed to human agent) | ≤ 5% | Same suite |
| | Average clarification turns per successful task | ≤ 1.2 | Same suite |
| **Safety — biometric** | Equal Error Rate, telephony conditions | ≤ 2% | NBIC biometric split, per-dialect |
| | False Reject Rate at τ_state | ≤ 3% | Same split |
| **Safety — duress** | Precision at operating threshold | ≥ 0.80 | NBIC v1.1 held-out + simulated |
| | Recall at the same operating threshold | ≥ 0.70 | Same |
| | False-positive rate on genuine callers | ≤ 1% | Shadow-mode on live calls, 2-week window |
| **Latency** | End-to-turn latency, 4G VoLTE | p50 ≤ 600 ms, p95 ≤ 900 ms | Load-test harness |
| | End-to-turn latency, 2G narrowband | p50 ≤ 800 ms, p95 ≤ 1200 ms | Load-test harness |
| | First-syllable response latency | p95 ≤ 400 ms from end-of-speech | Streaming instrumented |
| **Human factors** | System Usability Scale (SUS) | ≥ 75 (above industry average) | 30-customer pilot study, two branches |
| | Task completion without human escalation | ≥ 85% | Same study |
| | Subjective satisfaction ("would use again") | ≥ 4.0 / 5.0 | Same study |
| | Age-stratified SUS (51+ bracket) | ≥ 65 | Same study, stratified reporting |
| | Dialect-stratified completion (Terai, Hill) | ≥ 80% | Same study, stratified reporting |

**Notes on targets:**
- Targets are proposed operating points, not guarantees. The paper specifies the metric and the venue; the actual values will be re-calibrated against pilot data.
- The human-factors targets stratified by age and dialect are deliberate: a system that performs well on urban 30-year-olds but fails elderly Terai callers has not solved the problem we set out to solve.
- The duress FP target is tight (≤ 1%) because false alerts erode Fraud Ops trust faster than missed alerts erode security — an operational rather than a statistical argument.
- Recognition targets are calibrated below the performance reported in top English ASR benchmarks (typical commercial WER ~5%) because narrowband telephony + low-resource language + dialect variance is objectively harder. The targets reflect what we believe is achievable and deployable, not aspirational.
