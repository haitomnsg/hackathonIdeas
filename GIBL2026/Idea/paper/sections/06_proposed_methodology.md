# 6. Proposed Methodology

> **Status:** Draft v1. Figure references point to files in `paper/figures/`. Citations marked as `[CITE: ...]` are placeholders for the References pass.

This section develops **Sahayak**, a telephony-native multi-agent voice banking assistant designed for the constraints articulated in Section 4. We proceed from the outside in: first the system view (6.1), then the per-turn pipeline (6.2), then the four design pillars — telephony-native handling (6.3), NepGlish linguistics (6.4), the NBIC benchmark (6.5), and the safety layer (6.6). We close with our evaluation methodology (6.7).

## 6.1 System Overview

Figure 1 presents the end-to-end architecture. Sahayak decomposes into five cooperating subsystems:

1. **Telephony Edge.** A SIP/PSTN gateway (e.g., Asterisk or FreeSWITCH) terminates the inbound call, negotiates codecs appropriate to the caller's network (G.711 on legacy PSTN, AMR-NB on 2G GSM, Opus on VoIP), and exposes a unified 8 kHz PCM frame stream plus DTMF channel to the upstream orchestrator. This isolation allows the rest of the stack to remain codec-agnostic.

2. **Voice Agent Orchestrator.** A session-scoped state machine that maintains turn state, conversation memory, safety scores, and tool-call authorization context. The orchestrator is the only component that persists across turns; every other agent is stateless with respect to a single utterance.

3. **Core Pipeline.** Five specialist agents — STT, NLU, LLM Core, Action, TTS — chained to transform an inbound audio frame into an outbound audio frame.

4. **Safety Layer.** Two parallel agents — voice biometric verification and duress detection — that consume the same audio frames as the STT agent but run independently and asynchronously. Their output is a pair of confidence scores consumed by the orchestrator as gating signals.

5. **Banking Integration.** An authenticated Tool Gateway that mediates all interaction with GIBL's core banking systems, enforces authorization scope per session, rate-limits sensitive actions, and produces immutable audit records for every call.

**Key architectural claim.** The LLM Core is never given direct credentials to core banking systems. All state-changing actions are expressed as tool calls, routed through the Tool Gateway, which independently validates the session's authorization envelope (biometric-confirmed user identity, duress score, per-action authorization scope) before executing the action. This separation means that an LLM hallucination or prompt-injection exploit cannot, by construction, move money.

## 6.2 Per-Turn Agent Pipeline

Figure 2 details the flow of a single conversational turn. We describe each stage and the decisions it encapsulates.

**Voice Activity Detection and barge-in.** Frames are fed continuously to a lightweight VAD that detects speech onset and gates downstream compute. Crucially, the VAD remains active even while Sahayak is speaking, enabling barge-in: the caller can interrupt a TTS response and the system will immediately yield. This matters in Nepal, where users frequently restate or self-correct mid-utterance.

**STT Agent.** A Nepali-tuned automatic speech recognition model adapted to 8 kHz input (details in §6.3) produces a transcript annotated with *dialect tag* (KTM / Terai / hill / indeterminate) and *orthography* (Devanagari and Latin spans preserved distinctly). The STT output is not romanized or normalized; downstream agents consume the mixed-script form directly.

**NLU Agent.** Extracts structured *intents* and *entities* from the NepGlish transcript. Critically, the NLU supports *multi-intent* utterances (e.g., "block my card *and* tell me my last five transactions") by producing a set of intent-entity bundles rather than a single top-label. It additionally emits a *register* tag (formal *tapai*, neutral *hajur*, familiar *timi*) that propagates downstream to TTS.

**Context Fusion.** The orchestrator composes a context object comprising (i) the current intents and entities, (ii) the salient portions of prior turns via a rolling summary plus verbatim recent-window memory, (iii) the user's session profile (customer ID, permitted-action scope, preferred language) retrieved once on call establishment, and (iv) the current safety scores. This composed context is the sole input to the LLM Core.

**LLM Core.** A frontier-class LLM (Claude Opus or GPT-4o in the reference implementation) with a structured system prompt and a tool-use interface. The LLM is responsible for (a) deciding turn type — chit-chat / clarification, read-only tool call, or state-changing tool call — (b) planning multi-step actions when the NLU has surfaced multiple intents, (c) composing the verbal response in the caller's register, and (d) deciding when to request clarification rather than act on a low-confidence intent.

**Action Router and Safety Gate.** If the LLM emits a tool call, the orchestrator applies the Safety Gate. Read-only tool calls (balance, mini-statement, remittance status, loan/FD inquiry) require a biometric confidence above a low threshold $\tau_{\text{read}}$; calls that fall below $\tau_{\text{read}}$ are still served but flagged in the audit log and capped in information disclosure (e.g., balance rounded, transaction counterparties redacted). State-changing tool calls (card block/unblock, fund transfer, complaint logging) require *all three* of (i) biometric confidence above a strict threshold $\tau_{\text{state}} > \tau_{\text{read}}$, (ii) duress score below threshold $\delta_{\max}$, and (iii) an explicit affirmative verbal confirmation in the most recent turn. Failure modes cascade deterministically: a biometric shortfall triggers a PIN-over-DTMF fallback; a duress shortfall silently alerts Fraud Ops while continuing the conversation normally; missing confirmation simply asks for it.

**TTS Agent.** A Nepali TTS model tuned for telephony-band output synthesizes the LLM's textual reply. The register tag carried from NLU selects the appropriate morphological variant (e.g., *bhannus* vs *bhana*), and a prosody conditioning vector derived from the caller's own speech is used to match speaking rate — slower for rural and elderly callers, natural for urban callers.

## 6.3 Telephony-Native Design

The single most consequential design decision in Sahayak is the commitment to narrowband 8 kHz telephony as the primary audio channel rather than the 16 kHz studio-quality audio assumed by most modern ASR systems. We justify this choice and describe how the pipeline adapts.

**Why narrowband.** Section 4.2 established that the target users are predominantly on 2G networks and feature phones, where the media path is constrained to G.711 or AMR-NB codecs at 8 kHz sample rate. Upsampling to 16 kHz before recognition introduces artefacts without restoring information; worse, it makes the training/inference distribution mismatch (clean 16 kHz training data, lossy upsampled 8 kHz inference input) the dominant source of recognition error.

**ASR adaptation.** We propose fine-tuning a Whisper-medium (or IndicWhisper) checkpoint on a synthesized 8 kHz Nepali/NepGlish corpus constructed by: (a) downsampling existing 16 kHz Nepali ASR datasets (OpenSLR-54, IIT Bombay NPT, Common Voice Nepali) [CITE], (b) passing them through a codec-simulation pipeline that applies G.711 µ-law and AMR-NB compression followed by decompression, (c) augmenting with ambient noise representative of Nepali telephony environments — two-wheeler traffic, bazar crowds, tea-shop ambience, domestic background — sourced from field recordings. The model learns to recognize speech as it actually arrives over the wire, not as it would sound in a quiet lab.

**Dialect adaptation.** A lightweight adapter head [CITE: LoRA] is trained per-dialect (KTM, Terai-Maithili-influenced, Terai-Bhojpuri-influenced, Hill-Pahari) on the NBIC dialect subset (§6.5). At inference time, a short dialect-ID classifier — trained on the first two seconds of audio — selects the adapter. This avoids the capacity waste of a single monolithic model and enables per-region iteration.

**Latency budget.** Live conversation imposes a hard ceiling: the end-of-speech to start-of-response latency should not exceed ~900 ms for natural turn-taking [CITE: conversational latency literature]. Allocating this across the pipeline: VAD endpointing ~150 ms, STT ~250 ms, NLU ~50 ms, LLM Core ~300 ms (streaming first-token), TTS first-chunk ~150 ms. Budgets are enforced via streaming at every stage — the STT streams partial hypotheses, the LLM streams tokens, the TTS synthesizes in chunks — so that the caller hears the first syllable of Sahayak's reply within 300-400 ms of finishing their sentence.

## 6.4 NepGlish Handling Strategy

Handling NepGlish requires abandoning several assumptions that standard multilingual NLP inherits from monolingual text processing.

**Mixed-script tokenization.** The STT transcript may contain Devanagari and Latin script in the same sentence. Rather than forcing normalization to either script — which discards meaning — we preserve both and tokenize with a script-aware BPE vocabulary trained jointly over Devanagari and Latin Nepali text. Each token carries a script tag consumed by downstream components.

**Lexical transliteration awareness.** The same word may legitimately appear in either script in NepGlish (*"balance"* vs *"ब्यालेन्स"*, *"transfer"* vs *"ट्रान्सफर"*). We maintain a curated transliteration-equivalence lexicon for banking terms so that entity extraction and intent matching treat these as the same token.

**Code-switch robustness at NLU.** The NLU model is a span-labelling transformer trained on code-switched NepGlish banking utterances (the core of the NBIC corpus, §6.5). Unlike typical intent classifiers that assume a monolingual input, our NLU is explicitly trained on utterances where language boundaries fall mid-sentence, mid-entity, and mid-clause.

**Register and politeness.** The NLU emits a register tag along three values: *formal* (dominant use of *tapai*, high honorific verb inflections), *neutral* (dominant use of *hajur* or second-person-avoidance), and *familiar* (use of *timi* or *ta*). This tag is carried end-to-end: the LLM Core receives it as part of the system prompt context, and the TTS agent selects morphological variants accordingly. An elderly caller who uses *tapai* will never be addressed by Sahayak in *timi*.

**Dialect response calibration.** A Terai caller whose transcript is tagged as Maithili-influenced will receive a response whose prosody is conditioned on Terai TTS samples, not Kathmandu-standard. The assistant *matches*, rather than *imposes*, a dialect.

## 6.5 The NepGlish Banking Intent Corpus (NBIC)

A central limitation of the current research landscape (Section 5) is the absence of a public benchmark for code-switched Nepali banking dialogue. We propose the construction of **NBIC** as a first-class artefact of this work, intended for public release alongside the paper.

**Composition.** NBIC comprises approximately 12,000 spoken utterance-transcription pairs stratified across:

- **7 banking intents:** balance inquiry, card block/unblock, mini-statement request, fund transfer, complaint logging, remittance status, loan/FD inquiry.
- **3 registers:** formal (*tapai*), neutral (*hajur*), familiar (*timi*).
- **4 dialect clusters:** Kathmandu standard, Terai (Maithili-influenced), Terai (Bhojpuri-influenced), Hill/Pahari.
- **3 recording conditions:** quiet indoor, ambient outdoor (bazar/traffic), and telephony-simulated (codec-degraded).
- **2 authentic-fraud conditions:** neutral-emotion and simulated-duress acted utterances for the duress-detection subset (§6.6).

**Collection methodology.** Utterances are elicited from volunteer GIBL account holders (with consent and anonymization) across pilot branch locations in the four dialect regions. Each participant is given a scenario card in their preferred language and asked to speak naturally as though calling the bank. Transcribers fluent in each dialect produce mixed-script transcripts following an annotation guideline we publish alongside the corpus.

**Annotation schema.** Each utterance is annotated with (i) mixed-script transcript, (ii) intent label set (allowing multi-intent), (iii) entity spans, (iv) register tag, (v) dialect tag, (vi) recording-condition tag, and (vii) for the duress subset, an emotion label.

**Planned releases.** NBIC v1.0 at paper publication contains the dialogue subset; NBIC v1.1 adds the duress subset under a more restrictive research license.

Table 3 (to be produced) summarizes the target composition in detail.

## 6.6 The Safety Layer

The safety layer is what separates Sahayak from a general-purpose voice assistant that happens to speak to a bank. It comprises voice biometric verification, duress detection, and an escalation/fallback state machine.

**Voice biometric verification.** On first customer enrolment (performed in-branch during KYC refresh), three 30-second voice samples are captured under realistic phone conditions and encoded as speaker embeddings using an ECAPA-TDNN encoder [CITE] fine-tuned on Nepali speech. At call time, the caller's MSISDN is used to look up the enrolled embedding, and the live audio is continuously scored against it producing a rolling *speaker confidence* in $[0, 1]$. A short challenge-response liveness prompt ("please say your date of birth in your own words") defeats recorded-audio replay attacks. The two thresholds $\tau_{\text{read}}$ and $\tau_{\text{state}}$ are empirically calibrated (§6.7) to balance false-reject rate against false-accept rate under the bank's risk tolerance.

**Duress detection.** This is the novel safety component of Sahayak. The duress agent ingests the same 8 kHz audio stream and produces a *duress score* in $[0, 1]$ combining three channels of evidence:

1. **Prosodic features.** Pitch tremor, jitter, shimmer, abrupt pause distribution, and speaking-rate instability, modelled via a lightweight recurrent classifier trained on the NBIC duress subset and augmented with cross-lingual duress corpora [CITE].
2. **Lexical/pragmatic cues.** Detection of forced-compliance scripts that Nepal Police Cyber Bureau have documented in recent cases — specific phrasings, unnatural transaction amounts, reluctance to engage in small talk, and resistance to clarification questions.
3. **Behavioural timing.** Abnormal hesitation before confirming a transfer, multiple backgrounded voices detected by speaker diarization, or inconsistency between the caller's stated reason and the action requested.

When the duress score exceeds $\delta_{\max}$, the system does **not** terminate the call or refuse the transaction overtly — that would endanger a caller under physical threat. Instead it (a) silently pushes a structured alert to GIBL's Fraud Ops console including the call reference and scored evidence, (b) soft-delays any state-changing action by routing it to a back-office hold queue rather than executing in real time, and (c) continues the verbal dialogue as though the action has succeeded, so that a coercer listening in hears the expected response. The design philosophy is that the assistant *protects* the caller without *exposing* the protection.

**Fallback authentication.** A biometric verification failure (below $\tau_{\text{state}}$) triggers a PIN-over-DTMF fallback: the caller is asked to key in their phone-banking PIN on the keypad. DTMF tones are robust to narrowband compression and do not depend on speech recognition. After three failed PIN attempts the call is referred to a human agent. This ladder — voice-first, PIN second, human third — preserves the voice-native UX for the overwhelmingly common legitimate case while providing a deterministic safety net.

## 6.7 Evaluation Methodology

Even though this paper proposes rather than reports empirical results, we specify in detail the evaluation protocol under which Sahayak should be assessed. The protocol is organized around five axes, summarized in Table 4.

**Recognition accuracy.** Word Error Rate (WER) on NBIC dev and test splits, stratified by dialect, register, and recording condition. Targets: WER ≤ 15% on Kathmandu-standard clean, ≤ 22% on Terai/Hill dialects telephony-simulated.

**Semantic accuracy.** Multi-intent F1 on NBIC (measuring correct extraction of all intents in multi-intent utterances, not just the top one); entity-level precision/recall for numerics (amounts), names (transfer recipients), and account references.

**Task success.** End-to-end success rate over a held-out 500-scenario test set covering all 7 banking actions in single-intent, multi-intent, ambiguous, and adversarial variants. A scenario is "successful" if the correct action is executed, with correct parameters, in at most three turns of clarification.

**Safety axis.** For biometrics, Equal Error Rate (EER) with per-dialect breakdown; for duress detection, precision and recall at the operating point corresponding to ≤ 1% false-positive rate on genuine callers (false duress alerts erode trust more than missed detections do at the margin).

**Latency axis.** End-to-turn latency distribution (p50, p95, p99) under three network profiles: 2G narrowband, 4G VoLTE, and high-quality VoIP. SLA targets in §6.3.

**Human factors.** A usability study at two GIBL branches with 30 customers spanning urban/rural and smartphone/feature-phone, measuring System Usability Scale (SUS), task-completion without human agent escalation, and per-caller subjective satisfaction. This is the decisive axis: a technically accurate assistant that frustrates callers fails its purpose.

---

This concludes the methodology. Section 7 translates these design commitments into concrete implementation mechanisms, sequence flows, and deployment architecture.
