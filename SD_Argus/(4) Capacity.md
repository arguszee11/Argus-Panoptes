# (4) Capacity

**Argus by Panoptes Inc** · System design, step 4 of 10 · Started Dec 30, 2026

🟦 **Draft. Not approved yet.**

**What is it?** Capacity means how much Argus needs: memory, disk space, time, battery, internet and server.

**What does it do?** It shows with numbers if our design fits, before we build it. If something is too big, we change it now on paper.

**Example:** Before Meena opens a second salon, she counts chairs, water and staff. She doesn't find out on the first day that ten customers don't fit.

**The question of this step:** will it fit on one Mac, and how much will our server need?

| # | Topic | Status |
|---|---|---|
| 1 | Memory and storage | 🟦 Draft |
| 2 | Speed and battery | 🟦 Draft |
| 3 | DAU and MAU | 🟦 Draft |
| 4 | Throughput | 🟦 Draft |
| 5 | Network and bandwidth | 🟦 Draft |
| Extra | Capacity rules, K1 to K10 | 🟦 Draft |

**Where each number comes from:** 📏 measured by us · 🧮 calculated from known sizes or other people's tests · 🤔 our guess. Only two rows here use a measurement, and it comes from the old prototype.

---

## 1. Memory and storage

**What is it?** **Memory** is the desk where work happens now. **Storage** is the cupboard where things are kept.

**What does it do?** It tells us which AI models can be open together, and how much space Argus takes.

**Example:** The brain and the coding model don't fit on the desk together. One must go back to the cupboard first.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Memory on a 16 GB Mac | The desk space Argus may use: 8 GB (N7) | Leaves 8 GB for the Mac and the browser |
| Memory on an 8 GB Mac | A small desk: 4 GB (N7) | Shows what a small Mac can and can't do |
| Models on the disk | The AI files in the cupboard | They are almost all of the space Argus takes |
| Conversations on the disk | Words, plans and steps | Text is tiny, so 30 days are no problem |
| Undo copies | What is needed to put something back (E10) | Need a limit, because copies of files can be big |

### The design

**Memory on a 16 GB Mac (limit 8 GB)**

| Situation | Needs about | Fits? | From |
|---|---|---|---|
| English voice command | 5.2 GB | Yes | 🧮 |
| Tamil or Hindi voice command, with translation | 6.1 GB | Yes | 🧮 |
| Coding | 6.9 GB | Just enough | 🧮 |
| Coding, and English dictation at the same time | 7.8 GB | Very tight | 🧮 |
| Coding, and Tamil or Hindi dictation at the same time | 8.5 GB | **No** | 🧮 |
| Brain and coding model together | 10 GB | **No** | 🧮 |

**Memory on an 8 GB Mac (limit 4 GB)**

| Situation | Needs about | Fits? | From |
|---|---|---|---|
| Small brain and English | 3.1 GB | Yes | 🤔 |
| Small brain, Tamil or Hindi, and translation | 3.8 GB | Very tight | 🤔 |
| Small brain, with English and Tamil or Hindi both open | 4.7 GB | **No** | 🤔 |
| Coding model | 6.9 GB | **No.** Argus offers cloud AI | 🧮 |

**Storage on the disk (N17: 8 GB, or 14 GB with the coding model)**

| What | Needs about | From |
|---|---|---|
| Models for the first release | 5.5 GB | 🧮 |
| The app itself | 0.5 GB | 🤔 |
| Conversations for 30 days, 100 requests a day | 0.02 GB | 🤔 |
| Undo copies, highest | 1 GB | Our limit (K4) |
| **Total** | **about 7 GB** | 🧮 |
| Coding model, only if wanted | 6 GB more, together about 13 GB | 🧮 |
| While the brain is being updated | 3 GB more for a short time | 🧮 |

---

## 2. Speed and battery

**What is it?** How long people wait, and how much power Argus uses.

**What does it do?** It divides the waiting time between the parts, so each part knows its limit. This is called a **latency budget**.

**Example:** A bus trip of 30 minutes: 5 to walk, 20 to ride, 5 to walk. If the ride takes 28, the whole trip is late.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Voice budget | 1.5 seconds, divided into parts (N3) | Shows which part is too slow |
| Dictation budget | 2 seconds, divided into parts (N1) | Shows if better wording fits into the time |
| Tokens per second | How fast an AI writes. A **token** is a piece of a word | Decides if dictation is quick enough |
| Battery budget | 10% in a normal day (N16) | Shows how many minutes of AI work we have |

### The design

**Voice command, after the silence (limit 1.5 seconds)**

| Part | Time | From |
|---|---|---|
| Speech to text | 0.1 s | 📏 Prototype: 0.03 to 0.1 s in English |
| The brain understands and plans | 0.8 s | 🤔 |
| Safety check and action | 0.3 s | 🤔 |
| Check if it worked | 0.2 s | 🤔 |
| **Total** | **1.4 s** | Only 0.1 s left |

**Dictation, 30 seconds of speech, after letting go (limit 2 seconds)**

30 seconds are about 65 words, or about 85 tokens. 🧮

| Part | Fast AI, 60 tokens a second | Slow AI, 25 tokens a second | From |
|---|---|---|---|
| Last words to text | 0.1 s | 0.1 s | 📏 Prototype, English |
| AI starts | 0.2 s | 0.3 s | 🤔 |
| Better wording | 1.4 s | 3.4 s | 🧮 |
| Put it at the cursor | 0.1 s | 0.1 s | 🤔 |
| **Total** | **1.8 s: fits** | **3.9 s: too slow** | 🧮 |

Tamil and Hindi need translation too. So Argus must work ahead while the person is still speaking (K7).

**Battery in an 8-hour day (limit 10%, about 5.4 watt-hours on a small MacBook Air)**

| What | Uses about | From |
|---|---|---|
| Waiting for "Hey Argus" all day | 1 watt-hour | 🤔 |
| 100 uses, about 3 seconds of AI work each | 1.5 watt-hours | 🤔 |
| **Normal day** | **2.5 watt-hours, about 5%** | 🤔 |
| One hour of coding with the local AI | 20 watt-hours, about 37% | 🤔 |

---

## 3. DAU and MAU

**What is it?** **DAU** (daily active users) are the people who use Argus on one day. **MAU** (monthly active users) are the people who use it in one month.

**What does it do?** They show how many people really use Argus, and how big our server must be.

**Example:** 100 people visit Meena's salon in a month, but only 4 on one day. She needs chairs for 4, not for 100.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| DAU | People on one day | Decides the daily work of the server |
| MAU | People in one month | Shows how big Argus has become |
| DAU divided by MAU | How often people come back | Shows if Argus is a habit. 40 of 100 is a high goal |
| Uses per person | How often one person uses Argus in a day | Decides battery and storage on the Mac |

### The design

These are examples to plan with, not forecasts. 🤔

| Stage | MAU | DAU | Uses on all Macs in a day |
|---|---|---|---|
| Small test | 10 | 5 | 500 |
| First release | 100 | 40 | 4,000 |
| Growing | 10,000 | 4,000 | 400,000 |
| Big | 1,000,000 | 400,000 | 40 million |

One person: 100 uses a day. 40 dictations, 40 voice commands and 20 Chat requests.

**The good news:** these uses happen on people's own Macs. 40 million uses a day need **no server** from us.

---

## 4. Throughput

**What is it?** How many jobs arrive at the same time.

**What does it do?** It tells us how strong our server must be at the busiest moment.

**Example:** A bakery sells 200 breads a day, but 80 of them between 8 and 9 in the morning. That hour decides how many ovens it needs.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Jobs on one Mac | One at a time. The next one waits (X5) | Keeps the Mac quick and the memory safe |
| Cloud jobs in a month | Only big jobs, after a yes | The only AI work that touches our server |
| Jobs at the busiest moment | How many run together | Decides the size of the server |
| Limits of the cloud company | How much they let us send in a minute | May stop us before our own server does |

### The design

We plan with these guesses: 5 of 100 people use cloud AI in a month, each starts 4 jobs, and a job takes 30 minutes. The busiest moment is 5 times the average. 🤔

| Stage | Cloud jobs in a month | At the same time, average | At the busiest moment |
|---|---|---|---|
| 100 MAU | 20 | almost 0 | 1 or 2 |
| 10,000 MAU | 2,000 | 1.4 | about 7 |
| 1,000,000 MAU | 200,000 | 139 | about 700 |

One small server is enough for a long time, because it only passes jobs on. At 1,000,000 people we need several.

**What a cloud job may cost, only as an example:** 2 million tokens in and 0.2 million out, with a model at $2 and $10 for 1 million tokens, cost us **$6**. 🧮 The job size is a guess. If it is right, $5 is not enough for a whole app.

---

## 5. Network and bandwidth

**What is it?** **Network** means what goes over the internet. **Bandwidth** means how much can pass at once.

**What does it do?** It shows what people must download, and what we must pay for sending it.

**Example:** A water pipe. A thin pipe is fine for a glass of water, but not for a swimming pool.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Daily work | Dictation, voice and local Chat | Needs 0 internet. Private and free |
| First download | The app and its models | The biggest transfer. Must be able to pause (CO5) |
| Updates | New versions of the app, sometimes of a model | Small most of the time |
| Cloud job | The request and the approved files | Small, and only after a yes |
| Our download traffic | All downloads together | Can become our biggest server cost |

### The design

| What | Size | From |
|---|---|---|
| Dictation, voice, local Chat | 0 | Our rule (S2) |
| First download | about 6 GB. 16 minutes at 50 Mbit/s, 80 minutes at 10 Mbit/s | 🧮 |
| App update | about 0.5 GB or less | 🤔 |
| New brain | 3 GB | 🧮 |
| Cloud job | 1 to 20 MB | 🤔 |

| New people | Download traffic |
|---|---|
| 100 | 0.6 TB |
| 10,000 | 60 TB |
| 1,000,000 | 6,000 TB |

So the downloads are the heavy part, not the AI work. Who hosts the model files is decided in step 6 (HLD).

**On our server:** about 10 KB for each account. 1,000,000 people are about 10 GB. 🤔 Words and files pass through for a cloud job, but are never saved (S21).

---

## Extra: Capacity rules

**What is it?** Rules that follow from the numbers above.

**What does it do?** They make sure that Argus stays inside its limits.

**Example:** The table shows that Tamil dictation doesn't fit next to coding. K3 says what Argus does then.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| K1 | The two biggest models take turns | The Mac never runs out of memory |
| K2 | Only the chosen languages are open | Makes 8 GB Macs possible |
| K3 | Dictation goes before coding | Priya can write a message while Argus fixes a bug |
| K4 | A limit for Undo | The disk doesn't fill up with copies |
| K5 | A check before the download | Nobody waits 80 minutes and then has no space |
| K6 | Careful model updates | The old model stays until the new one works |
| K7 | Working ahead | The text is ready soon after letting go |
| K8 | A clear "normal day" | Makes the battery goal fair and testable |
| K9 | No AI server in the first release | Less to build, to pay for and to protect |
| K10 | Testing on slow Macs too | A fast Mac can hide a problem |

### The design

| # | Rule | How we test it |
|---|---|---|
| K1 | The brain and the coding model are never open together | Start coding, then give a command. Memory stays under 8 GB |
| K2 | Only the speech models of the chosen languages are open. On an 8 GB Mac, one at a time | Choose Tamil on an 8 GB Mac. Memory stays under 4 GB |
| K3 | Dictation during coding works. In English, the coding model improves the text. In Tamil or Hindi, coding pauses | Dictate during a coding job. The text appears, and coding continues afterwards |
| K4 | Undo works for 30 days, or until 1 GB is full. Then the oldest copies go first. For moving and renaming, Argus saves only the old place and name. If a copy doesn't fit, Argus asks before the step | Fill 1 GB. The oldest copy goes, and Argus says so |
| K5 | Before the first download, 12 GB must be free, or 18 GB with the coding model | Try with 5 GB free. Argus says so before it starts |
| K6 | Models are updated one at a time. The old one is deleted only after the new one works | Break an update. The old model still works |
| K7 | In long dictation, finished sentences are translated and improved while the person still speaks | Dictate 30 seconds. The text appears in under 2 seconds |
| K8 | A normal day means 100 uses without coding. Before long coding on battery, Argus suggests the charger | Run 100 uses in 8 hours. The battery loses at most 10% |
| K9 | The first release needs no server for AI work, only a place for downloads and updates | Turn our server off. Everything on the Mac works |
| K10 | Every speed and memory test also runs on a Mac with an M1 chip and one with 8 GB | The results of all Macs are in one table |

### What we must remember

- **Most numbers are calculated or guessed.** The model test after step 5 replaces them.
- **The weakest point is the speed of better wording.** It needs about 60 tokens a second, or K7.
- **K7 has a risk.** A later sentence can change the meaning of an earlier one, so Argus must be able to correct it before the keys are released.
- **An 8 GB Mac is not sure.** Very little room is left in Tamil and Hindi.
- **Two requirements become more exact after a yes:** N16 (a normal day has 100 uses and no coding) and N17 (the limit doesn't count the short time of a model update).
