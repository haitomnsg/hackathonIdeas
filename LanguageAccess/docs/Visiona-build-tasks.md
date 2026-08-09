# Visiona — Build Roadmap (real build, not the 12h sprint)

Companion to [Visiona-hackathon-plan.md](./Visiona-hackathon-plan.md). This is the **pre-hackathon
build plan**: the app made real before the venue, so the 12-hour window is spent on agent logic,
Nepali, eval, and polish — not plumbing.

**Framing:** big milestones, not micro-tasks. No hour budgets. Build in order — each milestone
depends on the ones above it. A milestone is done when its **Done when** line is fully true on a
real phone. The hackathon's own "5 green spikes" fall out of M1–M5.

**Target device:** your own Android test phone (mid-range, ≥6GB RAM for E2B headroom). Everything
runs on-device; no cloud, no laptop on the critical path.

---

## M1 — App shell & project skeleton
Get a real, installable Kotlin + Compose app on the phone with the permission surfaces it will need.

- Kotlin + Jetpack Compose project; single-activity, Compose navigation.
- Declare & wire the `AccessibilityService` (manifest + service config XML) and the runtime prompt to
  enable it in system settings.
- Foreground service + persistent notification (the agent must survive backgrounding while it drives
  other apps).
- App theme: Noto Sans Devanagari, deep-indigo + Nepali-crimson, high-contrast/WCAG-AA scaffolding.
- Central app state holder (goal, step history, mode: Narrate/Act) that the loop and UI both read.

**Done when:** app builds, installs, launches; you can toggle Visiona's accessibility service on;
foreground notification stays up.

---

## M2 — Perception & Action core
The `AccessibilityService` that reads the screen and can touch it. This is the agent's body.

- **Perceive:** walk the live `AccessibilityNodeInfo` tree of the foreground app → flat element list
  `{index, text, contentDescription, className, bounds, clickable, editable}`. Filter noise, keep
  stable ordering, dump to Logcat.
- **Act:** implement each tool primitive against the tree —
  `tap(index)` (derive point from `bounds`), `type(index, text)` (`ACTION_SET_TEXT`),
  `scroll(dir)` (`dispatchGesture`), `global(action)` (`performGlobalAction`: back/home/recents/
  notifications), `open_app(name)` (launch intent).
- Element existence/visibility check before any action; return a structured result (ok / not-found /
  off-screen).

**Done when:** service dumps the live tree of a real Nepali app to Logcat **and** executes a
hardcoded `tap`/`scroll`/`type` correctly.

---

## M3 — On-device brain
MediaPipe LLM Inference running bundled **Gemma E2B (text)**, returning structured tool calls.

- Bundle/download the E2B `.task`; load via MediaPipe LLM Inference; cap context; warm-start at app
  launch so first inference isn't a cold stall.
- System prompt + tool schema (`tap/type/scroll/open_app/global/finish`); constrain output to a
  **single tool-call JSON**; robust parser with one repair-retry on malformed JSON.
- Memory budget: measure RAM under load, trim history/context so it survives on the target phone.

**Done when:** given a canned element list + Nepali goal, the model returns **valid tool-call JSON**
on-device, repeatably, within acceptable latency.

---

## M4 — Nepali I/O
Speak in, speak out — the whole point of the track.

- **In:** `SpeechRecognizer` with `Locale("ne","NP")`, offline pack; typed-goal fallback.
- **Out:** `TextToSpeech` Nepali for step narration ("म Settings मा गएँ"); bundled **Piper** Nepali
  voice (onnxruntime-android) as fallback.
- Narration formatter: turn each agent step into a natural Nepali sentence.

**Done when:** a spoken Nepali goal becomes text, and the app speaks Nepali step narration — both
fully offline (airplane mode).

---

## M5 — The agent loop (ReAct)
Wire M2–M4 into the perceive → reason → act → narrate loop. This is the product.

- Loop: live tree → prompt (system+tools + elements + goal + history) → parse tool call → execute →
  observe new tree → narrate → repeat until `finish()` or max-steps.
- Grounding by **element index → bounds** (never pixel-guessing); verify element before acting.
- History/state compaction so the loop stays within the model's context across many steps.

**Done when:** a 3–4 step Nepali task completes end-to-end on-device, narrating each step in Nepali.
*(M1–M5 done = the hackathon's 5 green spikes.)*

---

## M6 — Safety layer (responsible-AI feature, not an afterthought)
- **Read-only Narrate mode** = the always-works floor: reads any screen's Devanagari aloud, acts on
  nothing. Make it the default.
- **Confirmation gate:** irreversible actions (pay/send/delete) require an explicit spoken/tapped
  yes. Action allowlist.
- **Guardrails:** max-steps cap, stuck/loop detector, graceful error/retry states.

**Done when:** Narrate mode reads any screen; an irreversible action is blocked until confirmed;
runaway loops self-halt.

---

## M7 — Compose mission-control UI
Watching it think and act is the wow.

- Big Nepali mic button (`सुन्नुहोस्` / `सोध्नुहोस्`), live goal transcript.
- Streaming **Nepali action log** ("पढ्दैछु… Settings मा ट्याप गर्दै…").
- Element-highlight overlay on the target element; Narrate/Act toggle.
- Accessibility-first polish: big, calm, high-contrast, tasteful motion.

**Done when:** a first-time watcher can follow what the agent perceives, decides, and does — live.

---

## M8 — Evaluation harness (the math-club rigor)
- Task-suite runner over **8–10 scripted Nepali tasks** on 1–2 real apps (eSewa / Nagarik / Hamro
  Patro) with ground-truth success per task.
- Metrics: **task success rate**, **avg steps-to-completion**, **element-grounding accuracy**.
- Secondary: Devanagari read-aloud **CER/WER** vs a Tesseract `nep` baseline.
- Output one table + one bar chart for the slide.

**Done when:** runner prints success / steps / grounding across the suite, reproducibly, from your
own measured numbers.

---

## M9 — Demo hardening & fallbacks
- Signed APK pre-installed on a **demo phone** + a **backup phone**.
- **Plan B** documented and smoke-tested: laptop/ADB via `uiautomator2`, Gemma via Ollama — same
  agent logic, different backend.
- Pre-recorded backup demo video; scripted 90s run rehearsed ×3; airplane-mode moment verified.

**Done when:** you can deliver the demo with zero live Android debugging, and every failure mode has
a fallback.

---

## Build order & dependencies
`M1 → M2 → M3 → M4 → M5` is the critical spine (do strictly in order).
`M6, M7, M8` build on M5 and can interleave. `M9` is continuous once M5 is stable — keep the APK and
backup video current as you go.

**Discipline (unchanged from the plan):** Narrate mode + one rock-solid task + the eval numbers is a
complete, winnable submission on its own. Everything above M6 degrades gracefully to that floor.
