# (1) Product thinking

**Argus by Panoptes Inc** · System design, step 1 of 10 · Started Dec 29, 2026

**The question of this step:** why are we building this, and for whom?

| # | Topic | Status |
|---|---|---|
| 1 | Problem statement | ✅ Approved Dec 29, 2026 |
| 2 | Product goal | ✅ Approved Dec 29, 2026 |
| 3 | Prioritized use cases | ✅ Approved Dec 29, 2026 |
| 4 | Explicit non-goals | ✅ Approved Dec 29, 2026 |
| 5 | Business rules | ✅ Approved Dec 29, 2026 |
| 6 | Success metrics | Next |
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
| **Chat** | People describe a task, a problem or an app idea in normal words, and Argus does the work. Small jobs are free on their Mac. For big jobs, they can choose cloud AI and see the price first | Type Tamil, Hindi or English. Get text in the same language |

### What we must remember

- **Voice starts only with "Hey Argus".** No key starts it. fn + Control is only for dictation. So the wake word must work well, because there is no other way to start voice.
- **The free Chat uses a smaller model on the Mac.** It won't be as strong as cloud AI, and we must not promise that.
- **Mac first.** Windows comes last.

---

## 3. Prioritized use cases ✅

**The order:** 1. Dictation → 2. Voice control (Hey Argus) → 3. Chat

| # | Who, and when | What they do | What they get | When |
|---|---|---|---|---|
| **Dictation** | | | | |
| UC-D1 | Priya answers her manager in Slack | Holds fn + Control and speaks Tamil | Professional English at the cursor | First release |
| UC-D2 | A business analyst writes a weekly report in a web page | Speaks instead of typing | Clear paragraphs with punctuation | First release |
| UC-D3 | Someone mixes Tamil or Hindi with English | Speaks naturally | Correct English, with the same names and numbers | First release |
| **Voice control** | | | | |
| UC-V1 | Arun is cooking and can't touch the Mac | "Hey Argus, open YouTube and search for sambar recipe" | The search results are open | First release |
| UC-V2 | Arun is writing and remembers a call | "Hey Argus, remind me at 5 to call Ravi" | A reminder, without leaving his work | First release |
| UC-V3 | Arun is away from the keyboard and the sound is too loud | "Hey Argus, set the volume to 20" | A quieter Mac | First release |
| **Chat** | | | | |
| UC-C1 | Arun has a messy Downloads folder | Types "Put all PDFs in one folder" | A tidy folder, with Undo | First release |
| UC-C2 | Karthik's login page shows an error | Describes the error | A tested fix, free on his Mac | Later, phase 23 |
| UC-C3 | Meena wants a booking app for her salon | Describes her idea and answers easy questions | A checked app, built with cloud AI after she sees the price | Later, phase 27 |

### What we must remember

- **Dictation must keep the meaning.** Better wording can change it by accident. Code can check names and numbers, but a changed meaning is harder to catch, so we test this well.
- **Dictation works anywhere with a cursor, except password boxes.** We test ten apps first.
- **English is the normal result.** People can also choose text in the language they spoke.
- **More languages come later.**
- The details of each use case come in step 2, Requirements.

---

## 4. Explicit non-goals ✅

**Not now, maybe later**

| We don't build | Why |
|---|---|
| Windows version | The Mac version must work well first. Windows is phase 30 |
| More languages than English, Tamil and Hindi | Three languages done well are better than ten done badly |
| Photo and video making | It is a different product, and needs big models |
| Clicking by looking at the screen | It is slower and makes more mistakes than direct commands |
| Many AI helpers working together | It is hard to build and check, and the use cases don't need it |
| Our own app store | There are no users to fill it yet |

**Never**

| Argus never does this | Why |
|---|---|
| Presses Send in dictation | People always read their message first |
| Types passwords or makes payments | One mistake could cost someone money or an account |
| Uses the cloud without a yes | "Private" must be true |

### What we must remember

- **Languages will be the hardest one to keep.** Each new language needs its own tests, recordings and native speakers. We wait until Tamil and Hindi work well.
- When a new idea comes, we check this list before we say yes.

---

## 5. Business rules ✅

A business rule is always true, on every screen and in every version. If a feature breaks a rule, we change the feature, not the rule.

| # | Rule |
|---|---|
| **Money** | |
| BR1 | Everything that runs on the Mac is free |
| BR2 | An account is needed only for cloud AI |
| BR3 | One person never pays a subscription. They add $5 or $10 and use it up slowly |
| BR4 | Cloud AI starts only after the person sees the price and clicks yes |
| BR5 | A job never costs more than the person's limit |
| BR6 | Before we take payments, we check each cloud company's rules and get written approval where needed |
| BR7 | If a cloud job fails because of us, the person pays nothing |
| **Trust** | |
| BR8 | Words, files and voice stay on the Mac. Only an approved cloud job sends anything, and only the files it needs. The sound of a voice is never saved |
| BR9 | Risky steps need a yes: spoken for voice, clicked in Chat. No answer means no |
| BR10 | Argus says "done" only after it has checked |
| BR11 | Before the yes, Argus shows which company gets the files |
| **Always** | |
| BR12 | Added money never expires |
| BR13 | Free work continues with no balance and no internet |
| BR14 | Every kind of cloud job must earn more than it costs us |
| BR15 | People can delete all their data at any time |
| BR16 | **Show, then do.** For bigger jobs, Argus adds what the job needs to work well and safely. It shows useful extras in the plan, already selected, and the person can remove them before it starts. The price changes with the choice |

### What we must remember

- **BR7 covers only our own faults.** If someone presses Stop or reaches their limit, they pay for the work already done. Still open: what happens when a job finishes, but the result doesn't work well.
- **BR16 is for bigger jobs, such as building an app.** Simple commands stay simple, and dictation never adds anything. It works with skill files (expert guides), which we design in later steps.
- **BR14:** we pay the cloud company for every job, and the payment company takes a fee too. The price must include a small amount for Argus.
- **Cloud AI** can be OpenAI, Anthropic or maybe Google Gemini. None is chosen yet.
