# 4. Problem Description

> **Status:** Draft v1. Citations marked as `[CITE: ...]` are placeholders — to be filled during References pass with Nepal Rastra Bank, NTA, Census 2021, and academic sources.

At 9:47 PM on a festival evening, Bikash realizes his wallet — and the debit card inside it — is no longer in his pocket. He is in a district headquarters six hours from Kathmandu, on a 2G signal that will not load his bank's mobile application. The toll-free number of his bank rings through to an after-hours recording. By the time a human agent is reachable the next morning, the card has been used four times. This is not a rare scenario in Nepal; it is a representative one. This section characterizes the operational, linguistic, demographic, and adversarial constraints that any voice banking assistant deployed in the Nepali context must satisfy, and explains why existing solutions — whether from global cloud vendors or domestic IVR providers — fail to meet them.

## 4.1 The Nepali Voice Banking Landscape

Commercial ("A-class") banks in Nepal operate three primary customer channels: branch visits, smartphone mobile-banking applications, and human-operated toll-free contact centres. Global IME Bank's *Global Connect* service is representative: a staffed hotline that answers product questions, accepts complaints, and performs a small set of manual actions on the customer's behalf [CITE: globalimebank.com]. Interactive Voice Response (IVR) deployments, where they exist, are limited to navigational menus ("press 1 for balance, press 2 for ...") anchored to DTMF input and offering at most read-only information. To our knowledge, no A-class bank in Nepal currently operates a conversational, generative-AI voice channel that can execute account actions end-to-end in the customer's own language.

The gap is structural. Human call centres are expensive per-minute, constrained to business hours, and subject to queue-time spikes on weekends, festivals, and the first day of every month when salary credits post. DTMF IVRs cannot handle arbitrary utterances, cannot distinguish intents such as *block card* versus *report unauthorized transaction*, and collapse entirely the moment a caller wishes to combine two actions in one sentence. Mobile-banking applications — where they are available — presuppose a smartphone, a functioning data connection, adequate device storage, and a level of digital literacy that a substantial fraction of the population does not have.

## 4.2 The Excluded Majority

The 2021 Census records roughly 66% of Nepal's population as residing outside urban municipalities, with pronounced disparities in digital infrastructure and literacy between the Kathmandu Valley, Terai plains, and hill/mountain districts [CITE: CBS 2021]. Nepal Telecommunications Authority data indicate that a significant share of active SIMs still operate on 2G networks with no usable data, and that feature phones remain common among elderly, migrant-worker-dependent, and low-income households [CITE: NTA MIS Report]. Mobile-banking adoption, while growing, remains skewed toward younger, urban, literate users.

The customers most underserved by current digital banking channels are therefore precisely those with the greatest need for remote access: elderly retirees receiving social-security payments, farmers receiving subsidy disbursements, recipients of inward remittance from family members working abroad, and residents of districts where the nearest branch is hours away by road. For these users the telephone voice call remains the only universal channel: it works on any handset, over any network generation, without data, without an app, and without reading.

A voice banking assistant intended to be *genuinely* inclusive in Nepal must therefore treat the plain telephone call — not the smartphone application — as its primary interface. This single constraint cascades into every other design decision in this paper.

## 4.3 NepGlish: A Linguistic Reality Without a Grammar

Educated urban Nepali speakers routinely produce sentences such as:

> *"Mero salary aayo? Transfer gardai chu Ram lai, six thousand rupees, please confirm garnus."*

In this single utterance the speaker switches four times between Nepali and English, mixes Latin and Devanagari orthography when written, uses an English number word (*six thousand*), and inflects an English verb with a Nepali auxiliary (*confirm garnus*). This register — informally known as *NepGlish* — has no standardized grammar, no canonical spelling convention, and no large labelled corpus. It is nonetheless the dominant register in which urban and semi-urban Nepalis discuss banking, technology, and money.

Existing multilingual automatic speech recognition systems trained on monolingual Nepali data transcribe NepGlish poorly: they either force every word into Devanagari (*"sigz thousand"* → incorrect Nepali numeric token) or fall back to English recognition that drops the Nepali scaffolding entirely. The problem compounds in rural dialects. Terai speakers blend Maithili and Bhojpuri lexicon and prosody; hill speakers vary in vowel length and consonant aspiration from the Kathmandu standard; formal *tapai* and familiar *timi* registers carry meaning that a flat English translation destroys. An assistant that handles only "standard" Nepali effectively excludes the callers it most needs to serve.

## 4.4 The Adversarial Context: Digital Fraud and Coercion in Nepal

Between 2022 and 2025, Nepal Rastra Bank, the Cyber Bureau of Nepal Police, and consumer-protection NGOs have documented a sharp rise in digitally-mediated financial fraud [CITE: NRB Financial Stability Report; CITE: Cyber Bureau]. Three patterns are particularly relevant to a voice channel:

1. **OTP phishing and social engineering** — callers impersonate bank staff and extract one-time passwords from victims over the phone.
2. **Forced-transfer coercion** — victims are physically or psychologically compelled to call their bank and authorize a transfer (digital-kidnapping scenarios, dowry-related coercion, and extortion of migrant-worker families).
3. **Mule-account recruitment** — genuine account-holders are manipulated into performing transfers they do not fully understand.

A voice banking assistant that only verifies *whether the caller is the account holder* is defenceless against cases (2) and (3): the caller *is* the legitimate account holder, speaking under duress or deception. The assistant must additionally reason about *under what conditions* the authorized user is speaking. This paralinguistic dimension — stress, vocal tension, unnatural speech pacing, scripted coercion keywords — is not addressed by any current commercial voice-banking stack known to the authors.

## 4.5 Why Current Solutions Fail

Synthesizing the above, we can tabulate where existing approaches break down:

| Approach | Telephony-native? | NepGlish + dialect? | Multi-turn context? | Voice biometric auth? | Duress-aware? |
|---|---|---|---|---|---|
| DTMF IVR | Yes | No | No | No | No |
| Human call centre | Yes | Partial (agent-dependent) | Yes | Informal | Informal |
| Smartphone mobile-banking app | No | Text-based, no dialect | Stateless per session | PIN/biometric fingerprint | No |
| Global cloud voice assistants (Alexa, Google Assistant in Nepali) | No (app/device) | Weak NepGlish, no dialect | Limited | No | No |
| Academic multilingual ASR demos | No | Partial Nepali, no NepGlish | N/A | No | No |

**Table 1.** Coverage matrix of existing voice-banking approaches against the requirements distilled from Sections 4.1–4.4.

The right-most three columns — multi-turn context, voice biometrics, and duress awareness — are the dimensions along which the problem has so far received least attention, particularly in combination with the first two. A solution that satisfies all five columns simultaneously, over narrowband telephone audio, in NepGlish and regional dialects, with banking-grade safety, is what this paper proposes.

## 4.6 Problem Statement (Consolidated)

We state the problem formally as follows. Let $\mathcal{U}$ be the population of GIBL account-holders, $\mathcal{P}$ the set of phone handsets they own (ranging from 2G feature phones to 5G smartphones), $\mathcal{L}$ the space of NepGlish utterances they produce (including code-switched, dialect-varying, register-varying forms), and $\mathcal{A}$ the set of banking actions they may wish to perform in session. We seek a system $S$ such that, for any $u \in \mathcal{U}$ calling from any $p \in \mathcal{P}$ and producing any sequence of utterances $\langle l_1, l_2, \ldots \rangle \in \mathcal{L}^*$, $S$ executes the intended sub-sequence of actions $A' \subseteq \mathcal{A}$ correctly, authenticates $u$ to a banking-grade assurance level, detects whether $u$ is speaking under duress, and responds in natural NepGlish in $u$'s own register — all over an 8 kHz narrowband telephony channel, within latency budgets acceptable for live conversation, and with complete NRB-compliant auditability.

The remainder of this paper develops the design of $S$, which we call **Sahayak**.
