# (1) Product thinking

**Argus by Panoptes Inc** · System design, step 1 of 10 · Started Dec 29, 2026

**The question of this step:** why are we building this, and for whom?

| # | Topic | Status |
|---|---|---|
| 1 | Problem statement | ✅ Approved Dec 29, 2026 |
| 2 | Product goal | ✅ Approved Dec 29, 2026 |
| 3 | Prioritized use cases | Next |
| 4 | Explicit non-goals | Not started |
| 5 | Business rules | Not started |
| 6 | Success metrics | Not started |
| 7 | Assumptions | Not started |
| 8 | Constraints | Not started |

*`PRD.md` already has first versions of some of these. "Not started" means we have not gone through the topic together yet.*

---

## 1. Problem statement ✅

> People know what they want to say, do or build, but turning it into finished work on a computer takes too much time, typing or technical knowledge. It is even harder when they think in Tamil or Hindi and must write in English.

| Part of Argus | Who has the problem | What is hard today | Why today's options aren't enough |
|---|---|---|---|
| **Dictation** | Business analysts, and people who write reports and messages | They type long texts every day, often in a language they don't think in | They copy text into an AI tool, fix it, copy it back and switch tabs |
| **Hey Argus** | People who work on a Mac all day, or have busy hands | Small tasks break their focus: finding a file, switching apps, adding a reminder | Siri AI doesn't list Tamil or Hindi. It works in other companies' apps only if they add support |
| **Chat** | Vibe coders and non-technical people, including owners who can't code | They have an idea, but need a developer to build it | AI leaves out important parts unless they ask |

**Primary users:** the people in the table above.
**Secondary users:** technical people, and owners buying for a team.

**Side problem:** paying about $20 a month for AI they hardly use.

### Example

Arun is writing a report and remembers a call at 5. Today he leaves the report, opens Reminders, clicks, types and goes back. With Argus he says, "Hey Argus, remind me at 5 to call Ravi", and keeps writing.

### What we must remember

- **Hey Argus is the weakest of the three problems.** One small task costs only a few seconds. It matters when it happens many times a day, or when hands are busy.
- **Voice control alone is not special.** Other apps already do it. Argus can be different with Tamil and Hindi, offline, with a safety check. See `COMPETITORS.md`.
- **Not proven yet.** This comes from the founder's own knowledge and Claude's draft for Hey Argus, not from user tests.

---

## 2. Product goal ✅

> People say or type what they want in Tamil, Hindi or English, and get finished work on their computer. They need less typing, less switching between apps and no technical knowledge. Nothing risky happens without their yes.

| Part | What gets better | Languages |
|---|---|---|
| **Dictation** | People speak naturally and get clear, professional text right where they are writing. They don't need another tab to translate or improve it | Speak Tamil, Hindi or English. Get English, or the language you spoke |
| **Hey Argus** | People can use their Mac when their hands are busy or they are away from the keyboard | Speak Tamil, Hindi or English. Argus speaks English and shows text in your language |
| **Chat** | People describe a task, a problem or an app idea in normal words, and Argus does the work. Small jobs are free on their Mac. For big jobs, they can choose Claude and see the price first | Type Tamil, Hindi or English. Get text in the same language |

### What we must remember

- **Voice starts only with "Hey Argus".** No key starts it. fn + Control is only for dictation. So the wake word must work well, because there is no other way to start voice.
- **The free Chat uses a smaller model on the Mac.** It won't be as strong as Claude, and we must not promise that.
- **Mac first.** Windows comes last.
