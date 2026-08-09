# F5 — NBIC Corpus Construction

**Purpose:** Show the methodology by which NBIC is collected, annotated, and split — so that the committee sees the corpus as a credible, reproducible artefact rather than a hand-wave.

**Caption:** *Figure 6. NepGlish Banking Intent Corpus (NBIC) construction pipeline. Consented volunteer account-holders at GIBL pilot branches across four dialect regions are given scenario cards and asked to speak naturally. Recordings are double-transcribed by dialect-native annotators following a published guideline; disagreements are adjudicated by a third annotator. Transcripts are labelled for intent, entities, register, and dialect. A codec-simulation augmentation pipeline produces telephony variants of every clean recording. The final corpus is split by speaker (not by utterance) to prevent speaker leakage across train/dev/test.*

```mermaid
flowchart TD
  RECRUIT["Volunteer Recruitment\n(consent + demographics)\nKTM + Terai(Mai) + Terai(Bho) + Hill"]

  RECRUIT --> SCEN["Scenario Card Elicitation\n7 intents × 3 registers × 4 dialects\n× natural/adversarial variants"]

  SCEN --> REC1["Clean Recording\n16 kHz studio mic"]

  REC1 --> TRANS1["Annotator 1\n(dialect-native)\nmixed-script transcript"]
  REC1 --> TRANS2["Annotator 2\n(independent)\nmixed-script transcript"]

  TRANS1 & TRANS2 --> DIFF{"Agreement?"}

  DIFF -->|yes| GOLD["Gold Transcript"]
  DIFF -->|no| ADJ["Adjudicator\n(senior linguist)"]
  ADJ --> GOLD

  GOLD --> LABEL["Semantic Annotation\n• intent set (multi-label)\n• entity spans\n• register tag\n• dialect tag\n• duress label (subset)"]

  LABEL --> CLEAN["NBIC-Clean\n(gold pairs)"]

  CLEAN --> AUG["Codec Simulation\n+ Noise Augmentation\nG.711, AMR-NB, bazar/traffic/shop"]

  AUG --> TELE["NBIC-Tele\n(telephony variants)"]

  CLEAN & TELE --> SPLIT["Split by Speaker\n(no speaker leakage)\n80/10/10 train/dev/test"]

  SPLIT --> V1["NBIC v1.0\npublic research release\n(dialogue subset)"]
  SPLIT --> V11["NBIC v1.1\nresearch licence\n(adds duress subset)"]

  LABEL -.->|duress label\nneutral / duress-acted| DURESS["Duress Subset\n(restricted access)"]
  DURESS --> V11
```

**Design claims:**
1. **Speaker-disjoint splits.** Random utterance-level splits leak speaker identity into test, inflating reported accuracy. NBIC commits to speaker-level splits so test-set numbers reflect generalization to unseen speakers.
2. **Double annotation with adjudication** is necessary for mixed-script transcripts where reasonable annotators will disagree on script choice for borderline words. A published guideline + adjudication protocol reduces inter-annotator variance to a measurable quantity.
3. **Codec simulation before splits**, not after. Train/dev/test each contain both clean and telephony variants of the same utterances, so a model cannot shortcut by memorizing clean versions.
4. **Duress subset is labelled, licensed, and released separately**. Duress-acted audio has different ethical considerations — we do not include it in the open v1.0 release.
5. **Pilot-branch sourcing**, not crowd-sourcing. Annotators and speakers are compensated; their dialect is verifiable; and consent is collected face-to-face rather than via click-through. This produces fewer utterances than a Common-Voice-style approach but with far higher dialect and register validity.
