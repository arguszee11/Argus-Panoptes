# (3) Core entities

**Argus by Panoptes Inc** · System design, step 3 of 10 · Started Dec 30, 2026

✅ **Step 3 is finished.** Approved Dec 30, 2026.

**What is it?** An **entity** is a thing that Argus must know about. The core entities are the most important ones.

**What does it do?** It gives us one clear word for each thing, and shows how the things belong together. Later they become the tables in our database. If one is missing now, we must rebuild parts later.

**Example:** Meena's salon notebook has customers, bookings and payments. Those are its entities. "Cutting hair" is not one, because she does it and doesn't keep a note about it.

**The question of this step:** which things does Argus need to know about?

| # | Topic | Status |
|---|---|---|
| 1 | Core entities | ✅ Approved Dec 30, 2026 |
| 2 | Supporting entities | ✅ Approved Dec 30, 2026 |
| 3 | Relationships | ✅ Approved Dec 30, 2026 |
| 4 | Ownership | ✅ Approved Dec 30, 2026 |
| Extra | States of a step, and rules that are always true | ✅ Approved Dec 30, 2026 |

**The story for the whole step:** Meena says, "Put my invoices in one folder and delete the old ones."

---

## 1. Core entities ✅

**What is it?** The six things that Argus can't work without.

**What does it do?** They describe every job from the first word to the result.

**Example:** Her talk is a Conversation, her sentence is a Request, and her yes to deleting is an Approval.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| E1 Conversation | One talk with Argus | Keeps everything that belongs together in one place, so it can be opened again or deleted |
| E2 Request | One thing the person asks for | Holds the exact words, so Argus and the person can look back at what was asked |
| E3 Plan | What Argus will do | Lets the person see the work before it starts |
| E4 Step | One action in the plan | Can be checked, stopped or undone alone |
| E5 Approval | A yes or no for one exact step | Proves that the person agreed to exactly this |
| E6 Dictation | Spoken words that become text | Carries the words to the cursor, and then disappears |

### The design

**Attributes** are the details we save about each one.

| # | Entity | What it is | Attributes | Kept |
|---|---|---|---|---|
| E1 | Conversation | One talk with Argus | Title, voice or Chat, start, last use, delete date | 30 days, or longer if chosen |
| E2 | Request | One thing the person asks for | The words, language, time, Argus's answer | With its conversation |
| E3 | Plan | What Argus will do for the request | List of steps, extras, state | With its conversation |
| E4 | Step | One action in the plan | Action, exact target, risk, state, result of the check | With its conversation |
| E5 | Approval | A yes or no for one exact step | Which step, yes or no, voice or click, time | With its conversation |
| E6 | Dictation | Spoken words that become text | Spoken words, final text, style, target window | Only until the text is used |

---

## 2. Supporting entities ✅

**What is it?** Things that help the core entities.

**What does it do?** They remember choices, make Undo possible and keep Argus safe.

**Example:** An Undo copy remembers where Meena's 23 invoices were before.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| E7 Setting | A choice in Settings | Priya chooses "Professional" once, and it stays |
| E8 Saved choice | An answer that Argus remembers | Argus doesn't ask "app or website?" again |
| E9 Voice profile | The pattern of the person's voice | Lets Argus ignore the TV and other people |
| E10 Undo copy | How it was before | Puts Meena's 23 invoices back |
| E11 Allowed action | One action on the fixed list | Tells Argus what it may do, and how risky it is |
| E12 Model | One AI model on the Mac | Shows which model does which job, and if its file is unchanged |
| E13 Project | A folder chosen for coding | Marks the fence that Argus must stay inside |
| E14 Expert guide | Instructions for one kind of work | Reminds the AI of things people forget, such as "forgot my password" |
| E15 Account | Sign-in for cloud AI | Connects a person with their balance |
| E16 Cloud job | One job for cloud AI | Shows what was sent, to whom and for how much |
| E17 Balance entry | One line of money added or used | Lets people see where their $5 went |

### The design

| # | Entity | What it is | Attributes | Kept | Release |
|---|---|---|---|---|---|
| E7 | Setting | A choice in Settings | Name and value, such as "style: Professional" | Until changed | First |
| E8 | Saved choice | An answer that Argus remembers | Thing and choice, such as "Netflix: website" | Until changed or deleted | First |
| E9 | Voice profile | The pattern of the person's voice | Encrypted pattern, date | Until deleted | First |
| E10 | Undo copy | What is needed to put something back | Which step, how it was before, delete date | 30 days, or until 1 GB is full. Then the oldest go first (K4) | First |
| E11 | Allowed action | One action on the fixed list (S4) | Name, risk level, can it be undone | With the app version | First |
| E12 | Model | One AI model on the Mac | Name, job, version, size, is it unchanged | Until replaced | First |
| E13 | Project | A folder the person chose for coding | Folder, name, last use | Until removed | Phase 22 |
| E14 | Expert guide | Instructions that help the AI with one kind of work | Topic, version, instructions | With the app version | Phase 24 |
| E15 | Account | Sign-in for cloud AI | Email, balance, limit | Until deleted | Phase 26 |
| E16 | Cloud job | One job for cloud AI | Company, files sent, estimate, final price, state | Open: decide in phase 26 | Phase 26 |
| E17 | Balance entry | Money added or used | Amount, date, which job | Open: the law may set a time | Phase 26 |

**Never saved:** the sound of a voice, and passwords.

---

## 3. Relationships ✅

**What is it?** How the entities belong together.

**What does it do?** They tell us what we find through what, and what must be deleted together.

**Example:** When Meena deletes a Conversation, its Requests, Plans, Steps and Approvals go too.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Conversation and Requests | One talk can have many requests | Arun asks for the volume, then for a timer, in the same talk |
| Request and Plan | A request can have one plan | "What time is it?" needs no plan. "Tidy my files" does |
| Plan and Steps | A plan has many steps | First move the files, then delete the old ones |
| Step and Allowed action | Each step uses one action from the list | A step that isn't on the list can't exist |
| Step and Approval | A risky step needs its own yes | A yes for deleting 5 files can't be used for 500 |
| Step and Undo copy | A step that can be undone keeps one copy | Undo knows exactly what to put back |
| Plan and Cloud jobs | A plan can use cloud AI after a yes | Building Meena's app can need several cloud jobs |
| Account and Balance entries | One account has many money lines | All lines together give the balance |
| Dictation | It is connected to nothing | Dictated words can never become an order |

### The design

| This | Has | That |
|---|---|---|
| One Conversation | many | Requests |
| One Request | none or one | Plan. A simple question has no plan |
| One Plan | many | Steps |
| One Step | exactly one | Allowed action. Many steps can use the same action |
| One Step | none or one | Approval that is valid. Only for risky steps |
| One Step | none or one | Undo copy. Only if it can be undone |
| One Plan | none or many | Cloud jobs. Only after a yes |
| One Account | many | Balance entries |
| Dictation | no connection | It stands alone, so dictated words can't become an order |

---

## 4. Ownership ✅

**What is it?** Who creates each thing, who may change it, and where it is kept.

**What does it do?** It keeps people in control. It says clearly what an AI model may never do.

**Example:** A model can suggest "delete 5 invoices", but it can never write Meena's yes.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| The person | The owner of all words, choices and approvals | Decides, changes and deletes |
| The model | The AI that makes suggestions | Can suggest a plan, but can't save or approve anything |
| Code | The fixed part of Argus, which always follows the same rules | Checks each suggestion, does the step and keeps the Undo copy |
| Panoptes | The company that makes Argus | Decides the list of actions and the models, only with a signed update |
| Our server | Our computer on the internet | Keeps only account and money, never words or files |

### The design

| Entity | Who creates it | Who can change it | Where |
|---|---|---|---|
| Conversation, Request | The person, by speaking or typing | The person can delete it | Mac |
| Plan, Step | The model suggests, code checks and saves | The person, or code | Mac |
| **Approval** | **Only the person.** Never a model | Nobody | Mac |
| Dictation | The person | Nobody. Deleted after use | Memory only |
| Setting, Saved choice, Voice profile | The person | The person | Mac |
| Undo copy | Code | Nobody | Mac |
| Allowed action, Expert guide | Panoptes | Only a signed update | Mac |
| Model | Panoptes chooses it, the person downloads it | Only a signed update | Mac |
| Project | The person | The person | Mac |
| Account, Balance entry | The person, or a payment | Our server | Server |
| Cloud job | Code, after a yes | Code | Files and words on the Mac, price on the server |

---

## Extra: States of a step ✅

**What is it?** The situations a step can be in, from start to end.

**What does it do?** They stop Argus from saying "done" too early, or doing a step twice.

**Example:** "Delete 5 old invoices" waits in "Needs a yes" until Meena answers.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Waiting | The step hasn't started | Shows what comes next |
| Needs a yes | Argus has asked | Holds a risky step until the person answers |
| Running | Argus is working | Shows that something is happening, and can be stopped |
| Checking | Argus looks at the result | Prevents a false "done" |
| Done | Checked and finished | Lets people trust the result |
| Refused | The person said no, or didn't answer | Nothing happens |
| Stopped | The person pressed Stop | The work ends safely |
| Failed | It didn't work | Argus says so honestly |
| Undone | The step was taken back | Everything is as before |

### The design

| State | Meaning | What can come next |
|---|---|---|
| Waiting | Not started | Needs a yes, or Running if there is no risk |
| Needs a yes | Argus asked the person | Running, or Refused |
| Running | Argus is doing it | Checking, Stopped or Failed |
| Checking | Argus looks if it really worked (A3) | Done, or Failed |
| Done | Checked and finished | Undone, if it can be undone |
| Refused, Stopped, Failed, Undone | The end | Nothing. A new try is a new step |

### Rules that must always be true

1. **One yes is for one exact step.** If the step changes, the yes is no longer valid.
2. **A yes is used once.** After a crash, Argus asks again.
3. **A dictation never becomes a request.**
4. **Only allowed actions can become steps.**
5. **The history is the list of finished steps.** We don't save it twice.
