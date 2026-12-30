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
| 6 | Success metrics | ✅ Approved Dec 29, 2026 |
| 7 | Assumptions | ✅ Approved Dec 29, 2026 |
| 8 | Constraints | ✅ Approved Dec 29, 2026 |
| Extra | Winning points | ✅ Approved Dec 29, 2026 |

**Step 1 is finished.** Reviewed Dec 29, 2026.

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
| More languages than English, Tamil and Hindi | Three languages done well are better than ten done badly. **Planned for the second version:** Spanish, Mandarin, Arabic, French, Portuguese, German, Japanese and Korean |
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
| BR8 | Words, files and voice stay on the Mac. Only an approved cloud job sends anything: the person's request and only the files it needs. The sound of a voice is never saved |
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

---

## 6. Success metrics ✅

**The main number:** at least half of the testers still use Argus every day after two weeks.

| | We measure | Goal |
|---|---|---|
| **Dictation** | Messages people can send without changing them | 9 of 10 |
| | Names, numbers or dates changed by mistake | 0 |
| **Voice control** | Each everyday task works | 19 of 20 times |
| | Argus wakes up by mistake | At most once an hour |
| | Time from the end of the silence to the result | Under 1.5 seconds |
| **Safety and privacy** | Risky actions without a yes | 0 |
| | Words leaving the Mac without a yes | 0 |
| **Chat, later** | People who can't code and get a working app | 5 of 5 |

### What we must remember

- **These are goals.** Nothing in the new version has been measured yet.
- **The zeros are strict.** One failure stops the release until it is fixed.
- **Five to ten testers is a small group.** We also ask each person why they stayed or stopped.
- **Testers must agree to share simple counts.** We never collect their words.
- **Payments have no number yet.** We choose one in phase 28, for example how many people add money a second time.

---

## 7. Assumptions ✅

An assumption is something we believe but have not proved yet. We check it before we build too much on it.

| # | We believe | Example | If we are wrong | How we check |
|---|---|---|---|---|
| **Can we build it?** | | | | |
| AS1 | The AI on the Mac is good and fast enough | Priya speaks Tamil and gets English in about two seconds, without internet | Free and local Argus doesn't work | Test the models before step 6 |
| AS2 | Better wording keeps the meaning | "I may come" must not become "I will come" | People stop trusting dictation | Tamil and Hindi speakers compare the texts |
| AS3 | "Hey Argus" works every time | Arun is cooking and has no other way to start | Voice control isn't useful | The 20-hour test, phase 11 |
| AS4 | A Mac with 8 GB of memory is enough | Many people have a small Mac | Only 16 GB Macs can use Argus | Test on a real 8 GB Mac |
| **Will people want it?** | | | | |
| AS5 | People want to speak Tamil or Hindi and send English | Some may prefer to type simple English | The first winning point is weak | See what testers really use, phase 20 |
| AS6 | People are happy to speak to their Mac at work | Priya sits next to five colleagues | People use Argus only when alone | Ask the testers where they used it, phase 20 |
| **Can it be a business?** | | | | |
| AS7 | People will add money for cloud AI | Meena adds $5 to build her app | Many users, but no income | Count the first paying people, phase 28 |
| AS8 | The cloud AI companies allow what we do | We use their AI in our product and take money for it | We change company or plan | Read their rules, and ask where it isn't clear |

### What "good enough" means, and what we do if it fails

*For AS2, never changing the meaning is the goal. 98 of 100 is the pass mark for the first release.*

| # | Good enough | If it fails |
|---|---|---|
| AS1 | The brain gets 95 of 100 test sentences right. Dictated text appears in under 2 seconds | Try the backup model, or make the local job smaller |
| AS2 | Meaning kept in 98 of 100 texts. No name, number or date changed | Use the Exact style, which changes less |
| AS3 | Hears 19 of 20 calls. Wakes by mistake at most once an hour | Train it with more voices. Voice control is not released until it passes |
| AS4 | Uses at most 4 GB and gets 85 of 100 right | Say honestly that Argus needs 16 GB |
| AS5 | No number yet. We count daily use, if the testers agree | English dictation leads. Tamil and Hindi support it |
| AS6 | No number yet. We ask where people used it, and where they didn't | Focus on people at home or in private rooms, and test a quiet voice |
| AS7 | Ten paying people, and every kind of job earns more than it costs | Change the price or what we sell |
| AS8 | Every company we use allows it, in writing where needed. Checked before phase 26 | Use another company |

**The most important one is AS1.** If it is wrong, most of the others don't matter. So we test it first.

---

## 8. Constraints ✅

A constraint is a limit we can't change, so we design around it.

| # | The limit | What it means for our design |
|---|---|---|
| CO1 | **Memory.** Argus may use at most 8 GB on a 16 GB Mac, and 4 GB on an 8 GB Mac | Models take turns. Two big models never run together |
| CO2 | **Apple's permissions.** The user must allow the microphone and control of other apps | Argus explains why it asks, and what still works without it |
| CO3 | **Only Macs with an Apple chip** (M1 or newer) | We check the Mac before the download and say so clearly |
| CO4 | **Model licences.** Each model has rules for its use | We use only models that we may sell a product with |
| CO5 | **Download size.** The first download is about 6 GB | We show the size, allow a pause, and continue later |
| CO6 | **Cloud companies decide** their prices and rules | We check prices often, and make it possible to change company |
| CO7 | **One person builds Argus** | One phase at a time, small and finished |

---

## Extra: Winning points ✅

Reasons to choose Argus over another app.

| # | Winning point | What we must remember |
|---|---|---|
| 1 | **Speak English, Tamil or Hindi, and get professional English in one step**, right at the cursor | Some other apps translate offline too. We must win with quality |
| 2 | **Add $5 or $10 and use it slowly.** It never expires, and work on the Mac is free | Only for cloud AI. It is easy to copy |
| 3 | **Private and local** | Only an approved cloud AI job leaves the Mac. Others offer this too, so we must prove it with tests |

The research is in `COMPETITORS.md`.
