# 1. Cover Letter

> **Status:** Draft v1. Fill TEAM_MEMBER_* placeholders, finalize date and designated corresponding author, and adjust tone based on team preference (we have aimed for respectful-professional rather than formal-deferential).

---

[DATE ≤ 2026-05-04]

**To:**
The Technical Paper Review Committee
Global IME Bank AI/ML Hackathon 2026
Global IME Bank Limited
Kathmandu, Nepal

**Subject:** Submission of Technical Paper for Hackathon Track C — *Sahayak: A Telephony-Native Multi-Agent Voice Banking Assistant for NepGlish Speakers*

---

Respected Members of the Review Committee,

We are pleased to submit our technical paper to the Global IME Bank AI/ML Hackathon 2026 under **Track C — Conversational AI**, in response to the problem statement on a Multilingual Voice Banking Sahayak.

We are a team of three undergraduate students at Kathmandu University, studying in the field of Artificial Intelligence, with prior hands-on work across large language models, Nepali natural-language processing, speech pipelines, and end-to-end ML system engineering. We bring to this submission both technical preparation and, as Nepali students watching our grandparents struggle to use mobile banking applications and our relatives abroad send remittance home each month, a lived understanding of the problem the bank is asking us to solve.

**What we propose.** Our paper presents *Sahayak*, a voice banking assistant designed for the single most universal channel in Nepal — the plain telephone call — rather than for the smartphone application that presupposes data, device, and digital literacy. Sahayak is organized as a multi-agent pipeline that understands NepGlish mid-sentence code-switching and regional dialects, executes seven banking actions through an authenticated tool-use interface, and is surrounded by a safety layer that includes voice biometric verification and, crucially, a novel duress-detection agent designed for Nepal's rising profile of forced-transfer and coercion fraud.

**Why we believe it is useful.** Three aspects of our proposal are, to our knowledge, novel in the Nepali banking context:

1. **Telephony-native by design.** Every component — from narrowband 8 kHz automatic speech recognition to barge-in turn-taking to DTMF-based fallback authentication — is designed for the telephone network rather than ported from smartphone voice-assistant assumptions. A Sahayak deployment reaches the feature-phone user in a hill district as naturally as the smartphone user in Kathmandu.
2. **The NepGlish Banking Intent Corpus.** We propose the construction and public release of NBIC, a stratified benchmark of code-switched Nepali-English banking utterances across dialects and registers. Beyond Sahayak itself, this corpus is intended as a lasting contribution to Nepali NLP.
3. **A silent-alert duress protocol.** Our safety layer does not merely verify identity; it reasons about whether the caller is speaking under coercion, and if so, soft-delays the transaction to the bank's Fraud Operations queue while continuing the verbal dialogue normally. This protects the caller without exposing the protection.

**What this paper is, and is not.** This submission is a detailed design paper, not a report of empirical results. We have specified the architecture, per-turn pipeline, orchestrator state machine, tool-use schema, authentication ladder, duress protocol, failure-mode handling, deployment topology, and five-axis evaluation methodology at a level of detail sufficient, we believe, for a capable engineering team to begin implementation in the hackathon's final phase. Where we make quantitative claims — latency budgets, threshold regimes, corpus scale — we state them explicitly so the committee can evaluate both the ambition and the realism of the proposal.

**Relationship to Global IME Bank.** We have positioned Sahayak as a complement to GIBL's existing *Global Connect* customer hotline: a 24/7 AI-assisted layer that handles the long tail of routine and in-language voice interactions while escalating deliberately to human agents where human judgement is required. The design respects the bank's existing customer trust and operating model rather than seeking to replace them.

We would be grateful for the opportunity to advance to the hackathon's final phase and to discuss our proposal with the committee in greater depth. Whatever the outcome, we thank the bank for framing a problem worth working on — one that, if solved, touches the daily financial lives of millions of our fellow Nepalis.

Sincerely,

**[TEAM_MEMBER_1_FULL_NAME]**
On behalf of the Sahayak team
Kathmandu University

*Team members:*
[TEAM_MEMBER_1_FULL_NAME], [TEAM_MEMBER_2_FULL_NAME], [TEAM_MEMBER_3_FULL_NAME]

*Corresponding author:* [email@kathmandu.edu.np]
