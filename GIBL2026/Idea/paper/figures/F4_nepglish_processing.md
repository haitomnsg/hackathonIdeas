# F4 — NepGlish Processing Flow

**Purpose:** Show how a single mixed-script, code-switched, dialect-tagged utterance moves from raw audio to structured intents + entities + register, preserving information that a monolingual pipeline would discard.

**Caption:** *Figure 5. NepGlish processing flow for the example utterance "Mero salary aayo? Transfer gardai chu Ram lai, six thousand rupees, please confirm garnus." The pipeline preserves mixed-script tokenization, applies script-aware BPE, maintains transliteration-equivalence for banking terms, extracts multiple intents in one pass, and emits register and dialect tags consumed downstream by the LLM Core and TTS.*

```mermaid
flowchart TD
  AUDIO(["Audio Frame\n8 kHz PCM"])

  AUDIO --> DID["Dialect ID\n(first 2s classifier)"]
  AUDIO --> STT["Whisper-NepGlish-8k\n+ selected LoRA adapter"]

  DID -->|dialect tag\nKTM/Terai/Hill| STT
  DID -.->|dialect tag| TTSCFG

  STT --> MIXED["Mixed-script transcript\n'Mero salary aayo? Transfer gardai chu\nRam lai, six thousand rupees, please\nconfirm garnus.'"]

  MIXED --> TOK["Script-aware BPE\n(Devanagari + Latin joint vocab)"]
  TOK --> TE["Transliteration\nEquivalence\n(balance ≡ ब्यालेन्स,\n transfer ≡ ट्रान्सफर)"]

  TE --> NLU["NLU Span Tagger\n(code-switch aware)"]

  NLU --> INT["Intents\n(multi-label)\n• get_remittance_status\n• initiate_fund_transfer"]
  NLU --> ENT["Entities\n• beneficiary='Ram'\n• amount=6000 NPR\n• account=salary"]
  NLU --> REG["Register tag\nformal (tapai-family:\n 'confirm garnus')"]

  INT & ENT & REG --> CTX["Context Object\n→ LLM Core"]

  REG -.-> TTSCFG["TTS Config\nregister-matched\nmorphology +\ndialect prosody"]
  DID -.-> TTSCFG
  TTSCFG -.-> TTSOUT(["TTS Output\nmatches caller style"])
```

**Design claims:**
1. Dialect ID runs on the first two seconds of audio and is a *parallel* stage — it informs both the ASR adapter selection and the downstream TTS configuration, so both ends of the pipeline match the caller.
2. Script is preserved through the pipeline. A Devanagari-spelled "ट्रान्सफर" and a Latin-spelled "transfer" both reach the same transliteration-equivalence node and are treated as the same entity, without destroying the orthographic information.
3. Multi-intent extraction is the default, not the exception. The example utterance has *two* intents in one sentence (inquiry + transfer); a single-label intent classifier would silently drop one of them.
4. Register and dialect tags flow forward to TTS so Sahayak's response is in the same register the caller used. An utterance with "garnus" gets back "bhannus"; an utterance with "gar" gets back "bhan".
5. Numeric amount normalization — "six thousand rupees" → `6000 NPR` — happens at entity extraction, not at LLM-reading time, so the LLM never reasons about number words.
