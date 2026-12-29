# Argus: Product Requirements (PRD)

**Argus by Panoptes Inc** · Dec 28, 2026 · Draft for the founder's approval

This file says **what** we build, **for whom** and **why**. The screens are in `argus-app-flow.html` (approved Dec 28, 2026). The AI models are in `MODELS.md`. The work is in `phases/`.

---

## 1. Argus in one sentence

**Argus is a helper that lives on your Mac: you speak or type, and it does the work.**

## 2. The problem

> People know what they want to say, do or build, but turning it into finished work on a computer takes too much time, typing or technical knowledge. It is even harder when they think in Tamil or Hindi and must write in English.

| Part of Argus | Who has the problem | What is hard today | Why today's options aren't enough |
|---|---|---|---|
| **Dictation** | Business analysts, and people who write reports and messages | They type long texts every day, often in a language they don't think in | They copy text into an AI tool, fix it, copy it back and switch tabs |
| **Hey Argus** | People who work on a Mac all day, or have busy hands | Small tasks break their focus: finding a file, switching apps, adding a reminder | Siri AI doesn't list Tamil or Hindi. It works in other companies' apps only if they add support |
| **Chat** | Vibe coders and non-technical people, including owners who can't code | They have an idea, but need a developer to build it | AI leaves out important parts unless they ask |

**Side problem:** paying about $20 a month for AI they hardly use.

*Approved Dec 29, 2026. More detail: `System design/(1) Product thinking.md`.*

### Product goal

> People say or type what they want in Tamil, Hindi or English, and get finished work on their computer. They need less typing, less switching between apps and no technical knowledge. Nothing risky happens without their yes.

| Part | What gets better | Languages |
|---|---|---|
| **Dictation** | People speak naturally and get clear, professional text right where they are writing. They don't need another tab to translate or improve it | Speak Tamil, Hindi or English. Get English, or the language you spoke |
| **Hey Argus** | People can use their Mac when their hands are busy or they are away from the keyboard | Speak Tamil, Hindi or English. Argus speaks English and shows text in your language |
| **Chat** | People describe a task, a problem or an app idea in normal words, and Argus does the work. Small jobs are free on their Mac. For big jobs, they can choose cloud AI and see the price first | Type Tamil, Hindi or English. Get text in the same language |

*Approved Dec 29, 2026.*

## 3. Who it is for

| Order | Who | Example | What they get |
|---|---|---|---|
| **1. Primary** | Vibe coders and non-technical people, including owners who can't code | Meena owns a salon and wants a booking app | Easy questions, a plan in plain words, a checked result |
| **1. Primary** | Business analysts, and people who write reports and messages | Priya thinks in Tamil and writes to her team in English | Speaking instead of typing, and good English at the cursor |
| **1. Primary** | People who work on a Mac all day, or have busy hands | Arun adds a reminder while he writes a report | Small tasks done by voice |
| **2. Secondary** | Technical people | Karthik builds web apps | Fast fixes on his own Mac, full details, full control |
| **3. Secondary, later** | Owners buying for a team, and companies | A company with 30 people | One bill, limits, company rules. **After the paid launch** |

## 4. Three ways to use it

| | **Hey Argus** (voice) | **Dictation** | **Chat** |
|---|---|---|---|
| **For** | Doing things without hands | Writing in any app | Bigger jobs |
| **Start** | Say "Hey Argus". No key | Hold fn + Control | Open the window and type |
| **Example** | "Open Notes and set the volume to 20" | Speak Tamil, and good English appears in Slack | "Put all my PDFs in one folder" |
| **Answers with** | English voice, and text in your language | Only the written text | Text |
| **Ends** | When you say "stop Argus" | When you let go of the keys | When you close it |

### Main use cases, most important first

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

*Approved Dec 29, 2026. UC means use case.*

## 5. What it must do

**First release** means the version that 5 to 10 testers get in phase 20.

### Hey Argus
| # | It must | Release |
|---|---|---|
| V1 | Keep listening until "stop Argus". It never closes by itself | First |
| V2 | Go quiet at once when you start speaking | First |
| V3 | Wait 2.5 seconds of silence before it starts. You can choose 2 to 3 | First |
| V4 | Treat "…and also" after a pause as the same job | First |
| V5 | Never read a plan aloud | First |
| V6 | Understand English, Tamil and Hindi | First |
| V7 | React to your voice, not to the TV or other people | First |
| V8 | Do 50 everyday Mac tasks | First |

### Dictation
| # | It must | Release |
|---|---|---|
| D1 | Show your words while you speak | First |
| D2 | Put the final text where your cursor is | First |
| D3 | Turn Tamil or Hindi into English, if you want that | First |
| D4 | Write better: Professional, Casual or Exact | First |
| D5 | Never change names, numbers, dates or meaning. For meaning, never is the goal, and 98 of 100 texts is the pass mark for the first release | First |
| D6 | Never press Send, and never act as a command | First |

### Chat
| # | It must | Release |
|---|---|---|
| C1 | Answer questions and do the same tasks as voice | First |
| C2 | Show the plan, the result and an Undo button | First |
| C3 | Fix bugs in a project folder and prove it with tests | Phase 23 |
| C4 | Build a whole app from an idea, using cloud AI | Phase 27 |

### For everything
| # | It must | Release |
|---|---|---|
| A1 | Work free, without internet and without an account | First |
| A2 | Ask before anything risky (see section 6) | First |
| A3 | Say "done" only after checking | First |
| A4 | Work on Macs with 16 GB memory, and with 8 GB if our test passes | First |

## 6. When Argus asks you first

| Situation | Example | Argus |
|---|---|---|
| Nothing can go wrong | Open an app | Does it |
| It can be undone | Rename a file | Does it, with Undo |
| **Risky, or can't be undone** | Delete forever, send a message | **Voice: you say yes. Chat: you click.** |
| **It costs money** | Use cloud AI | Shows the price. You click |
| Never | Passwords, payments, system files | Refuses |

**Safety for the spoken yes:** Argus first says exactly what will happen. It accepts the yes only from your voice, and only within 60 seconds. No answer means no.

## 7. Money

- Everything on your Mac is **free**.
- An account is needed **only for cloud AI**, never before.
- You add a small amount, such as $5, and use it up slowly. **No subscription** for one person.
- You see the price before the job, and it stops at your limit.
- Later, teams and companies pay per person.
- Before the first payment, we check the rules of every cloud AI company we use, and get written approval where it is needed.

### Business rules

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

*Approved Dec 29, 2026. BR means business rule.*

## 8. Privacy

- What you say and type stays on your Mac.
- The sound of your voice is never saved.
- Only a job you approved for cloud AI leaves the Mac: your request and only the files it needs.
- One button deletes everything.

## 9. How we know it is good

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

These are goals. Nothing in the new version has been measured yet.

*Approved Dec 29, 2026.*

## 10. What we don't build now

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

*Approved Dec 29, 2026.*

## 11. The biggest risks

| Risk | What we do |
|---|---|
| We build too much before anyone uses it | Testers get it in phase 20. Then we decide again |
| The AI on the Mac is too slow or not smart enough | We test this first, in phases 2 to 4 |
| Apple or OpenAI offers the same | We win with Tamil and Hindi, privacy, and asking before risky things |
| The first release earns no money | Its job is to prove that people come back |

## 12. Still open

1. What should people try first? My suggestion: **dictation**, because it is easy and useful in the first minute.
2. Which exact 50 tasks?
3. Dates. We set them after phase 4.

---

*History: Dec 28, 2026, new plain version. The first draft is kept in `~/ARGUS 1.1/old/PRD_first_draft.md`. New today: a spoken yes for voice, a click for Chat, and an account only for cloud AI. Dec 29, 2026: the problem statement approved by the founder; sections 2 and 3 rewritten, and people who write reports added to the primary users. Voice starts only with "Hey Argus"; holding fn was removed. The product goal was approved and added to section 2, and the use cases to section 4. Section 10, the non-goals, was approved. The cloud is no longer only one company: "Cloud AI" can be OpenAI, Anthropic or maybe Google Gemini. The sixteen business rules were approved and added to section 7. The success metrics in section 9 were approved. D5, BR8 and section 8 were made more exact.*
