# Sahayak — Master Paper Outline

**Working title:** Sahayak: A Telephony-Native Multi-Agent Voice Banking Assistant for NepGlish Speakers

**Three pillars (must appear in every section):**
1. Telephony-native narrowband pipeline (8kHz, feature-phone accessible)
2. NepGlish + dialect robustness + NBIC benchmark contribution
3. Safety stack — voice biometrics + duress/coercion detection

**Banking actions (7):** balance, card block/unblock, mini-statement, fund transfer, complaint logging, remittance status, loan/FD inquiry.

**Positioning:** 24/7 AI layer replacing/augmenting GIBL's human-operated Global Connect hotline.

---

## Section Map

### 1. Cover Letter
- Team intro (KU, 3 members, AI background)
- Why this track, why this angle
- One-paragraph value proposition to GIBL

### 2. Title Page
- Title, authors, affiliations, track, date

### 3. Abstract (~250 words)
- Problem hook: financial inclusion gap via telephony
- Gap: existing voice-banking assumes smartphones + clean audio + monolingual
- Proposal: Sahayak + 3 pillars
- Contributions: (a) telephony-native architecture, (b) NBIC benchmark, (c) duress-aware safety agent
- Impact statement for GIBL

### 4. Problem Description
- 4.1 The Nepal voice-banking landscape (Global Connect, existing IVRs, mobile banking gap)
- 4.2 Who gets excluded: feature-phone users, rural users, low-literacy users, elderly
- 4.3 NepGlish linguistic reality (code-switching, no standard grammar, dialect variance)
- 4.4 Threat landscape: digital fraud, coercion scams, OTP phishing in Nepal
- 4.5 Why current solutions fail (human call center bottlenecks, DTMF IVR limits, app-based AI excluded rural)

### 5. Related Works
- 5.1 Multilingual ASR (Whisper, MMS, IndicWhisper)
- 5.2 Code-switched NLU for Indic languages
- 5.3 Voice biometrics + liveness detection
- 5.4 Paralinguistic/emotion/duress detection
- 5.5 LLM tool-use and agent orchestration for banking
- 5.6 Telephony voice AI (narrowband ASR, VoIP IVR)
- 5.7 Identified gaps we fill

### 6. Proposed Methodology
- 6.1 System overview (high-level architecture diagram)
- 6.2 Agent pipeline specification (STT → NLU → LLM Core → Action → TTS + Biometric + Duress)
- 6.3 Telephony-native design choices (8kHz, PSTN/SIP, DTMF fallback)
- 6.4 NepGlish handling strategy (tokenization, transliteration, dialect adaptation)
- 6.5 NBIC — NepGlish Banking Intent Corpus construction methodology
- 6.6 Safety layer: voice biometrics + duress detection model design
- 6.7 Evaluation methodology (metrics: WER, intent-F1, task success, duress precision/recall, latency SLAs)

### 7. Implementation Mechanism
- 7.1 End-to-end call flow (sequence diagram)
- 7.2 Agent orchestration logic + state machine
- 7.3 Tool-use schema for 7 banking actions
- 7.4 Authentication flow (biometric → PIN-over-DTMF fallback)
- 7.5 Duress detection pipeline + silent-alert protocol
- 7.6 Failure modes + graceful degradation (ASR fail, tool fail, network drop)
- 7.7 Deployment architecture (SIP gateway, inference cluster, core banking integration)
- 7.8 Data privacy, NRB compliance, audit logging

### 8. Future Possible Improvements
- WhatsApp/SMS cross-channel continuity
- On-device edge for smartphone users (hybrid)
- Vernacular expansion (Maithili, Bhojpuri, Tamang, Newari)
- Sign-language video-banking extension
- Proactive outbound (balance alerts, fraud callbacks)
- Federated learning for personalization

### 9. References
- Target 25–35 citations, mix of academic + industry + NRB/Nepal-specific reports

---

## Figure Inventory (all mermaid unless noted)
- F1: High-level system architecture (Section 6.1)
- F2: Agent pipeline (Section 6.2)
- F3: Telephony stack diagram (Section 6.3)
- F4: NepGlish processing flow (Section 6.4)
- F5: NBIC corpus construction (Section 6.5)
- F6: End-to-end call sequence diagram (Section 7.1)
- F7: Authentication state machine (Section 7.4)
- F8: Duress detection pipeline (Section 7.5)
- F9: Deployment topology (Section 7.7)

## Table Inventory
- T1: Existing voice banking landscape comparison
- T2: Related works gap analysis
- T3: NBIC corpus composition plan
- T4: Evaluation metrics & target SLAs
- T5: Failure-mode handling matrix
