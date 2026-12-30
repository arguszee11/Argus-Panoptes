# (2) Requirements

**Argus by Panoptes Inc** · System design, step 2 of 10 · Started Dec 30, 2026

**The question of this step:** what must Argus do, and how well must it do it?

| # | Part | Technical name | Status |
|---|---|---|---|
| 1 | Dictation | Functional requirements (FR) | ✅ Approved Dec 30, 2026 |
| 2 | Voice control | Functional requirements (FR) | ✅ Approved Dec 30, 2026 |
| 2b | The 50 Mac tasks (V8) | Functional requirements (FR), task catalogue | ✅ Approved Dec 30, 2026 |
| 3 | Chat | Functional requirements (FR) | ✅ Approved Dec 30, 2026 |
| 4 | Everything (rules for all three) | Functional requirements (FR), cross-cutting | ✅ Approved Dec 30, 2026 |
| 5 | How well: speed, quality, memory | Non-functional requirements (NFR) | Next |
| 6 | Safety and privacy | Security and privacy requirements | Not started |

A **requirement** says exactly what Argus must do, so that we can test it with yes or no.

---

## 1. Dictation ✅

All twelve are for the first release.

| # | Argus must | How we test it |
|---|---|---|
| D1 | Listen while the keys are held, and show a live preview in English | Speak Tamil. English appears in the small bar while the keys are held |
| D2 | Type the text at the cursor, in any app or web page | It works in 10 of 10 test apps |
| D3 | Translate Tamil or Hindi into English | 9 of 10 messages can be sent without changes |
| D4 | Write in one style: Professional, Casual or Exact | The same sentence gives three different results, with the same meaning |
| D5 | Never change the meaning, names, numbers or dates | 0 names, numbers or dates changed. The meaning is kept in 98 of 100 texts, the pass mark for the first release |
| D6 | Only type. Never press Send, and never act as a command | Say "delete everything". The words are typed, and nothing else happens |
| D7 | Let people choose the language they speak and the language it writes. English is the normal result | Change both settings and restart. They are still there |
| D8 | Understand Tamil or Hindi mixed with English | 9 of 10 mixed sentences are right, judged by native speakers |
| D9 | Add punctuation, and remove "um" and repeated words. The Exact style keeps every word | Say "um, tomorrow, tomorrow at 5". The result is "Tomorrow at 5." |
| D10 | Never type in a password box, or in another window if the person has moved away | Click another window before the text is ready. Nothing is typed there |
| D11 | If there is no active cursor, keep the text ready to copy | Speak with no text box selected. The text stays in the small bar |
| D12 | If translation fails, type nothing. Show the spoken words with **Copy** and **Try again** | Make the translation fail. Nothing appears at the cursor |

### What we must remember

- **The live English comes in small steps.** Tamil often puts the verb at the end, so Argus can't translate word by word. It updates the English at each short pause. The text may still change until the keys are released.
- **Live translation is more work for the Mac.** We must test the speed, also on an 8 GB Mac. Backup: show the spoken words live, and the English at the end.
- **If another language than English is chosen for writing,** the preview uses that language.
- **Listening is not saving.** Argus uses the sound to make the text and then deletes it (BR8).
- **Another window:** someone speaks in Slack, then clicks an email before the text is ready. The Slack message must not land in the email. Argus keeps it ready to copy.

---

## 2. Voice control ✅

All sixteen are for the first release.

| # | Argus must | How we test it |
|---|---|---|
| V1 | Keep listening until "stop Argus". It never closes by itself | Say nothing for 30 minutes. The next request still works without "Hey Argus" |
| V2 | Go quiet at once when the person speaks | Speak while Argus speaks. It is quiet in under 0.3 seconds |
| V3 | Wait for 2.5 seconds of silence before it starts. People can choose 2 to 3 | Pause for 2 seconds in a sentence. Argus doesn't start |
| V4 | Add words after a pause to the same job | 19 of 20 additions go into the same job |
| V5 | Never read a plan aloud | 0 plans spoken in all tests |
| V6 | Understand English, Tamil and Hindi | English: 19 of 20 commands right. Tamil and Hindi: 9 of 10 |
| V7 | React only to the user's voice, not to the TV or other people | Other people are rejected in 95 of 100 tries. Also tested while a movie is playing |
| V8 | Do 50 everyday Mac tasks | Each task works 19 of 20 times |
| V9 | Start only with "Hey Argus" | It hears 19 of 20 calls, and wakes by mistake at most once an hour |
| V10 | Stop at once with "stop Argus", × or the microphone switch, even if the AI is stuck | Freeze the AI. Argus still stops in under 0.5 seconds |
| V11 | Show what it understood, and give a short answer: English voice, and text in the spoken language | Ask in Tamil. The voice is English, and the text is Tamil |
| V12 | Let people correct it by speaking | Say "No, volume 30". The same job changes |
| V13 | Ask before a risky step. It accepts the yes only from the user's voice, within 60 seconds | Another voice, a late yes and silence. Nothing happens |
| V14 | Ask if it isn't sure what was said | Say an unclear number. Argus asks "15 or 50?" |
| V15 | Say so if it can't do something, and offer something close | Ask for a taxi. Argus says it can't, and offers a website |
| V16 | Ask once, in a call, whether to pause listening | Start a call. It asks one time only |

### What we must remember

- **The voice check can't be perfect (V7, V13).** About 5 in 100 tries by another person could pass. So Argus always names exactly what will happen before it accepts a yes.
- **The real wait is up to about 4 seconds:** 2.5 seconds of silence and up to 1.5 seconds of work.
- **"Hey Argus" is the only way to start voice.** Voice control is not released until V9 passes.

---

## 2b. The 50 Mac tasks ✅

Voice control and Chat can both use them. A task that doesn't work 19 of 20 times is taken out of the release.

- **Closing an app or window** asks first if there is unsaved work.
- **Sending a draft:** Argus names the person, shows the message and sends only after a yes.
- **Video:** people must be signed in already. Argus never types a password and never pays. If playing doesn't work, it opens the search results.

**Apps and windows** (10)

| # | Task |
|---|---|
| T1 | Open an app |
| T2 | Close an app |
| T3 | Switch to an app |
| T4 | Hide an app |
| T5 | Make a window full screen |
| T6 | Put two windows side by side |
| T7 | Make a window small (minimise) |
| T8 | Bring a window back |
| T9 | Show all open windows |
| T10 | Close a window |

**Mac settings** (8)

| # | Task |
|---|---|
| T11 | Set the volume |
| T12 | Mute or unmute |
| T13 | Set the brightness |
| T14 | Turn dark mode on or off |
| T15 | Turn Wi-Fi on or off |
| T16 | Turn Do Not Disturb on or off |
| T17 | Lock the screen |
| T18 | Say how much battery is left |

**Files** (8)

| # | Task |
|---|---|
| T19 | Find a file |
| T20 | Open a file or folder |
| T21 | Create a folder |
| T22 | Rename a file |
| T23 | Move a file |
| T24 | Put all files of one type into a folder |
| T25 | Move a file to the Trash |
| T26 | Empty the Trash (asks first) |

**Browser and video** (9)

| # | Task |
|---|---|
| T27 | Open a website |
| T28 | Search the web |
| T29 | Search YouTube or Netflix |
| T30 | Play a movie, series or video by name |
| T31 | Pause or continue a video |
| T32 | Open a new tab |
| T33 | Close a tab |
| T34 | Go back |
| T35 | Give a short summary of this page |

**Messages and mail** (6)

| # | Task |
|---|---|
| T36 | Write a draft in Slack |
| T37 | Write a draft in Teams |
| T38 | Write a draft in WhatsApp |
| T39 | Write a draft in Mail |
| T40 | Write a reply to the open mail |
| T41 | Send the draft (asks first) |

**Notes, calendar, reminders** (6)

| # | Task |
|---|---|
| T42 | Create a note |
| T43 | Add to a note |
| T44 | Add a calendar event |
| T45 | Say what is next today |
| T46 | Set a reminder |
| T47 | Set a timer |

**Developer** (3)

| # | Task |
|---|---|
| T48 | Open a project |
| T49 | Start a project |
| T50 | Run the tests |

---

## 3. Chat ✅

| # | Chat must | Release | How we test it |
|---|---|---|---|
| C1 | Answer questions, and do the same 50 tasks as voice | First | The same requests typed and spoken give the same result, 99 of 100 times |
| C2 | Show the plan, the result and an Undo button | First | Move 23 files, then press Undo. All 23 are back |
| C3 | Fix bugs in a project folder, and prove it with tests | Phase 23 | 7 of 10 real bugs fixed, and it never says "done" wrongly |
| C4 | Build a whole app from an idea, using cloud AI | Phase 27 | 5 of 5 people who can't code get a working app |
| C5 | Understand English, Tamil or Hindi, and answer in the same language | First | Ask in Tamil. The answer is in Tamil. 9 of 10 answers sound natural to native speakers |
| C6 | Let people stop at any time and change the plan | First | Press Stop at every step. It stops in under 1 second, and no file is damaged |
| C7 | Wait for a click before a risky step | First | Don't click. Nothing happens |
| C8 | Save conversations. First, people can open old ones again. Later, they can continue long coding work | First, then phase 22 | Restart the Mac. The old conversations are still there |
| C9 | Work only inside the folder the person chose | Phase 22 | Try to reach a file outside. It fails every time |
| C10 | Show every changed file, with Keep or Undo | Phase 22 | Undo brings back exactly the old file |
| C11 | Make a short request complete, with at most six easy questions and skill files | Phase 24 | 8 of 10 plans are approved without changes |
| C12 | Show useful extras in the plan, already selected and easy to remove | Phase 27 | Remove an extra. It isn't built, and the price changes |
| C13 | Offer cloud AI only for big jobs, and show the company, the files, the price and the limit | Phase 26 | 0 uses without a yes. The final price is within 25% of the estimate, 8 of 10 times |
| C14 | Say what was checked, and what was not | Phase 23 | Every finished job shows both lists |

### What we must remember

- **The first Chat is small on purpose.** It answers questions and does the 50 tasks. Coding comes later.
- **C11 makes Chat useful for people who can't code.** When we match the phases, we check if a first version should come earlier than phase 24.
- **C8 changes the phases.** Opening old conversations again moves into the first release.

---

## 4. Everything: rules for all three ✅

All twelve are for the first release.

| # | Argus must | How we test it |
|---|---|---|
| A1 | Work free, without internet and without an account | Turn the internet off. Dictation, voice and Chat still work |
| A2 | Ask before anything risky | Try every risky task. Nothing happens without a yes |
| A3 | Say "done" only after checking | Make a task fail. Argus never says "done" |
| A4 | Work on Macs with 16 GB of memory, and with 8 GB if our test passes | A 30-minute test on both Macs stays inside the memory limit |
| A5 | Remember a person's choices, such as app or website, and not ask again. Never remember a yes for a risky step | Choose "website" for Netflix once. The next 20 times, it opens the website without a question |
| A6 | Guide the first start: language, permissions with a reason, download, voice setup | 4 of 5 new people finish without help |
| A7 | Keep working when something is missing, such as the microphone or the internet | Take each one away. Everything else still works, and Argus says what is missing |
| A8 | After a crash, say what was done and ask how to continue. Never repeat a step by itself | Turn the Mac off during a file move. 0 steps repeated, 0 files lost |
| A9 | Update itself and keep all settings. Go back if the new version doesn't start | Install a broken version. The old one comes back by itself |
| A10 | Show all settings and saved choices in one place | Change each one and restart. All are still there |
| A11 | Delete all data with one button | Search the Mac afterwards. Nothing is left |
| A12 | Answer "What can you do?" with only the things it really can do | 50 help questions. It never offers something it can't do |

### A5: how Argus decides between app and website

| Step | Situation | Argus |
|---|---|---|
| 1 | The person says it: "Netflix on the website" | Does that, and remembers it |
| 2 | There is a saved choice | Uses it, without asking |
| 3 | Only one is possible, for example no app is installed | Uses it, without asking |
| 4 | Both are possible, and there is no saved choice | Asks once: "App or website?" Then remembers |

- The newest choice wins.
- If the saved app was removed, Argus uses the website and says so.
- Choices are saved only on the Mac. People can see, change and delete them in Settings.
- **Argus never remembers a yes for a risky step.** It asks every time.

### What we must remember

- **A1 has a natural limit.** Some tasks always need the internet, such as Netflix. Then Argus says "You're offline".
- **A6 needs a new screen** for the voice setup. We add it in the UI design.
