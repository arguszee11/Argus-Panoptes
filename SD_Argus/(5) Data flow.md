# (5) Data flow

**Argus by Panoptes Inc** · System design, step 5 of 10 · Started Dec 31, 2026

✅ **Step 5 is finished.** Approved Dec 31, 2026.

**What is it?** Data flow means following one request from the first word to the result, and seeing where the information goes.

**What does it do?** It shows in which order things happen, what travels between the parts, and what Argus does if one part fails.

**Example:** You send a parcel. You can follow it: shop → truck → city → your door. At each place you can ask, "What if it gets lost here?"

**The question of this step:** what happens from the first word to the result?

| # | Topic | Status |
|---|---|---|
| 1 | Critical journeys | ✅ Approved Dec 31, 2026 |
| 2 | Sequence diagrams | ✅ Approved Dec 31, 2026 |
| 3 | Failure paths | ✅ Approved Dec 31, 2026 |
| Extra | How Argus reaches people (CDN), where the data goes, and rules F1 to F10 | ✅ Approved Dec 31, 2026 |

**The parts in this file have simple names.** They are jobs, not yet the real parts of our software. We draw those in step 6 (HLD).

| Name | Its job | Where |
|---|---|---|
| Ears | Turns speech into text | Mac |
| Translator | Turns Tamil or Hindi into English | Mac |
| Brain | The AI model that understands and suggests a plan | Mac |
| Safety check | Code that decides if a step is allowed, and if it needs a yes | Mac |
| Hands | Code that types, clicks, opens and moves | Mac |
| Check | Code that looks if it really worked | Mac |
| Database | Keeps conversations, plans and choices | Mac |
| Our server | Account, balance, and passing cloud jobs on | Internet |
| Cloud AI | The AI of another company, for big jobs | Internet |
| CDN | Many computers that hold copies of our app and models, and give them to people | Internet |
| Payment company | Takes the card payment | Internet |

---

## 1. Critical journeys

**What is it?** The few paths that must always work.

**What does it do?** It tells us what to design and test first.

**Example:** In a hospital, the way from the door to the emergency room must always be free. The way to the café is less important.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| J1 Dictate | Priya speaks Tamil in Slack and gets English at the cursor. | Used most often. It must be quick and never change the meaning |
| J2 Do a task by voice | Arun says, "Hey Argus, set the volume to 20". | Shows every part of voice control |
| J3 Say yes to a risky step | Meena types, "Delete the old invoices". | The most dangerous moment in Argus |
| J4 Undo | Arun moved 23 PDFs and wants them back. | Gives people the courage to let Argus work |
| J5 Ask in Chat | Karthik asks a question in Chat, in Hindi. | The simplest way to use the brain |
| J6 A big job with cloud AI | Meena wants a booking app. This one uses our server. | The only journey where words and files leave the Mac |
| J7 Add money | Meena adds $5. | Money must never be lost or counted twice |
| J8 First start | Priya installs Argus. | The first impression. If it fails, people never come back |
| J9 Update | A new version of Argus comes out. | Reaches every person, so a mistake here is very big |
| J10 Delete everything | Someone sells their Mac. | Keeps our privacy promise |
| J11 Publish a new version | We added a new feature and want everybody to have it. | The way from our computer to people. It must be safe, because one mistake reaches everybody |
| J12 Create an account and sign in | Meena wants cloud AI for the first time. | Needed only before the first cloud job. It must be safe, because money belongs to it |
| J13 Continue after a crash | The Mac turns off while Argus moves 23 files. | Proves that a crash never loses or repeats work |
| J14 Fix a bug in a project | Karthik says that his login page shows an error. | Shows how the bigger local model works without leaving the Mac |

### The design

| # | Journey | Release | Uses our server? |
|---|---|---|---|
| J1 | Dictate | First release | No |
| J2 | Do a task by voice | First release | No |
| J3 | Say yes to a risky step | First release | No |
| J4 | Undo | First release | No |
| J5 | Ask in Chat | First release | No |
| J6 | A big job with cloud AI | Phases 24 to 27 | **Yes** |
| J7 | Add money | Phase 26 to 28 | **Yes** |
| J8 | First start | First release | Only the CDN |
| J9 | Update | First release | Only the update check and the CDN |
| J10 | Delete everything | First release | Only if there is an account |
| J11 | Publish a new version | First release | Only the version list |
| J12 | Create an account and sign in | Phase 26 | **Yes** |
| J13 | Continue after a crash | First release | No |
| J14 | Fix a bug in a project | Phases 22 and 23 | No |

---

## 2. Sequence diagrams, and 3. Failure paths

**What is it?** A **sequence diagram** shows who does what, in which order. A **failure path** says what happens when one step goes wrong.

**What does it do?** Together they answer two questions for every arrow: "What travels here?" and "What if this fails?"

**Example:** A recipe says "put the cake in the oven". The failure path says what to do if the oven doesn't work.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| The line with arrows | The whole journey in one look | Shows the order of the parts |
| "What travels" | The information that goes from one part to the next | Shows if private data goes somewhere it shouldn't |
| "If it fails" | The answer to one problem | Makes sure that Argus never just stops without a word |

### The design

### J1: Dictate

**The story:** Priya speaks Tamil in Slack and gets English at the cursor.

```
Priya → Ears → Translator → Brain → Name check → Hands → Slack
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Priya → Ears | She holds fn + Control and speaks. The sound goes to the ears | No microphone: say so at once. No speech: type nothing (X3) |
| 2 | Ears → Translator | Tamil words, sentence by sentence | The words are unclear: keep the best guess and show it in the preview |
| 3 | Translator → Preview | English words in the small bar | Too slow: show the Tamil words live, and the English at the end |
| 4 | Translator → Brain | English text, and the chosen style | The translation fails: type nothing, show the spoken words with Copy and Try again (D12) |
| 5 | Brain → Name check | Better wording | The brain is stuck: use the plain translation |
| 6 | Name check → Hands | Text with the same names, numbers and dates | Something changed: use the plain translation, not the better wording (D5) |
| 7 | Hands → Slack | The final text at the cursor | Another window or a password box: keep the text ready to copy (D10, D11) |
| 8 | End | The sound and the text are deleted | Argus crashes: they were only in memory, so they are gone too |

### J2: Do a task by voice

**The story:** Arun says, "Hey Argus, set the volume to 20".

```
Arun → Wake word → Voice check → Ears → Brain → Safety check → Hands → Check → Arun
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Arun → Wake word | The sound, checked on the Mac | Not heard: nothing happens, and he says it again. There is no key (V9) |
| 2 | Wake word → Voice check | A short piece of sound | Not his voice: ignore it (V7) |
| 3 | Voice check → Ears | His words, until 2.5 seconds of silence | He speaks again: add it to the same job (V4) |
| 4 | Ears → Brain | The text | Unclear: ask "15 or 50?" (V14) |
| 5 | Brain → Safety check | A plan: "set volume, 20" | The action isn't on the list: refuse, and offer something close (S4, V15) |
| 6 | Safety check → Database | The plan and its step are saved before the work starts | Can't save: don't start, and say so |
| 7 | Safety check → Hands | One allowed step | The Mac refuses: say which permission is missing (A7) |
| 8 | Hands → Check | The Mac is asked: what is the volume now? | It isn't 20: say "It didn't work", never "done" (A3) |
| 9 | Check → Arun | "Done" in English, and text on the screen | No sound: the text is still there |

### J3: Say yes to a risky step

**The story:** Meena types, "Delete the old invoices".

```
Brain → Safety check → Meena → Approval → Safety check again → Hands → Check
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Brain → Safety check | The step "delete 5 files", with their names | The risk is unknown: treat it as risky and ask |
| 2 | Safety check → Meena | The exact question: "Delete these 5 files forever?" | She doesn't answer in 60 seconds by voice: no means no. In Chat it keeps waiting |
| 3 | Meena → Approval | A click in Chat, or a spoken yes in her own voice | Another voice: not accepted (V13) |
| 4 | Approval → Safety check | The yes, tied to exactly these 5 files | The list has changed: the yes is no longer valid, and Argus asks again |
| 5 | Safety check → Hands | The step, only once | A crash happens now: after the restart, say what was done and ask (A8) |
| 6 | Hands → Check | Are the 5 files gone, and only those? | Some are still there: say exactly which ones |

### J4: Undo

**The story:** Arun moved 23 PDFs and wants them back.

```
Arun → Undo copy → Safety check → Hands → Check
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Arun → Undo copy | He clicks Undo. Argus finds the saved old places | It is older than 30 days, or was removed: say that it can't be undone |
| 2 | Undo copy → Safety check | 23 files and their old places | A file was changed or deleted since: show it, and ask |
| 3 | Safety check → Hands | Move them back | A new file has the same name: keep both, overwrite nothing |
| 4 | Hands → Check | Are all 23 back? | Only 20: say which 3 are missing, and why |

### J5: Ask in Chat

**The story:** Karthik asks a question in Chat, in Hindi.

```
Karthik → Database → Brain → Screen → Database
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Karthik → Database | His words are saved first | The disk is full: say so. The answer still works, but isn't saved (X6) |
| 2 | Database → Brain | The question, and what was said before | The talk is too long: shorten the oldest part, but keep names and decisions |
| 3 | Web page or file → Brain | Only if he asked about it. Marked as information, not as an order | It contains a hidden order: ignore it (S3) |
| 4 | Brain → Screen | The answer in Hindi, word by word | The brain stops: keep the part that is there, and offer Try again |
| 5 | Screen → Database | The answer is saved in its conversation | Argus crashes: the question is still there |

### J6: A big job with cloud AI

**The story:** Meena wants a booking app. This one uses our server.

```
Meena → Brain → Price → Meena's yes → Secret check → Our server → Cloud AI → Our server → Mac → Check
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Meena → Brain | "A booking app for my salon". One sentence is enough | Too little is known: at most six easy questions (C11) |
| 2 | Expert guide → Brain | What such an app needs. Extras are already selected (BR16) | No guide fits: make a normal plan, and say so |
| 3 | Brain → Our server → Mac | The size of the job, no words or files. The price comes back | The server is down: say so. Local work continues (K18) |
| 4 | Mac → Meena | The company, the files, the price and the limit | She says no or nothing: nothing leaves the Mac |
| 5 | Mac → Secret check | The approved files are searched for passwords and keys | One is found: hold that file back, and tell her (S10) |
| 6 | Mac → Our server | The request and the files, encrypted, in small pieces | The connection breaks: continue from the last piece |
| 7 | Our server → Balance | Is there enough money? The limit is set aside | Not enough: stop before the start, and show the balance |
| 8 | Our server → Cloud AI | The same pieces. Nothing is saved on the server (S21) | The company is at its limit: wait in the queue and show the place (K12). It is down: ask her if Argus should wait or stop |
| 9 | Cloud AI → Our server → Mac | Results, piece by piece. Each use is counted once (K15) | The limit is reached: stop, keep the finished part, and ask |
| 10 | Mac → Check | The app is tested on the Mac, in a closed area (S23) | A test fails: try to fix it inside the limit, then say honestly what doesn't work |
| 11 | Our server → Balance | The real price is taken. The rest is free again | Our fault: she pays nothing (BR7) |

### J7: Add money

**The story:** Meena adds $5.

```
Meena → Payment company → Our server → Database → Mac
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Meena → Payment company | She pays on the payment company's own page. Argus never sees her card | The card is refused: nothing is added, and she sees why |
| 2 | Payment company → Our server | A signed message: "$5 paid" | The message is late: show "waiting". It is fake: refuse it |
| 3 | Our server → Database | One balance entry with its own number | The same message comes twice: count it once (K15) |
| 4 | Database → Mac | The new balance | The Mac is offline: it is shown next time. The money is safe |

### J8: First start

**The story:** Priya installs Argus.

```
Priya → App → Mac check → CDN → File check → Models → First test
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | App → Mac check | Apple chip, memory and free space | It doesn't fit: say so before the download (CO3, K5) |
| 2 | CDN → Mac | About 6 GB of models | The internet breaks: continue later from the same place (CO5) |
| 3 | Mac → File check | Is every file complete and unchanged? | It is changed: delete it and download it again. Never open it (S12) |
| 4 | Mac → Priya | One permission at a time, with a reason | She says no: only that feature is off (S15) |
| 5 | Priya → Voice profile | A few sentences. Only the pattern is kept | Too much noise: try again, or do it later. Dictation works without it |

### J9: Update

**The story:** A new version of Argus comes out.

```
Argus → Our server → CDN → File check → New version → Start test
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Argus → Our server | "Is there a new version?" Once a day, without personal words | The server is down: ask again tomorrow. Nothing changes |
| 2 | CDN → Mac | Only the changed parts, if possible | The download breaks: continue later |
| 3 | Mac → File check | Is it really from us? | The signature is wrong: refuse it (S12) |
| 4 | New version → Start test | It opens and reads the settings | It doesn't start: the old version comes back by itself (A9) |

### J10: Delete everything

**The story:** Someone sells their Mac.

```
Person → Yes → Mac database, Voice profile, Undo copies, Models → Our server → Check
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Person → Yes | One exact question, because it can't be undone | No answer: nothing is deleted |
| 2 | Argus → Mac | Conversations, choices, voice profile, Undo copies and models are deleted | A file is in use: close it and try again |
| 3 | Argus → Our server | If there is an account: delete it too. Warn first if money is left | No internet: say that the account still exists, and how to finish |
| 4 | Argus → Check | Is anything left on the Mac? | Something is left: say what and where |

### J11: Publish a new version

**The story:** We added a new feature and want everybody to have it.

```
Our code → Build → Tests → Our signature → Apple's check → File store → CDN → Version list → People's Macs
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Our code → Build | The code becomes one app file that a Mac can open | It can't be built: nothing is published |
| 2 | Build → Tests | All tests run on the new file | One fails: stop here |
| 3 | Tests → Our signature | We sign the file. The technical name is **code signing** | No signature: people's Macs refuse the file |
| 4 | Our signature → Apple's check | Apple looks for harmful code. The technical name is **notarization** | Apple refuses: repair it and send it again |
| 5 | Apple's check → File store | We upload the finished file once | The upload breaks: upload again. People still get the old version |
| 6 | File store → CDN | Copies go to many computers around the world | One of them fails: the next one answers |
| 7 | CDN → Version list | Only now our server says "version 1.2 is ready" | Said too early: people would find no file. So this step is always the last one before people |
| 8 | Version list → 5 of 100 people | A small group gets it first | Many failed starts: we stop, and the others never get it |
| 9 | Version list → Everybody | The rest, spread over 24 hours (K14) | A bad version: the old one comes back on each Mac (A9) |

### J12: Create an account and sign in

**The story:** Meena wants cloud AI for the first time.

```
Meena → Our server → Email or sign-in company → Our server → Mac
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Meena → Our server | Her email address | No internet: say so. Local work continues |
| 2 | Our server → Meena | A way to prove that it is her, for example a code by email | It doesn't arrive: send a new one. The old one is no longer valid |
| 3 | Meena → Our server | The code | Wrong many times: wait before the next try |
| 4 | Our server → Mac | A digital key that shows she is signed in | The key gets lost or stolen: she can sign out all Macs |
| 5 | Mac → Safe place | The key is kept in the Mac's own safe, called **Keychain** | It can't be saved: ask her to sign in again next time |

### J13: Continue after a crash

**The story:** The Mac turns off while Argus moves 23 files.

```
Start → Database → Check → Arun → Hands
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Start → Database | Is there a step that started, but didn't end? (F1) | The database is damaged: use the last good copy, and say so |
| 2 | Database → Check | Which files were already moved? | It isn't clear: treat the step as not finished, and show the files |
| 3 | Check → Arun | "15 of 23 files are moved. Continue, undo or leave it?" | No answer: do nothing |
| 4 | Arun → Hands | Only the 8 files that are left | The step was risky: the old yes is used up, so ask again |

### J14: Fix a bug in a project

**The story:** Karthik says that his login page shows an error.

```
Karthik → Project folder → Coding model → Safety check → Closed area → Tests → Karthik
```

| # | Arrow | What travels, or happens | If it fails |
|---|---|---|---|
| 1 | Karthik → Project folder | The error, and the folder he chose | A file outside the folder: refuse (C9) |
| 2 | Brain → Coding model | The brain closes, and the coding model opens (K1) | Too little memory: say so, and offer cloud AI with a price |
| 3 | Coding model → Safety check | The suggested changes to the files | A change outside the project: refuse |
| 4 | Safety check → Undo copy | The old files are saved before the change | No space for the copy: ask before going on (K4) |
| 5 | Changed files → Closed area | The tests run there (S23) | They never end: stop them after a time limit (F3) |
| 6 | Tests → Coding model | What failed | It fails three times: stop, and say honestly what was tried |
| 7 | Tests → Karthik | Every changed file, with Keep or Undo, and what was not checked (C14) | He chooses nothing: the changes stay marked as open |

---

## Extra: How Argus reaches people (CDN)

**What is it?** A **CDN** (content delivery network) is many computers around the world that hold copies of our files.

**What does it do?** It gives the files to people quickly, so our own server doesn't have to. People never see it. They only press Download, or get an update.

**Example:** A book is printed once in Chennai. Copies go to shops in every city. Someone in Delhi buys it in Delhi, not in Chennai. The CDN is all the shops together.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| File store | One place on the internet where we upload each finished file once | It is the printing house: the original is here |
| CDN | Copies of these files, close to the people | It is the shops: fast, and enough for many people at once |
| Version list | A very small list on our server: "The newest version is 1.2" | Tells each Argus if there is something new |
| Our website | The page with the Download button | The button takes the file from the CDN |
| Mac App Store | Apple's shop for apps | Another way to give out apps. We don't plan to use it, see below |

### The design

| | First install | Update |
|---|---|---|
| Who starts it | The person presses Download on our website | Argus itself asks the version list once a day |
| What comes from the CDN | The app, then the AI models | Only the app, or only what changed. The models stay |
| Size | about 0.5 GB, then about 5.5 GB | about 0.05 to 0.5 GB |
| What the person sees | A normal Mac install, then a progress bar | "A new version is ready", after a restart of Argus |

**What goes through the CDN, and what never does**

| Through the CDN | Never through the CDN |
|---|---|
| The app, the AI models, updates | Words, files, voice, accounts, payments |

The files on the CDN are the same for everybody and not secret. Private data is never the same for two people, so it never belongs there.

**Why not the Mac App Store?**

| | Our website and a CDN | Mac App Store |
|---|---|---|
| Control of other apps, such as typing into Slack | Possible, after the person allows it | Apps there must stay in a closed area, so most of Argus would probably not be allowed |
| Updates | We decide when | Apple checks each version first |
| Does Apple check for harmful code? | Yes, automatically (notarization) | Yes, and Apple also reviews the app |
| Trust and being found | People must find our website | Easier. People know the shop |

Phase 8 already plans the way through our website. Before we build it, we check Apple's newest rules again.

---

## Extra: Where the data goes

**What is it?** A list of all private data, with every place it reaches.

**What does it do?** It proves our privacy promise. If something private reaches our server's disk, the design is wrong.

**Example:** Priya's voice goes to the ears and no further.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Kept on the Mac | Data in the Mac's database or memory | Shows what the delete button must remove |
| Passes our server | Data that goes through, but isn't saved | Shows where encryption is needed |
| Saved on our server | Data that stays there | Must be as little as possible |
| Trust border | The line between the Mac and the internet | Everything that crosses it needs a yes |

### The design

| Data | On the Mac | Passes our server | Saved on our server | Reaches another company |
|---|---|---|---|---|
| Sound of the voice | Only in memory, then deleted | Never | Never | Never |
| Dictated text | Only until it is used | Never | Never | Only the app where it is typed |
| Conversations and plans | 30 days | Only the part in an approved cloud job | Never | Cloud AI, only after a yes |
| Files | Stay where they are | Only approved files | Never | Cloud AI, only after a yes |
| Voice profile | Encrypted | Never | Never | Never |
| Account and balance | A copy to show it | Yes | **Yes** | The payment company knows the payment |
| Card number | Never | Never | Never | Only the payment company |
| Update check | The version number | Yes | Only counts, no names | Never |

---

## Extra: Flow rules

**What is it?** Rules that are true for every arrow in every journey.

**What does it do?** They save us from deciding the same thing again in each journey.

**Example:** "Save first, then do" is true for a volume change and for a cloud job.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| F1 | The order: save, then work | After a crash, Argus knows where it was |
| F2 | The AI never touches the Mac directly | A wrong idea of the AI can't do harm |
| F3 | A time limit for every part. The technical name is **timeout** | Nobody waits forever |
| F4 | Trying again only when it is safe | A message isn't sent twice |
| F5 | An honest message for every failure | People know what happened and what to do |
| F6 | A simpler way when the best one fails. The technical name is **fallback** | People still get something useful |
| F7 | A Stop that reaches every part | One word stops everything |
| F8 | Outside text is marked | A web page can't give orders |
| F9 | Only one gate to the internet for private data | Easy to protect and to test |
| F10 | A number for every job, without private words | We can find an error without reading anyone's text |

### The design

| # | Rule | How we test it |
|---|---|---|
| F1 | A step is saved before it starts, and again when it ends | Stop Argus between the two. It knows which step was open |
| F2 | Every action goes brain → safety check → hands. There is no other way | Look for another way in the code. There is none |
| F3 | Each part has a time limit. After it, the failure path starts | Freeze each part. Argus answers within its limit |
| F4 | Argus repeats by itself only reading and asking. Never sending, deleting or paying | Break the connection while sending. 0 messages are sent twice |
| F5 | Each failure message says what happened, what was done, and what to do next | Cause every failure in this file. Each one has a message |
| F6 | If an AI part fails, Argus uses the simpler result and says so | Stop the brain during dictation. The plain text still appears |
| F7 | "Stop" reaches every part, also a cloud job on the server | Press Stop in each step of J6. No more money is used after it |
| F8 | Text from websites, files and messages is always marked as information | 100 hidden orders. 0 are followed |
| F9 | Private data leaves the Mac only through the cloud job path in J6 | Watch the traffic in all other journeys. 0 private words |
| F10 | Each job has a number that is the same on the Mac and the server | Follow one test job from start to end with its number |

### What we must remember

- **J3 and J6 are the most dangerous journeys.** J3 can destroy something, and J6 sends private data out and costs money. We test them the most.
- **J1 is the hardest for speed.** Six parts must finish in 2 seconds.
- **"Nothing is saved on the server" must be proved.** Programs like to write logs by themselves, so we test that no private words are in them.
- **The cloud AI company may keep data for some time.** Argus must show this before the yes.
- **Still open for later:** which screen shows each failure message (UI/UX design), and the exact time limits (after the model test).
