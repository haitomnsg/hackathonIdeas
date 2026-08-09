GIBL AI/ML Hackathon 2026
Problem Statement Explorer
4 tracks · Multi-agent AI · Nepali banking context

Voice Banking
Conversational AI

Track C — Conversational AI
Multilingual Voice Banking Sahayak
A generative AI voice assistant that converses fluently in English, Nepali, and code-switched 'NepGlish', maintains multi-turn context, and autonomously executes banking actions through tool-use.

Apply for this Track

Real-world scenario
Bikash calls the bank in a panic: "Mero card harayo, please card band garnus — ani mero last 5 transactions pani bataunu." (My card is lost, please block my card — also tell me my last 5 transactions.) The Sahayak must understand code-switched Nepali-English, confirm identity via voice biometrics, call the card-blocking API, and respond naturally in NepGlish.

Suggested tech stack
Whisper (fine-tuned)
GPT-4o / Claude
LangChain tools
Coqui TTS / Google TTS
WebRTC
IndicNLP

Agent pipeline
Click or hover each node to learn its role

Track C — Conversational AI
🎤
STT Agent
Nepali/NepGlish ASR
Localized ASR fine-tuned on Nepali phonetics using Whisper. Handles background noise (bazar sounds, traffic), multiple accents, and arbitrary mid-sentence language switches.

🌐
NLU Agent
Intent + entity extract
Extracts user intent (block card, balance inquiry, transfer) and entities (amount, recipient, account) from NepGlish input. Uses IndicNLP for Devanagari entity recognition.

💡
LLM Core
Context + tool-use
GPT-4o/Claude maintains full conversation context across turns. References earlier statements ("the transaction I mentioned before"). Decides when to call banking tools vs. ask for clarification.

🔧
Action Agent
Block card, balance API
Executes banking actions via authenticated API calls: card block/unblock, balance inquiry, mini-statement, fund transfer initiation, complaint logging. Always confirms destructive actions first.

🔊
TTS Agent
Localized voice output
Coqui/Google TTS synthesizes natural-sounding NepGlish responses. Adjusts formality based on the user's speech register. Handles mid-conversation tool call failures gracefully.

Technical specifications
Languages	English, Nepali (Devanagari), NepGlish (code-switched mid-sentence)
STT requirements	Localized ASR fine-tuned on Nepali phonetics; handle background noise (bazar, vehicles)
Banking actions	Balance inquiry, card block/unblock, mini-statement, fund transfer initiation, complaint logging
Context memory	Maintain multi-turn context; refer back to earlier turns ("the transaction I mentioned before")

Key challenges to solve
1
NepGlish has no standardized grammar — handle arbitrary code-switching mid-sentence
2
Low-resource Nepali ASR: limited labeled training data compared to English
3
Proactive safety: confirm destructive actions (card block) before executing
4
Graceful degradation when tool calls fail mid-conversation