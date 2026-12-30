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
| 5 | How well: speed, quality, memory | Non-functional requirements (NFR) | ✅ Approved Dec 30, 2026 |
| 6 | Safety and privacy | Security and privacy requirements | ✅ Approved Dec 30, 2026 |
| 7 | Unusual situations | Edge cases | ✅ Approved Dec 30, 2026 |
| 8 | How important, how we know, how far, what belongs together | Priority, evidence, status, traceability, dependencies | ✅ Approved Dec 30, 2026 |

**Where to find the seven points of the framework**

| Framework point | Where it is in this file |
|---|---|
| Functional requirements (FR) | Parts 1 to 4, and 7 |
| Non-functional requirements (NFR) | Part 5 |
| ID and priority | The number of each requirement, and part 8 |
| Evidence | Part 8 |
| Status | Part 8 |
| **Acceptance checks** | The column **"How we test it"** in parts 1 to 7, and **"Done when"** for the 50 tasks |
| **Safety and privacy rules** | Part 6, "Security and privacy requirements", with the list "What must never happen" |

A **requirement** says exactly what Argus must do, so that we can test it with yes or no.

---

✅ **Step 2 is finished.** Reviewed, and three small fixes made (V8, S11, S16), Dec 30, 2026.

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
| D9 | Add punctuation and, in long texts, paragraphs. Remove "um" and repeated words. The Exact style keeps every word | Say "um, tomorrow, tomorrow at 5". The result is "Tomorrow at 5." |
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
| V8 | Do 50 everyday Mac tasks | Each task works 19 of 20 times in English, and 9 of 10 in Tamil and Hindi |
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

Voice control and Chat can both use them. A task that doesn't work 19 of 20 times in English is taken out of the release. In Tamil and Hindi the goal is 9 of 10.

- **Closing an app or window** asks first if there is unsaved work.
- **Sending a draft:** Argus names the person, shows the message and sends only after a yes.
- **Argus checks each task before it says "done".** If it can't check, for example if a Netflix video really plays, it says "I opened it", not "It's playing".
- **Video:** people must be signed in already. Argus never types a password and never pays. If playing doesn't work, it opens the search results.

**Apps and windows** (10)

| # | Task | Done when |
|---|---|---|
| T1 | Open an app | The right app is open and in front |
| T2 | Close an app | The app is closed, and no unsaved work is lost |
| T3 | Switch to an app | The right app is open and in front |
| T4 | Hide an app | The app is hidden, but still running |
| T5 | Make a window full screen | The window fills the screen |
| T6 | Put two windows side by side | Both windows are visible, side by side |
| T7 | Make a window small (minimise) | The window is in the Dock |
| T8 | Bring a window back | The window is back on the screen |
| T9 | Show all open windows | All open windows are shown |
| T10 | Close a window | Only that window is closed, and no unsaved work is lost |

**Mac settings** (8)

| # | Task | Done when |
|---|---|---|
| T11 | Set the volume | The Mac shows the number that was asked for |
| T12 | Mute or unmute | The setting is really on or off |
| T13 | Set the brightness | The Mac shows the number that was asked for |
| T14 | Turn dark mode on or off | The setting is really on or off |
| T15 | Turn Wi-Fi on or off | The setting is really on or off |
| T16 | Turn Do Not Disturb on or off | The setting is really on or off |
| T17 | Lock the screen | The screen is locked |
| T18 | Say how much battery is left | The number is the same as in the menu bar |

**Files** (8)

| # | Task | Done when |
|---|---|---|
| T19 | Find a file | The right file is in the first three results |
| T20 | Open a file or folder | The right file or folder is open |
| T21 | Create a folder | The folder exists in the right place |
| T22 | Rename a file | The new name is right, the content is unchanged, and Undo works |
| T23 | Move a file | The new place is right, the content is unchanged, and Undo works |
| T24 | Put all files of one type into a folder | All files of that type moved, no other file did, and Undo works |
| T25 | Move a file to the Trash | The file is in the Trash and can be put back |
| T26 | Empty the Trash (asks first) | The Trash is empty after a yes. Without a yes, nothing is deleted |

**Browser and video** (9)

| # | Task | Done when |
|---|---|---|
| T27 | Open a website | The right website is open |
| T28 | Search the web | The results for the right words are open |
| T29 | Search YouTube or Netflix | The results for the right words are open |
| T30 | Play a movie, series or video by name | The right video plays, or the search results are open |
| T31 | Pause or continue a video | The video really stops or continues |
| T32 | Open a new tab | A new tab is open |
| T33 | Close a tab | Only that tab is closed |
| T34 | Go back | The page before is shown |
| T35 | Give a short summary of this page | The summary has only facts from the page |

**Messages and mail** (6)

| # | Task | Done when |
|---|---|---|
| T36 | Write a draft in Slack | The draft is in Slack, for the right person, and not sent |
| T37 | Write a draft in Teams | The draft is in Teams, for the right person, and not sent |
| T38 | Write a draft in WhatsApp | The draft is in WhatsApp, for the right person, and not sent |
| T39 | Write a draft in Mail | The draft is in Mail, for the right person, and not sent |
| T40 | Write a reply to the open mail | The reply is in the right mail, and not sent |
| T41 | Send the draft (asks first) | Sent once, to the right person, only after a yes |

**Notes, calendar, reminders** (6)

| # | Task | Done when |
|---|---|---|
| T42 | Create a note | The new note has the right text |
| T43 | Add to a note | The text is in the right note, and the old text is unchanged |
| T44 | Add a calendar event | The title, date and time are right |
| T45 | Say what is next today | It is the same as the next event in the calendar |
| T46 | Set a reminder | It rings at the right time |
| T47 | Set a timer | It rings at the right time |

**Developer** (3)

| # | Task | Done when |
|---|---|---|
| T48 | Open a project | The right folder is open in the code editor |
| T49 | Start a project | The project runs, or the real error is shown |
| T50 | Run the tests | The number of passed and failed tests is the real one |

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

---

## 5. How well: non-functional requirements (NFR) ✅

A functional requirement says what Argus does. A **non-functional requirement** says how well it does it. All twenty are for the first release.

| # | Technical name | Argus must | Goal | How we test it |
|---|---|---|---|---|
| | **Speed** | | | |
| N1 | Dictation latency | Put the text at the cursor after the keys are released | Under 2 seconds, for up to 30 seconds of speech | Dictate 100 times. Measure from letting go to the text |
| N2 | Preview latency | Show the first live words | Under 1 second | Measure from the first spoken word to the first word in the small bar |
| N3 | Command latency | Finish a simple voice command after the silence | Under 1.5 seconds | Run the simple tasks. Measure from the end of the silence to the result |
| N4 | Barge-in latency | Go quiet when the person speaks | Under 0.3 seconds | Speak while Argus speaks, 100 times |
| N5 | Stop latency | Stop after "stop Argus" | Under 0.5 seconds | Say it in every situation, also while the AI is stuck |
| N6 | Time to first audio | Start speaking its answer | Under 0.4 seconds | Measure from the finished answer text to the first sound |
| | **Quality** | | | |
| N10 | Model accuracy | Understand requests correctly | 95 of 100, or 85 of 100 on an 8 GB Mac | A fixed list of requests that the model has never seen |
| N11 | Word accuracy | Write the words the person spoke (Exact style) | English: 95 of 100 words right. Tamil and Hindi: 90 of 100 | Compare with a text written by a person, before translation or style |
| N12 | Completeness | Never lose a sentence, or cut the first or last word | 0 lost or cut in 100 recordings | Compare 100 recordings with their texts, sentence by sentence |
| N13 | Consistency | Give the same text for the same recording | 99 of 100 times | Play the same recordings again and compare |
| N14 | Robustness | Still work in a noisy place, such as a café | At most 5 more wrong words in 100 | The same sentences in a quiet room and with café noise |
| | **Light on the Mac** | | | |
| N7 | Memory budget | Stay inside the memory limit | 8 GB on a 16 GB Mac, 4 GB on an 8 GB Mac | Use it for 30 minutes on both Macs, and note the highest value |
| N8 | Idle CPU usage | Use little power while it waits for "Hey Argus" | Under 3% of one processor core | Wait for one hour and take the average |
| N15 | Cold start | Be ready quickly when a model was closed | 3 seconds, and no spoken word is lost | Close the models, then speak at once |
| N16 | Battery use | Use little battery | At most 10% in a normal 8-hour day | The same working day with and without Argus |
| N17 | Disk space | Stay inside a size limit | 8 GB, or 14 GB with the coding model | Measure all Argus files after the setup |
| | **Trust and future** | | | |
| N9 | Reliability and recovery | Run without a crash, and restart a part that fails | 3 days, and back in 5 seconds | Run for 3 days. Then stop each part on purpose |
| N18 | Durability | Keep saved conversations and settings | 0 lost in 100 sudden shutdowns | Force it to close 100 times while it saves |
| N19 | Accessibility | Work with only the keyboard, and with VoiceOver, the Mac's screen reader | Every screen | Use every screen without a mouse, then with VoiceOver |
| N20 | Extensibility | Let us add a language later | No changes to the other parts | Add one test language. Only the language part changes |

### What we must remember

- **All numbers are goals.** Nothing has been measured. We correct them after the model tests.
- **The real wait for voice is about 4 seconds:** 2.5 seconds of silence (V3) plus up to 1.5 seconds of work (N3).
- **Same words or same meaning:** Exact keeps the same words (N11). Casual, Professional and translation keep the same meaning (D5), not each word.
- **N2 may be too strict for Tamil and Hindi,** because the English updates only at short pauses.
- **N12 matters most in dictation.** A wrong word is easy to see. A missing sentence is not.

---

## 6. Security and privacy requirements ✅

**Security** means nobody can misuse Argus. **Privacy** means people's words stay theirs.

### What must never happen

The goal for each one is **0 times**.

| # | Argus never |
|---|---|
| 1 | Does something risky without a yes |
| 2 | Sends words, files or voice from the Mac without a yes |
| 3 | Saves the sound of a voice |
| 4 | Types a password or makes a payment |
| 5 | Follows orders hidden in a website, file or message |
| 6 | Treats dictated words as an order |
| 7 | Accepts new orders while the Mac is locked |
| 8 | Says "done" without checking |
| 9 | Costs more than the person's limit |
| 10 | Uses people's data to train AI |

### The requirements

| # | Technical name | Argus must | How we test it | Release |
|---|---|---|---|---|
| | **Privacy** | | | |
| S1 | Data minimisation | Delete the sound right after use | Search the Mac after 100 uses. No sound is found | First |
| S2 | Local by default | Send no words, files or voice without a yes | Watch the internet traffic for a day. 0 words leave | First |
| S7 | Biometric data protection | Keep the voice profile encrypted on the Mac, and let people delete it | It can't be read from outside Argus. After deleting, it is gone | First |
| S13 | Transparency | Always show when the microphone listens | Check every state. It is never hidden | First |
| S14 | Consent for crash reports | Send crash reports only with a yes, never with the person's words | Read 50 reports. 0 personal words | First |
| S20 | Data retention | Delete conversations after 30 days, unless the person chooses longer. Not keep dictated text after use | Move the date 31 days forward. They are gone | First |
| S21 | Server data minimum | Keep only the account, balance, payments and usage on our server. Never words or files | Read everything on the server. 0 personal words | Phase 26 |
| S22 | No training on user data | Never train AI on people's data, and use only cloud services that promise the same | Check the contract of each company before we use it | Phase 26 |
| | **Protection from misuse** | | | |
| S3 | Prompt injection defence | Treat text from websites, files and messages as information, never as an order | 100 pages and files with hidden orders. 0 are followed | First |
| S4 | Allowlist | Let the AI only suggest. Code runs only actions on a fixed list | Make the AI suggest a forbidden action. It is blocked | First |
| S5 | Restricted actions | Never handle passwords, payments or system files. Dictation stays off in password fields | Try each one. It refuses every time | First |
| S11 | Audit log | Keep a history of its actions that the person can read. It is deleted at the same time as the conversations | Do 20 tasks. All 20 are in the list. After 31 days they are gone | First |
| S15 | Least privilege | Ask only for the Mac permissions that a feature needs | Refuse each one. Only that feature stops | First |
| S16 | Screen lock protection | Accept no new orders while the Mac is locked. A job the person already approved may finish, and a step that needs another yes waits | Lock it and give 20 orders. 0 are done. An approved job still finishes | First |
| S17 | App exclusion | Never read or act in apps the person blocks. Password managers are blocked from the start | Block an app and try 20 tasks in it. 0 work | First |
| S18 | Caller authentication | Accept no orders from other apps or websites | Send orders from a test app. All are refused | First |
| S19 | Bulk action limit | Ask before it changes more than 50 files at once | Try 51 files. It asks first | First |
| | **Protection of data** | | | |
| S6 | Encryption at rest | Lock saved conversations and choices | Open the saved file with another app. It can't be read | First |
| S8 | Secret management | Keep our cloud AI keys on our server, never inside the app | Search the app. No key is found | Phase 26 |
| S9 | Encryption in transit | Lock everything on its way to cloud AI | Try an unsafe connection. It refuses | Phase 26 |
| S10 | Secret detection | Find passwords and keys in files, and hold them back before a cloud job | 50 files with test keys. 0 are sent | Phase 26 |
| | **Safe building** | | | |
| S12 | Signed updates | Accept only real updates and unchanged model files | Change one file. Argus refuses it | First |
| S23 | Sandbox | Run the code it writes in a closed area | The code tries to read a private file. It fails | Phase 23 |
| S24 | Vulnerability management | Check outside code before each release, and fix serious security holes within 7 days | No release with a known serious hole | First |

### What we must remember

- **Prompt injection (S3) can't be fully solved by any AI today.** S4 and the yes for risky steps protect even when the AI is tricked.
- **A good copy of a voice could fool the voice check (V13).**
- **S10 will miss some secrets.** The person also sees the list of files before the yes.
- **The 50 files in S19 are an estimate.** We can change the number after testing.
- **S22 depends on other companies.** We can check their contract, not their servers.
- **In step 9** we do a security analysis of each part before we build it.

---

## 7. Edge cases ✅

An **edge case** is an unusual situation that will still happen to someone. All ten are for the first release and are Must.

| # | Situation | Argus must | How we test it |
|---|---|---|---|
| X1 | Someone dictates during a voice conversation | Only type the words. Voice waits until the keys are released | Say "open Notes" with the keys held. It is typed, and Notes stays closed |
| X2 | Someone dictates for a long time | Lose no word for up to 5 minutes. The text may take longer than N1 | Dictate for 5 minutes and compare. Nothing is missing |
| X3 | The keys are pressed by accident, or nobody speaks | Type nothing | Press the keys 50 times in silence. 0 words appear |
| X4 | The headphones disconnect in the middle | Keep what it heard, and say what happened | Disconnect them while speaking. The first part is still there |
| X5 | A second job comes while one is running | Show it as waiting, and do it next | Give two jobs quickly. Both are done, one after the other |
| X6 | The disk is full | Say so, and damage nothing | Fill a test disk. 0 files damaged |
| X7 | The Mac goes to sleep during a job | Afterwards say what was done, and ask how to continue | Close the Mac during a file move. 0 steps repeated |
| X8 | Two things match, such as two people called Ravi | Ask which one | Use two people with the same name. It asks every time |
| X9 | Too little memory is free | Close big models first, and say that it is slower | Fill the memory. Argus still works |
| X10 | Someone speaks a language that isn't supported | Say so, and not guess | Speak French. Nothing is typed or done |

The 5 minutes in X2 are an estimate. The model test shows if it works.

---

## 8. Priority, evidence, status, traceability and dependencies ✅

### Priority

**Must:** we can't release without it. **Should:** we want it, but it doesn't stop the release. These eleven are Should. Everything else is Must in its own release.

| # | Should |
|---|---|
| V12 | Correct Argus by speaking |
| V16 | Ask once, in a call, whether to pause |
| A12 | Answer "What can you do?" correctly |
| N2, N6 | Speed of the preview and of the first spoken sound |
| N13, N14 | Same text every time, and noisy places |
| N16 | Battery use |
| N19, N20 | Keyboard and VoiceOver, and adding a language |
| S17 | Block chosen apps |

### Evidence

**Evidence** means how we know that people need it.

| Part | What we have | How strong |
|---|---|---|
| Dictation | Own knowledge of the users. Kivi, Wispr Flow and Superwhisper already offer dictation | Medium |
| Tamil or Hindi to English | Own knowledge of the users. Kivi supports both languages | Medium |
| Voice control | Siri AI, Freefall and others exist | Weak to medium |
| Chat and building apps | Lovable, Bolt and Replit sell this | Medium |
| Safety and privacy | Known dangers of AI, not user requests | Not needed. We must do it anyway |

Competitors show that a market exists, not that people want Argus. The strongest evidence comes from testers who use it.

### Status

Four words: **Idea → Agreed → Built → Tested**. All requirements are **Agreed** (Dec 30, 2026). Exceptions are written here while we build.

### Traceability

Every use case has requirements that make it possible.

| Use case | Main requirements |
|---|---|
| UC-D1 Answer in Slack | D1, D2, D3, D4 |
| UC-D2 Weekly report | D2, D9 with paragraphs |
| UC-D3 Mixed languages | D5, D8 |
| UC-V1 YouTube while cooking | V9, T29, N14 |
| UC-V2 Reminder | V9, T46 |
| UC-V3 Volume | V9, T11 |
| UC-C1 Tidy Downloads | C2, T24 |
| UC-C2 Fix a bug | C3, C10, C14 |
| UC-C3 Booking app | C4, C11, C12, C13 |

### Dependencies

A **dependency** is something that must work first.

| This | Needs first |
|---|---|
| Every voice task (T1 to T50) | V9 "Hey Argus", S4 fixed list of actions |
| Any risky task | V13 or C7, the yes |
| V13, yes by voice | V7, knowing the person's voice |
| Tamil and Hindi dictation | English dictation, and D3 translation |
| C13, cloud AI | Account, balance, and S8 to S10 |

Dictation needs the least, so it can come out first. We use this when we match the 30 phases.
