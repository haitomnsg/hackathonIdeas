# 5. Related Works

> **Status:** Draft v1. All `[CITE: ...]` markers will be resolved in the References pass. Where we cite work conceptually, we name the canonical system and author shorthand; full bibliographic details follow in §9.

Sahayak draws on, and departs from, six distinct research and engineering traditions. We survey each in turn, identify the gap it leaves unfilled for Nepali telephony voice banking, and close with a consolidated gap-analysis table.

## 5.1 Multilingual and Low-Resource Automatic Speech Recognition

Modern multilingual ASR is dominated by large self-supervised and weakly-supervised models. OpenAI's Whisper family [CITE: Radford et al. 2022] reports competitive zero-shot performance across 99 languages including Nepali, using 680k hours of weakly-labelled web audio. Meta's MMS [CITE: Pratap et al. 2023] pushes coverage to over 1000 languages through wav2vec 2.0 pre-training plus Bible-corpus supervision. IndicWhisper [CITE: AI4Bharat] fine-tunes Whisper on curated Indic data and improves Hindi, Bengali, and Tamil substantially, with more modest gains for Nepali.

The limitation for our setting is threefold. First, these models are trained on, and evaluated at, 16 kHz studio-quality or near-studio audio; their performance on 8 kHz telephony is systematically worse, and published benchmarks rarely stratify by channel condition. Second, Nepali-specific training data in these models is dominated by formal news-read speech, under-representing colloquial register, rural dialects, and code-switching. Third, multilingual ASR inherently penalizes intra-utterance language switching: the model's language-identification head biases decoding toward a single dominant language per utterance, which is precisely the wrong inductive bias for NepGlish.

Work on telephony-specific ASR adaptation [CITE: Google Contact Center AI; CITE: NVIDIA Parakeet-TDT telephony variants] demonstrates that codec-aware fine-tuning and narrowband-specific augmentation meaningfully close the accuracy gap, but these systems are English-centric. Nepali 8 kHz corpora, to our knowledge, do not exist in the public domain.

## 5.2 Code-Switched Understanding for Indic Languages

Code-switching has received growing attention in the Indic NLP community. GLUECoS [CITE: Khanuja et al. 2020] provides a Hindi-English benchmark across sentiment, POS, and NLI tasks; MUCS [CITE] targets Bengali-English and Telugu-English mixing; IndicNLP [CITE: Kakwani et al. 2020] released the IndicBERT/IndicFT models trained on monolingual and some code-mixed Indic data. At the intent-extraction level, work on Hinglish voice assistants [CITE: Bhat et al.; Gupta et al.] demonstrates that training explicitly on code-switched utterances outperforms naive translation pipelines.

For Nepali specifically, the landscape is sparser. The Nepali National Corpus and the IIT Bombay Nepali Parallel Treebank provide monolingual coverage; Common Voice Nepali contributes crowd-sourced read speech. We are not aware of a publicly released NepGlish banking-dialogue corpus, and we are not aware of any published intent-classification or slot-filling system explicitly evaluated on code-switched Nepali-English. This is the gap NBIC (§6.5) aims to fill.

## 5.3 Voice Biometrics and Anti-Spoofing

Speaker verification has matured into a production-grade capability. ECAPA-TDNN [CITE: Desplanques et al. 2020] and its derivatives routinely achieve sub-1% Equal Error Rate on clean-audio benchmarks such as VoxCeleb. Commercial deployments (Nuance FreeSpeak, Pindrop, LexisNexis) are widely used in Western retail banking for passive call-centre authentication.

Two gaps matter for our context. First, performance degradation under telephony codecs, cross-channel mismatches (enrolment on one network, verification on another), and — critically — across tonal and prosodic differences between dialects is under-documented for South Asian languages. Second, anti-spoofing (replay, TTS, voice-conversion attacks) is typically addressed as a separate binary-classification stage [CITE: ASVspoof 2021] rather than integrated with a conversational liveness challenge appropriate for voice banking.

Sahayak's contribution in this line of work is pragmatic integration rather than a novel encoder: we combine ECAPA-TDNN embeddings with a conversational liveness prompt and a cross-dialect evaluation protocol (§6.6) that, to our knowledge, has not been studied systematically in the Nepali context.

## 5.4 Paralinguistic Emotion and Duress Detection

Speech emotion recognition (SER) is a long-standing sub-field. Classical approaches used hand-crafted acoustic features (eGeMAPS [CITE: Eyben 2016]) with GMM or SVM classifiers; modern approaches leverage wav2vec 2.0 and HuBERT embeddings fine-tuned on emotion corpora (RAVDESS, IEMOCAP, MSP-Podcast) [CITE]. Reported accuracies on four- to seven-class emotion labels range from 65% to 80% on English studio data.

Duress detection — recognizing that a speaker is under coercion or physical threat — is less studied and less clearly defined. Academic work on "stress detection" [CITE: Demenko; Zhang et al.] typically targets cognitive load or task-induced stress rather than the behavioural signature of coerced compliance. Industry efforts are largely proprietary and undocumented, with a small number of patents [CITE: US Patent filings on duress call detection] describing keyword-and-prosody approaches.

Two gaps are especially relevant here. First, no published work (to our knowledge) addresses duress detection in Nepali or in a banking-specific dialogue context. Second, the *response protocol* — what the system should do when duress is suspected without endangering the speaker — is typically left unspecified in academic SER work but is the operationally decisive question for a deployed system. Sahayak's silent-alert-plus-soft-delay protocol (§6.6) is, to our knowledge, novel as a published specification.

## 5.5 LLM Tool Use and Agent Orchestration for Banking

Tool-using LLMs became a practical engineering pattern with the release of function-calling APIs by OpenAI, Anthropic, and Google in 2023–2024, and frameworks such as LangChain, LlamaIndex, and Anthropic's Model Context Protocol have standardized the patterns. In the banking domain, early published experiments [CITE: JPMorgan DocLLM; CITE: Morgan Stanley research assistant] focus on internal knowledge retrieval rather than customer-facing transaction execution. Conversational banking assistants are deployed in production (Bank of America's Erica, DBS's digibank chatbot) but their architectures are not publicly documented in peer-reviewed form.

The gap with respect to Sahayak is two-fold. First, existing published work on LLM-for-banking assumes a text channel (chat interface, internal document Q&A) rather than a voice channel where recognition, turn-taking, and paralinguistics dominate the UX. Second, the *safety envelope* around the LLM — what the LLM is and is not allowed to do, how its tool calls are authorized, and how its outputs are gated — is rarely specified in detail. Sahayak contributes a concrete safety envelope (Tool Gateway + Safety Gate, §6.1 and §6.2) suitable for a bank-deployed voice assistant.

## 5.6 Telephony-Native Voice AI

A parallel thread of engineering — rather than academic — literature addresses voice AI over the telephone network: carrier-grade VoIP platforms (Asterisk, FreeSWITCH, Twilio), streaming ASR over SIP (Google Cloud Dialogflow CX with telephony, Amazon Connect with Lex), and contact-centre-specific turn-taking research [CITE: Skantze survey on turn-taking]. This thread has produced usable production systems but almost exclusively for English and major European languages.

The gap for our setting is the absence, in either research or commercial catalogues, of telephony-native voice AI that simultaneously (i) handles narrowband 8 kHz audio natively, (ii) supports a low-resource code-switching language like NepGlish, (iii) maintains multi-turn context, (iv) executes authorized banking actions, and (v) provides the safety layer described in §6.6. Sahayak is designed precisely as the intersection of these requirements.

## 5.7 Consolidated Gap Analysis

Table 2 crosses the requirements of our problem (columns, derived from §4.6) against the research/engineering traditions surveyed (rows). Checkmarks denote meaningful coverage; half-marks denote partial or tangential coverage; blanks denote absence.

| Tradition | Narrowband 8kHz | NepGlish / code-switch | Nepali dialects | Banking tool-use | Voice biometrics | Duress detection | Multi-turn context |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Multilingual ASR (Whisper, MMS, IndicWhisper) | ◐ | ◐ | | | | | |
| Code-switched Indic NLU (GLUECoS, IndicBERT) | | ✓ (Hindi-Eng) | | | | | |
| Speaker verification (ECAPA, VoxCeleb lineage) | ◐ | | | | ✓ | | |
| Speech emotion / stress detection | | | | | | ◐ | |
| LLM tool-use frameworks (LangChain, MCP) | | | | ✓ | | | ✓ |
| Telephony contact-centre platforms (Dialogflow, Connect) | ✓ | | | ✓ | ◐ | | ✓ |
| Published Nepali voice banking | | | | | | | |
| **Sahayak (this work)** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

**Table 2.** Coverage of our problem requirements by existing traditions. No existing line of work covers more than a subset; the integrated coverage Sahayak proposes is, to our knowledge, unprecedented for the Nepali banking context.

The contribution of this paper is therefore not a novel ASR encoder, a novel speaker embedding, or a novel LLM architecture in isolation — each of the component technologies is, individually, well-established. The contribution is the *integration design*: how these components are composed, adapted to narrowband Nepali telephony, safety-gated for banking-grade deployment, and evaluated under a benchmark (NBIC) that we propose alongside the system.
