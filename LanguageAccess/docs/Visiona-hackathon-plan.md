# Build With Gemma: Margadarshan — Winning Plan

## Visiona — "Speak to your phone in Nepali. It sees, it reads, it acts — all on the device."

A **fully on-device, native Android** Nepali voice-driven phone-control agent for blind and
low-literacy users. Speak a goal in Nepali → **Gemma 4 running on the phone** reads the screen →
decides the next action → the app taps/scrolls/types to accomplish it → it narrates back in spoken
Nepali. No laptop, no cloud, no internet. This is "screen-reading assistance" that doesn't just
*read* the screen — it *operates the whole phone for you*.

**Committed path: full on-device native (Kotlin). Solo build.**

---

## Context — why this wins

**The event:** 12-hour in-person hackathon at Kathmandu University (31 July 2026), KU **Mathematics**
Students' Club, sponsored by **DeepMind + Kaggle**. Track: *Gemma For Language Access* (Devanagari /
Nepali accessibility, incl. **screen-reading assistance**). First: $600. **Registration is a
competitive application** (ML/NLP profile weighed heavily); **teams max 2** — we go **solo**.

**The standout thesis:** every other team builds a text reader or a voice box. A *Nepali-speaking
agent that operates the entire phone, running entirely on the device*, is a different category. It
flexes all three of Gemma 4's headline powers — **vision, native audio, and (the star) function
calling** — and adds the ultimate flex: **it works in airplane mode, on a real phone, with no
laptop.** That single fact wins the tech story for DeepMind/Kaggle judges, and the agent-evaluation
wins the math club.

**The insight that makes solo-native survivable — text-first.** The agent's primary signal is the
**accessibility tree, which is text**. So the on-device brain only needs a **text** Gemma (E2B) —
the reliable, well-supported MediaPipe path. Vision (screenshot) and audio-in are *optional
enhancements*, not dependencies. You never gamble the demo on bleeding-edge on-device multimodal.

---

## Architecture — one native app, three layers

```
[ Nepali voice goal ] --SpeechRecognizer(ne-NP)--> text goal
                                                      |
  +--------------------------- AGENT LOOP (ReAct) ----v---------------------+
  | PERCEIVE   AccessibilityService reads the live node tree ->             |
  |            flat element list {index, text, class, bounds, clickable}    |
  | REASON     MediaPipe on-device Gemma 4 (E2B, TEXT) gets:                |
  |            system+tools + element list + Nepali goal + history          |
  |            -> emits ONE function call as JSON                            |
  | ACT        service executes: node.performAction / dispatchGesture /     |
  |            performGlobalAction / ACTION_SET_TEXT                         |
  | NARRATE    TextToSpeech speaks the step in Nepali ("म Settings मा गएँ") |
  +------------------------------- loop until finish() / max-steps ---------+
```

**Tool schema (Gemma's action space):**
```
tap(element_index)
type(element_index, text)
scroll(direction)            # up | down | left | right
open_app(name)
global(action)               # back | home | recents | notifications
finish(summary)              # goal complete
```
Gemma picks an **element by index** from the parsed tree; the service derives the exact tap point
from that element's `bounds`. Precision comes from the tree, never from pixel guessing.

**Nepali stays central (or we leave the track):** Nepali speech in → Devanagari screen text read →
Nepali narration out → demoed on a **real Nepali app** (eSewa balance / Nagarik App notice / Hamro
Patro). Pick one hero task.

**Safety = a responsible-AI feature:** irreversible actions (pay/send/delete) require a **spoken
confirmation**; a **"read-only narrate" mode** reads any screen aloud in Nepali without acting and is
the *always-works* demo floor; plus a max-steps cap + stuck detector + action allowlist.

**Plan B (documented, not built — switch only if on-device inference fails at the venue):** drive a
real phone from a laptop over ADB with `uiautomator2`, Gemma via Ollama. Same agent logic, different
backend — so nothing is wasted.

---

## Stack (all native, all on-device)

- **Language/UI:** **Kotlin + Jetpack Compose** — modern native polish, *the answer to "instead of
  Flutter."* Compose gives the designed look without a cross-platform layer you'd have to bridge out
  of anyway (the AccessibilityService is native-only).
- **Perception + action:** Android **AccessibilityService** (`AccessibilityNodeInfo`,
  `dispatchGesture`, `performGlobalAction`).
- **Brain:** **MediaPipe LLM Inference** running a bundled **Gemma 4 E2B** text `.task` (<1.5GB RAM),
  JSON structured output + function calling parsed into the ReAct loop.
- **Nepali I/O:** Android **SpeechRecognizer** (`Locale("ne","NP")`) in; **TextToSpeech** (Nepali)
  out. Fallback TTS: bundled **Piper** Nepali voice via onnxruntime-android. Fallback goal input:
  typed.
- **Stretch (only if trivially available):** Gemma 4 on-device **vision** for a "read this photo"
  mode; on-device **audio-in**. Never on the critical path.

---

## THE make-or-break: pre-hackathon scaffold (do before 31 July)

Solo + hardest path means the 12h is for *agent logic, Nepali, eval, and polish* — the plumbing must
already work. *Environment setup, learning, and a proof-of-concept spike are standard-allowed; verify
your local rules, but walk in with these 5 spikes GREEN:*

1. **App builds & installs** on your own test phone (Kotlin + Compose).
2. **Service perceives + acts:** AccessibilityService dumps the foreground app's element tree to
   Logcat **and** performs a hardcoded tap.
3. **On-device brain:** MediaPipe LLM Inference loads the bundled **Gemma 4 E2B** text model and
   returns a completion.
4. **Nepali I/O:** SpeechRecognizer transcribes a Nepali sentence → text; TextToSpeech speaks Nepali.
5. **Hello-loop:** a canned goal + canned element list → Gemma returns a **valid tool-call JSON** →
   the service executes it.

Also before the event:
- [ ] Download the **E2B `.task`** model; install/download Nepali **TTS + offline STT** packs on the phone.
- [ ] Bring **your own pre-installed demo phone** (app as a signed APK) + a **backup phone**. Don't debug Android live — refine *logic* at the venue.
- [ ] Script **8–10 hero tasks** on 1–2 Nepali apps + define ground-truth success for each.
- [ ] Polish the **GitHub/portfolio** you'll paste in registration (pin ML/NLP/robotics repos — selection weighs it).
- [ ] Prep the pitch deck template + Noto Sans Devanagari.

---

## The build timeline (12 hours, solo — assumes the 5 spikes are green)

Hard checkpoints in **bold** — never debug past one; degrade to narrate-mode.

| Window | Focus | Outcome |
|---|---|---|
| H0–1 | Venue boot: re-verify all 5 spikes on the demo phone. Lock the hero tasks. | Green light |
| H1–4 | Real dynamic loop: live tree → Gemma tool-call → execute → observe → repeat; max-steps + stuck detector. | 2 real tasks complete on-device |
| H4–6 | Nepali I/O wired: voice goal in + Nepali step narration + **read-only narrate mode**. | **H6 CHECKPOINT: agent + narrate mode demoable on the phone** |
| H6–8 | Safety confirmations for irreversible actions; retries/error states; optional camera "read this" mode. | Robust + safe |
| H8–9.5 | Compose UI polish: mic button, streaming Nepali action log, element-highlight overlay, Narrate/Act toggle. | **H9.5 CHECKPOINT: looks like a product** |
| H9.5–11 | Agent eval: run 8–10 tasks, log success rate / avg steps / grounding accuracy; build the chart. | Math-dept trophy slide |
| H11–12 | Pitch: slides, rehearse the 90s demo ×3, screen-record a backup video. | Rehearsed demo + safety net |

**Discipline:** narrate-mode is the guaranteed floor. If the acting loop is shaky by H10, demo
narrate + one rock-solid task + the eval numbers. A rehearsed demo on curated tasks beats "live
everything."

---

## Rigor for the math club: agent evaluation

- **Primary:** across the 8–10 scripted Nepali tasks — **task success rate**, **avg
  steps-to-completion**, **element-grounding accuracy** (% taps hitting the intended element).
  Mirrors GUI-agent benchmarks (AndroidWorld-style).
- **Secondary:** **CER/WER** of Devanagari screen-text extraction vs a Tesseract `nep` baseline
  (ref: CER 5.78 / WER 24.29) — backs the "reads Devanagari accurately" claim.
- **Deliverable:** one table + bar chart. **Headline:** "Completes X% of everyday Nepali phone tasks
  in ~Y steps, by voice, fully on-device."
- **Honesty guardrail:** report *your* measured numbers + methodology.

---

## UI/UX — how the "design" wins (native, no Flutter)

- **Compose mission-control:** big Nepali mic button (`सुन्नुहोस्` / `सोध्नुहोस्`), live goal
  transcript, a streaming **Nepali action log** ("पढ्दैछु… Settings मा ट्याप गर्दै…"), an
  element-highlight overlay, and a Narrate/Act toggle. Watching it *think and act* is the wow.
- **Accessibility-first = award-worthy design:** big, calm, high-contrast, Noto Sans Devanagari,
  WCAG-AA, deep-indigo + Nepali-crimson accents, tasteful motion. Intentional *and* on-mission.
- **Airplane-mode moment on stage:** it's already on the phone — toggle airplane mode and keep going.

---

## The pitch (your 3 minutes)

1. **Hook:** blind/low-literacy Nepalis are locked out of their own phones — TalkBack barely supports
   Nepali and can't *act* for you. (One literacy/disability stat.)
2. **Live demo:** speak a Nepali goal → it reads the screen aloud in Nepali and *taps through a real
   Nepali app* to finish → optional "read this" camera mode → **toggle airplane mode**, still going.
3. **Tech (DeepMind/Kaggle):** "Everything you just saw ran **on this phone** — no laptop, no cloud,
   no internet. One Gemma 4 model *sees* the screen, *hears* Nepali, and *acts* via native function
   calling."
4. **Rigor (math club):** the agent-eval table.
5. **Impact + roadmap:** "A screen reader that *does things*, in Nepali, on a $150 phone, offline.
   Next: on-device vision + wider Nepali app coverage." Close.

**Judging alignment:** agentic on-device Gemma ✓, Nepali/Devanagari relevance ✓, working loop + eval
✓, an *acting* screen reader (innovation) ✓, Compose mission-control + rehearsed demo ✓, agent-eval
methodology (math) ✓.

---

## Risks & fallbacks (solo, full-native)

| Risk | Mitigation |
|---|---|
| Time-out before the loop works | **Pre-scaffold (5 green spikes)** is non-negotiable; **narrate-mode floor**; **ADB/laptop Plan B**; pre-recorded backup video. |
| On-device multimodal immature | **Text-first brain** over the accessibility tree; vision/audio are optional. |
| Model too big for phone RAM | Use **E2B** (<1.5GB); cap history/context. |
| Nepali STT not fully offline | Download the offline `ne-NP` pack; else typed-goal fallback (brain stays local). |
| Taps miss target | Grounding from **element bounds**; verify element exists before acting; retry/confirm. |
| Unintended pay/send/delete | **Spoken confirmation gate** + read-only default + **test phone** with no real payment creds. |
| Venue/device surprises | **Bring your own pre-installed demo phone + backup**; don't debug Android live. |
| Scope too big solo | Narrate-mode + 1 hero task + eval is a complete, winnable submission on its own. |

---

## Verification (test end-to-end)

- **Perception/action smoke:** service dumps the live tree + executes a scripted tap.
- **Brain smoke:** MediaPipe returns a valid tool-call JSON for a canned state.
- **Loop:** a 3–4 step Nepali task completes on-device, narrating each step in Nepali.
- **Narrate mode:** any screen's Devanagari content is read aloud correctly.
- **Airplane mode:** full loop runs with all networking off.
- **Eval:** task-suite runner prints success / steps / grounding; CER/WER for read-aloud.
- **Demo dry-run:** full 90s run on the phone ×3, including the airplane-mode moment.

---

## References

- Gemma 4 overview / model card — https://ai.google.dev/gemma/docs/core
- MediaPipe LLM Inference (on-device Gemma) — https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference
- Android AccessibilityService — https://developer.android.com/reference/android/accessibilityservice/AccessibilityService
- Jetpack Compose — https://developer.android.com/develop/ui/compose
- Android SpeechRecognizer — https://developer.android.com/reference/android/speech/SpeechRecognizer
- Android TextToSpeech — https://developer.android.com/reference/android/speech/tts/TextToSpeech
- Plan B: uiautomator2 (laptop/ADB) — https://github.com/openatx/uiautomator2 ; scrcpy — https://github.com/Genymobile/scrcpy
- Offline Nepali TTS (Piper/espeak-ng) — https://github.com/tamracar/nepali-tts
- Nepali OCR CER/WER baseline — https://arxiv.org/html/2412.15248v2
