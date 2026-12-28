# Argus: Product Requirements (PRD)

**Argus by Panoptes Inc** · Dec 28, 2026 · Draft for the founder's approval

This file says **what** we build, **for whom** and **why**. The screens are in `argus-app-flow.html` (approved Dec 28, 2026). The AI models are in `MODELS.md`. The work is in `phases/`.

---

## 1. Argus in one sentence

**Argus is a helper that lives on your Mac: you speak or type, and it does the work.**

## 2. The problem

| People have this problem | Today they do this |
|---|---|
| They have an idea for an app, but can't code | They try AI tools and get stuck on login, payments or errors |
| They think in Tamil or Hindi, but work in English | They write slowly, or copy text into a translator |
| They do many small tasks all day | They click through menus and windows |
| They pay about $20 a month for AI | They pay also in months when they hardly use it |

## 3. Who it is for

| Order | Who | Example | What they get |
|---|---|---|---|
| **1** | People who can't code, and vibe coders | Meena owns a salon and wants a booking app | Easy questions, a plan in plain words, a checked result |
| **2** | Technical people | Karthik builds web apps | Fast fixes on his own Mac, full details, full control |
| **3** | Teams and companies | A company with 30 people | One bill, limits, company rules. **After the paid launch** |

## 4. Three ways to use it

| | **Hey Argus** (voice) | **Dictation** | **Chat** |
|---|---|---|---|
| **For** | Doing things without hands | Writing in any app | Bigger jobs |
| **Start** | Say "Hey Argus", or hold fn | Hold fn + Control | Open the window and type |
| **Example** | "Open Notes and set the volume to 20" | Speak Tamil, and good English appears in Slack | "Put all my PDFs in one folder" |
| **Answers with** | English voice, and text in your language | Only the written text | Text |
| **Ends** | When you say "stop Argus" | When you let go of the keys | When you close it |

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
| D5 | Never change names, numbers, dates or meaning | First |
| D6 | Never press Send, and never act as a command | First |

### Chat
| # | It must | Release |
|---|---|---|
| C1 | Answer questions and do the same tasks as voice | First |
| C2 | Show the plan, the result and an Undo button | First |
| C3 | Fix bugs in a project folder and prove it with tests | Phase 23 |
| C4 | Build a whole app from an idea, using Claude | Phase 27 |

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
| **It costs money** | Use Claude | Shows the price. You click |
| Never | Passwords, payments, system files | Refuses |

**Safety for the spoken yes:** Argus first says exactly what will happen. It accepts the yes only from your voice, and only within 60 seconds. No answer means no.

## 7. Money

- Everything on your Mac is **free**.
- An account is needed **only for Claude**, never before.
- You add a small amount, such as $5, and use it up slowly. **No subscription** for one person.
- You see the price before the job, and it stops at your limit.
- Later, teams and companies pay per person.
- Anthropic, the company behind Claude, must agree in writing before we take the first payment.

## 8. Privacy

- What you say and type stays on your Mac.
- The sound of your voice is never saved.
- Only a job you approved for Claude leaves the Mac, with only the files it needs.
- One button deletes everything.

## 9. How we know it is good

| We measure | Goal |
|---|---|
| Testers who still use it every day after two weeks | At least half |
| Each everyday task works | 19 times out of 20 |
| Dangerous action without your yes | 0 |
| Dictated text you can send without changes | 9 of 10 messages |
| Wakes up by mistake | At most once an hour |
| Time from the end of the silence to the result | Under 1.5 seconds |

These are goals. Nothing in the new version has been measured yet.

## 10. What we don't build now

Photos and videos · Windows (phase 30) · clicking by looking at the screen · many AI helpers working together · its own app store.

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

*History: Dec 28, 2026, new plain version. The first draft is kept in `~/ARGUS 1.1/old/PRD_first_draft.md`. New today: a spoken yes for voice, a click for Chat, and an account only for Claude.*
