# 8. Future Possible Improvements

Sahayak, as specified in Sections 6 and 7, is designed as a deployable v1 for GIBL's telephony channel. Several directions extend the system meaningfully beyond that baseline. We organize them into capability extensions (§8.1), linguistic and demographic reach (§8.2), intelligence and personalization (§8.3), channel generalization (§8.4), and research contributions the system enables (§8.5).

## 8.1 Capability Extensions

**Expanded banking action catalogue.** The v1 catalogue of seven actions covers the overwhelmingly common customer needs but can be extended along a roadmap: bill-pay initiation (electricity, water, internet), mobile top-up, standing-instruction setup and modification, ATM PIN reset, cheque-book request, loan EMI prepayment, FD creation and premature withdrawal, statement-by-email request, and branch-appointment booking. Each added action is a matter of schema authoring and back-office integration; the cognitive and safety layer generalizes without redesign.

**Outbound proactive calls.** v1 is purely inbound. Extending to outbound opens powerful use cases: low-balance alerts read aloud to feature-phone users who cannot read SMS, fraud-alert callbacks ("did you just attempt a transaction of NPR 15,000 at a merchant in Lahore?"), EMI reminders one day before due date, remittance-arrival notifications, and personalized product offers where the bank has a compliance-cleared pitch. Outbound inverts the trust model — the caller must now verify *Sahayak's* identity — and requires its own protocol (call-back verification via short code, shared-secret phrase, or mobile-banking push confirmation) which is an interesting design space in its own right.

**Co-pilot for human agents.** Rather than replacing human agents at Global Connect, Sahayak can be run in assist-mode: the agent speaks to the customer; Sahayak listens, transcribes, surfaces the relevant account context, pre-fills forms, and drafts responses the agent can approve or edit. This extension captures significant productivity gains at lower deployment risk than a fully autonomous voice channel.

## 8.2 Linguistic and Demographic Reach

**Vernacular expansion.** Sahayak's NLU and TTS are structured so that additional languages are adapter additions rather than architectural changes. Priority targets for Nepal are Maithili, Bhojpuri, Tharu, Tamang, Newar (Nepal Bhasa), Magar, and Doteli — together these cover the majority of Nepali households whose first language is not Khas-Nepali. NBIC can be extended in sister corpora (NBIC-Mai, NBIC-Bho, etc.) following the same stratification methodology.

**Sign-language video banking.** A parallel channel, rather than an extension of voice per se, would serve deaf and hard-of-hearing customers via a video-call interface with real-time Nepali Sign Language recognition and a signing avatar for responses. This is a substantial research program but shares the agent-orchestration, safety, and tool-use infrastructure built for Sahayak.

**Low-literacy and accessibility features.** Adaptive prompting based on detected caller proficiency (e.g., slower speech rate, shorter sentences, more confirmation readbacks for callers whose first two turns suggest low confidence); visual-impairment-friendly flows with tactile DTMF-only fallback for blind callers who cannot read IVR screens on any future smartphone integration; stammer-aware ASR adaptation for callers with speech disabilities.

**Women's financial agency.** A documented reality of rural and conservative-household banking in South Asia is that the account-holder (typically the husband) holds the phone, while the de facto financial manager (typically the wife) does not have an independent channel to the bank. A future Sahayak extension — under bank policy and with explicit consent — could support caller-identification of secondary authorized users on the same MSISDN, enabling scoped actions (balance, mini-statement, small within-family transfers) without requiring the primary account-holder to hand over the phone. This touches sensitive ground and requires careful policy co-design with GIBL's Risk and Legal teams.

## 8.3 Intelligence and Personalization

**Session-persistent memory and personalization.** v1 keeps memory within a single call. A future extension, subject to explicit customer consent under NRB data-protection guidance, maintains a long-lived personalized profile: the caller's frequent counterparties, usual transaction patterns, preferred confirmation level ("this caller always asks for readbacks, so always provide them"), linguistic register. Personalization meaningfully improves latency and user experience but raises privacy stakes and requires a clear customer-controlled opt-out.

**Federated fine-tuning.** The ASR, NLU, and duress models would benefit from continuous retraining on in-the-wild call data. Federated learning, where gradients rather than raw audio are aggregated, offers a principled path to improvement without centralizing raw voice data — particularly appealing in a regulated banking context.

**Behavioural baselines for fraud detection.** Over time, each customer develops a stable interaction fingerprint (typical call time-of-day, typical action mix, typical transfer beneficiaries, typical duress-feature baseline). Deviations from the baseline constitute a rich anomaly-detection signal that complements the per-call duress score. This is a longer-term contribution to fraud defence.

## 8.4 Channel Generalization

**WhatsApp and messaging continuity.** A caller who begins a conversation on a voice call but is interrupted (low battery, poor signal) should be able to resume on WhatsApp or SMS with session state preserved. This requires a channel-agnostic Orchestrator that treats the voice pipeline as one of several input/output modalities — technically a modest extension of the current design.

**Mobile app voice-within-app.** For smartphone users who prefer the app, embedding the Sahayak voice stack in-app — with wideband audio, visual supplementation of responses, and biometric strengthened by device attestation — is a natural extension. The cognitive layer and tool-use schema are shared; only the edge and TTS/STT parameters change.

**USSD bridge.** For the fraction of feature-phone users whose voice calls are prohibitively expensive, a USSD bridge allows session-style banking interactions via short codes. This is a regression from the natural-language UX but an expansion of reach; it reuses Sahayak's Tool Gateway and Safety Gate while substituting a menu-driven front-end.

## 8.5 Research Contributions the System Enables

**NBIC as an ongoing benchmark.** Released under a suitable research licence, NBIC is intended to catalyse Nepali NLP research — intent classification, entity extraction, code-switching linguistics, dialect studies, and telephony ASR — beyond our immediate system. We envision subsequent NBIC releases adding scale, modalities (multi-party calls, background-noise variants), and annotations (semantic frames, dialogue acts) under community contribution.

**Duress detection as a published sub-field.** The operational definition of duress we advance — its feature composition, its response protocol, and its evaluation methodology under banking-relevant cost structures — is, to our knowledge, under-specified in the academic literature. A publication-quality exposition of the duress-detection component, with anonymized trend data from Fraud Ops review decisions, would contribute a practical sub-field that has been largely proprietary.

**Narrowband Indic ASR benchmarks.** The 8 kHz codec-degraded training and evaluation protocol we specify can be generalized to a community benchmark for narrowband Indic ASR — a gap in current evaluation practice that disadvantages researchers targeting real-world telephony deployment.

**Cross-dialect speaker verification under channel mismatch.** Our biometric evaluation protocol (§6.7) stratified by dialect under telephony conditions is positioned to produce one of the first systematic empirical studies of this question in a South Asian language.

---

We expect that even the v1 system described in this paper will, as it meets real customer calls, surface problems we have not foreseen — new dialect variants, new coercion scripts, new failure modes at the telephony edge. The roadmap in this section is therefore a starting point, not a closed plan. The architectural commitment Sahayak makes — to modularity, to the telephony-native channel, to the safety envelope, and to the NBIC benchmark — is designed to absorb these surprises and convert them into system improvements over time.
