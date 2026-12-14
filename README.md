<h1 align="center">Shabi ul Hassan</h1>

<p align="center">
  AI Automation Engineer · Co-Founder & CTO, MASK AI
</p>

<p align="center">
  <a href="https://shabi-ux-folio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/shabi-ul-hassan1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:shabiulhassan2003@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build AI voice agents and the automation behind them: agents that answer calls, book appointments into the CRM and hand off to people cleanly, wired into the systems a business already runs.

The AI is usually the easy part. The hard part is the calendar that shows cancelled meetings as busy, the double booking in the seconds before confirmation, the integration that fails silently. I build for that: shadow environments, test twins of live workflows, and alerts on every failed step.

## What I work on

- **Voice and chat agents:** Voiceflow agents with playbooks, custom tools and knowledge bases, on the OpenAI and Claude APIs
- **Automation and integrations:** Make.com scenarios and REST APIs connecting CRMs, calendars, phone, SMS and ad platforms
- **Production reliability:** error alerting, audit checks and test copies of live workflows, so changes ship safely

## Featured work

| Project | What it is |
| --- | --- |
| **[pipecat-receptionist](https://github.com/shabihassan1/pipecat-receptionist)** | My open-source AI phone receptionist on Pipecat, for a fictional plumbing business. It books appointments into a calendar that can't double-book, handles silence, coughs and transfers to a person, and switches LLM provider mid-call when one fails. Bring your own keys: Gemini, Groq, OpenAI, Anthropic, Deepgram, Cartesia, ElevenLabs or local Piper. |
| **[AI Phone Receptionist](https://shabi-ux-folio.vercel.app/projects/ai-phone-receptionist)** | A voice agent for a US business that answers every inbound call, books appointments into the CRM against live availability and transfers the rest. Voiceflow and Make.com. Client work, so the code is private; the case study is public. |
| **[CRM Quotes & AI Takeoff Features](https://shabi-ux-folio.vercel.app/projects/supply-chain-saas-modules)** | For a US B2B SaaS company in the industrial supply chain: a CRM quotes module I built end to end (Python GraphQL API and Next.js UI), plus AI product cross-referencing and blueprint quantity checks in their construction takeoff tool. Client work. |

## Open source

I contribute to [Pipecat](https://github.com/pipecat-ai/pipecat), the open-source Python framework for real-time voice AI agents. I go after the same kind of failure I build against in client work: quiet in a demo, costly on a real call. Every report comes with a reproduction script, and every fix with regression tests. Several of these came from building [pipecat-receptionist](https://github.com/shabihassan1/pipecat-receptionist), my open-source AI phone receptionist on Pipecat.

| Contribution | Status |
| --- | --- |
| [Gemini `run_inference` returned the model's reasoning instead of its answer](https://github.com/pipecat-ai/pipecat/pull/7081), which broke context summaries, LLM classifiers and voicemail detection whenever thought summaries were on | Merged |
| [Pipecat's Piper voice imported a package name that piper-tts 1.9 renamed](https://github.com/pipecat-ai/pipecat/pull/7279), so every import raised a deprecation warning | Merged |
| [The development runner crashed on Windows when its output was redirected to a file](https://github.com/pipecat-ai/pipecat/pull/7278) | Merged |
| [The bot went silent after a cough interrupted it while a background tool was running](https://github.com/pipecat-ai/pipecat/pull/7130) | In review |
| [OpenAI `run_inference` sent two conflicting token limits](https://github.com/pipecat-ai/pipecat/pull/7102), so a summary's limit wasn't guaranteed to apply | In review |
| [Phone calls clipped speech marked as uninterruptible](https://github.com/pipecat-ai/pipecat/issues/7127) (Twilio, Telnyx, Plivo and other telephony providers) | Reported; [Twilio fix](https://github.com/pipecat-ai/pipecat/pull/7301) in review, which I tested with a timing sweep |
| [The "are you still there?" timer never restarted after a tool that doesn't trigger a reply](https://github.com/pipecat-ai/pipecat/issues/7128) | Reported |
| [A turn could end on the first half of an utterance when the speech-to-text service delivered it as two final transcripts](https://github.com/pipecat-ai/pipecat/issues/7306), which then interrupted the bot's reply | Reported; [community fix](https://github.com/pipecat-ai/pipecat/pull/7362) in review, which I tested |
| [An interruption reported a time-to-first-byte metric for an LLM request that never produced output](https://github.com/pipecat-ai/pipecat/issues/7307) | Reported; [community fix](https://github.com/pipecat-ai/pipecat/pull/7310) in review, which I tested |

## Stack

| Area | Tools |
| --- | --- |
| Conversational AI | Voiceflow, OpenAI API, Claude API, Gemini, LangChain, RAG, tool calling, knowledge bases |
| Automation | Make.com, webhooks, REST APIs, JSON |
| Integrations | GoHighLevel, RingCentral, Google Calendar, Google Sheets, Facebook Conversions API |
| Engineering | Python, FastAPI, GraphQL, JavaScript, TypeScript, React.js, Next.js, Node.js, PostgreSQL, Redis, FAISS, Docker, Git, CI/CD |
| Data and ML | SQL, Pandas, NumPy, Scikit-learn, Neo4j, Hugging Face |

## Background

- BS Computer Science, FAST-NUCES Islamabad, 2025
- Neo4j Certified Professional · Generative AI with Large Language Models · Machine Learning Specialization (DeepLearning.AI)

## Contact

Need a voice agent or an automation that has to work reliably in production? Email **shabiulhassan2003@gmail.com** with what you're building, who it's for and your timeline.
