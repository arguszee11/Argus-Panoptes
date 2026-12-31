# (4) Capacity estimation

**Argus by Panoptes Inc** · System design, step 4 of 10 · Started Dec 30, 2026

✅ **Step 4 is finished.** Approved Dec 31, 2026.

**What is it?** Capacity estimation means calculating how much work our system must carry: users, requests, database, cache, internet and servers.

**What does it do?** It tells us how big to build, so that Argus doesn't crash when many people come, and we don't pay for servers that nobody uses.

**Example:** Before a wedding, Meena's cousin counts the guests. From the guests come the plates, the rice, the cooks and the size of the kitchen. We do the same: from the **users** come the requests, the database, the cache and the servers.

**The question of this step:** how much must our server and each Mac carry, and what breaks first?

| # | Topic | Status |
|---|---|---|
| 1 | DAU and MAU | ✅ Approved Dec 31, 2026 |
| 2 | Throughput | ✅ Approved Dec 31, 2026 |
| 3 | Memory and storage (database and cache) | ✅ Approved Dec 31, 2026 |
| 4 | Network and bandwidth | ✅ Approved Dec 31, 2026 |
| 5 | Speed and battery | ✅ Approved Dec 31, 2026 |
| Extra | Number of servers, what breaks first, rules K1 to K20 | ✅ Approved Dec 31, 2026 |

DAU and MAU come first here, because every other number is calculated from them.

**Where each number comes from:** 📏 measured by us · 🧮 calculated · 🤔 our guess.

**What runs where**

| On each person's Mac | On our server |
|---|---|
| Dictation, voice, local Chat, all words and files | Sign-in, account, balance and payments |
| Local database and AI models | Passing approved cloud jobs to the cloud AI company |
| | Update check, and the download of the app and models |

---

## 1. DAU and MAU

**What is it?** **DAU** (daily active users) are the people who use Argus on one day. **MAU** (monthly active users) are the people who use it in one month.

**What does it do?** It is the start of every calculation. More users mean more requests, more data and more servers.

**Example:** 100 people visit Meena's salon in a month, but only 4 on one day. She needs chairs for 4, not for 100.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| MAU | People in one month | Shows how big Argus is |
| DAU | People on one day. We plan with 40 of 100 | Decides the daily work of the server |
| Cloud users | People who use cloud AI. We plan with 5 of 100 | Only they need an account and make real work for the server |
| Cloud jobs | Big jobs after a yes. We plan with 4 a month for each cloud user | They are the heaviest work |

### The design

These are examples to plan with, not forecasts. 🤔

| | Start | Growing | Big |
|---|---|---|---|
| MAU | 100 | 10,000 | 1,000,000 |
| DAU | 40 | 4,000 | 400,000 |
| Cloud users in a month | 5 | 500 | 50,000 |
| Cloud jobs in a month | 20 | 2,000 | 200,000 |
| Cloud jobs in a day | 1 | 67 | 6,667 |
| Local uses on all Macs in a day (100 for each person) | 4,000 | 400,000 | 40,000,000 |

The last line needs no server, because it happens on people's own Macs.

---

## 2. Throughput

**What is it?** How many requests the server must answer in one second. The technical name is **RPS** (requests per second).

**What does it do?** It decides how strong and how many our servers must be.

**Example:** A bakery sells 200 breads a day, but 80 of them between 8 and 9 in the morning. That hour decides how many ovens it needs.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Average RPS | Requests in a day, divided by 86,400 seconds | Shows the normal load |
| Peak RPS | The busiest moment. We plan with 5 times the average | The server must survive this, not only the average |
| Open jobs | Cloud jobs that run at the same moment. We plan with 30 minutes for each job | Each one keeps a connection open, also when little happens |
| Tokens per minute | How much text we send to the cloud AI company in one minute | The company has a limit. Above it, requests are refused |

### The design

**Requests in one day** 🧮

| Kind of request | How we count | Start | Growing | Big |
|---|---|---|---|---|
| Update check | 1 for each DAU | 40 | 4,000 | 400,000 |
| Account: sign-in, balance, prices | 20 for each cloud user of that day | 40 | 4,000 | 400,000 |
| Cloud AI calls | 60 for each job | 40 | 4,000 | 400,000 |
| **Total in a day** | | **120** | **12,000** | **1,200,000** |
| **Average RPS** | total ÷ 86,400 | almost 0 | 0.14 | 14 |
| **Peak RPS** | average × 5 | almost 0 | 0.7 | **70** |

**Cloud jobs at the same time** 🧮

| | Start | Growing | Big |
|---|---|---|---|
| Average | almost 0 | 1.4 | 139 |
| Peak | 1 | 7 | **about 700** |
| Tokens per minute at the peak (2.2 million for each job) | 0.07 million | 0.5 million | **51 million** |

**On the Mac:** one job at a time, and the next one waits (X5).

---

## 3. Memory and storage

**What is it?** **Storage** keeps data for a long time, in a **database**. **Memory** holds data for a short time. A **cache** is a fast memory for things we need again and again.

**What does it do?** It tells us how big the database and the cache must be, and how fast they grow.

**Example:** The storeroom of a shop is the database. The shelf next to the cash desk is the cache: small, but quick to reach.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Server database | Accounts, balance, jobs and usage. Never words or files (S21) | Must never lose a payment |
| Database growth | How much is added in a year | Shows when we need a bigger disk |
| Copies | A second live copy and a backup | If one disk breaks, nothing is lost |
| Database writes | How often we save in one second | Can slow a database down more than its size |
| Server cache | Sign-ins, prices, limits and the state of running jobs | Saves asking the database each time |
| Server working memory | The open connections of running jobs | If it is full, the server crashes |
| Mac database | Conversations, plans, settings and choices | Stays small, because text is small |
| Mac memory | The AI models that are open | Decides which models can run together |

### The design

**A. Size of one record in the server database** 🤔

| Record | Entity | Size |
|---|---|---|
| Account | E15 | 2 KB |
| Balance entry | E17 | 0.5 KB |
| Cloud job, without its content | E16 | 2 KB |
| Usage of the 60 AI calls in one job | part of E16 | 18 KB |

**B. Server database** 🧮

One job adds 0.5 + 2 + 18 = 20.5 KB.

| | Start | Growing | Big |
|---|---|---|---|
| New data in a year | 5 MB | 0.5 GB | 49 GB |
| With indexes, which help to find things quickly (× 2) | 10 MB | 1 GB | 98 GB |
| With a second copy and a backup (× 3) | 30 MB | 3 GB | **295 GB** |
| Accounts, if 1 of 10 people has one | 20 KB | 2 MB | 200 MB |
| Writes per second at the peak, 2 for each AI call | almost 0 | 0.5 | 46 |

One normal database can do this, even at the big size.

**C. Server cache** 🧮

| What | Size of one | Start | Growing | Big |
|---|---|---|---|---|
| Cloud users of the day | 5 KB | 0.01 MB | 1 MB | 100 MB |
| Running jobs at the peak | 50 KB | 0.05 MB | 0.4 MB | 35 MB |
| **Total** | | under 1 MB | 1.4 MB | **135 MB** |

A cache of 1 GB is enough for a long time. In the beginning we don't need a separate cache at all.

**D. Working memory of the server** 🧮

| How we build it | 700 jobs at the peak |
|---|---|
| The server holds all files of a job (20 MB each) | 14 GB. **It can crash** |
| The server passes everything on in small pieces (1 MB each) | 0.7 GB. Safe |

**E. On the Mac**

The database for 30 days is about 0.02 GB (100 requests a day, 5 KB each). 🧮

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

## 4. Network and bandwidth

**What is it?** **Network** means what goes over the internet. **Bandwidth** means how much can pass in one second.

**What does it do?** It shows how wide our "pipe" must be, and what the traffic costs.

**Example:** A thin water pipe is fine for a glass of water, but not for a swimming pool.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Cloud job traffic | The text and files that go through our server | Decides the internet connection of the server |
| First download | 6 GB for each new person | The heaviest traffic of all |
| App updates | A new version for everybody | Small for one person, very big for a million |
| Download network, or **CDN** | Many computers around the world that hold copies of our files | Takes the downloads away from our server |

### The design

One cloud job sends about 8 MB in and 8 MB out, together 16 MB. We plan with 1 new person for every 10 MAU, and 2 app updates a month. 🤔

| Traffic in a month 🧮 | Start | Growing | Big |
|---|---|---|---|
| Cloud jobs through our server | 0.3 GB | 32 GB | 3.2 TB |
| Our server at the peak | almost 0 | 0.5 Mbit/s | 50 Mbit/s |
| First downloads | 0.06 TB | 6 TB | 600 TB |
| Updates, whole app (0.5 GB) | 0.1 TB | 10 TB | **1,000 TB** |
| Updates, only the changed parts (0.05 GB) | 0.01 TB | 1 TB | 100 TB |

- **At the big size, downloads need about 2 Gbit/s on average.** Our own server must not do this. A CDN must.
- **Updates can cost more than first downloads.** Sending only the changed parts saves 900 TB a month.
- **For one person:** the first download takes 16 minutes at 50 Mbit/s, or 80 minutes at 10 Mbit/s. Dictation, voice and local Chat need 0 (S2).

---

## 5. Speed and battery

**What is it?** How long people wait, and how much power Argus uses.

**What does it do?** It divides the waiting time between the parts, so each part knows its limit. This is called a **latency budget**.

**Example:** A bus trip of 30 minutes: 5 to walk, 20 to ride, 5 to walk. If the ride takes 28, the whole trip is late.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| Server answer time | The wait for an account or balance request | Shows if the server is overloaded |
| Uptime | The part of the month in which the server works | 99.9% means at most 43 minutes of failure in a month |
| Voice budget | 1.5 seconds, divided into parts (N3) | Shows which part is too slow |
| Dictation budget | 2 seconds, divided into parts (N1) | Shows if better wording fits into the time |
| Tokens per second | How fast an AI writes. A **token** is a piece of a word | Decides if dictation is quick enough |
| Battery budget | 10% in a normal day (N16) | Shows how much AI work is possible |

### The design

**On our server** (new goals)

| What | Goal |
|---|---|
| Account and balance requests | 95 of 100 answered in under 0.3 seconds |
| Extra wait that our server adds to a cloud AI call | Under 0.1 seconds |
| Uptime | 99.9% |

**On the Mac**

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

## Extra: Number of servers, and what breaks first

**What is it?** The result of all the numbers above.

**What does it do?** It tells us what to rent at each size, and where the first crash would come from.

**Example:** A restaurant can have enough tables and still fail, because the kitchen is too small.

### The points explained

| Point | What is it? | What does it do? |
|---|---|---|
| App server | The computer that runs our server program | Answers requests and passes jobs on |
| Spare server | One more than we need | If one fails, people notice nothing |
| Load balancer | A guide at the door | Sends each request to a server that is free |
| Bottleneck | The part that is full first | Shows where to work first |

### The design

We plan with one small server for 100 RPS or 300 open jobs. 🤔 A load test must prove it.

| | Start | Growing | Big |
|---|---|---|---|
| App servers | 1 | 2 (1 + 1 spare) | 4 (3 + 1 spare) |
| Database | 1 small, with a daily backup | 1, and a second live copy | 1 bigger, and a second live copy |
| Separate cache | No | No | 1 GB |
| Load balancer | No | Yes | Yes |
| CDN for downloads | Yes | Yes | Yes |

**What breaks first**

| Order | What | Why | What we do |
|---|---|---|---|
| 1 | The limit of the cloud AI company | 700 jobs need 51 million tokens a minute | Jobs wait in a queue, and we agree on a higher limit in time (K12) |
| 2 | Working memory of the server | Holding whole files fills it | Pass on small pieces (K13) |
| 3 | Downloads on an update day | Everybody downloads at once | CDN, and spread over a day (K14) |
| 4 | The database | It is far from its limit | Watch it (K19) |

**Money that passes through us:** an example job costs us about $6 (2 million tokens in and 0.2 million out, at $2 and $10 for 1 million). 🧮 The job size is a guess. That makes $12,000 a month at 10,000 MAU, and $1.2 million at 1,000,000 MAU. So people must pay before the job starts, and $5 may not be enough for a whole app.

---

## Extra: Capacity rules

**What is it?** Rules that follow from the numbers above. K1 to K10 are for the Mac, K11 to K20 for the server.

**What does it do?** They make sure that Argus doesn't crash and stays inside its limits.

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
| K11 | A limit for each person | One broken or bad app can't stop the server for everybody |
| K12 | A waiting line for cloud jobs. The technical name is **queue** | Too many jobs wait, and don't fail |
| K13 | Passing data on in small pieces. The technical name is **streaming** | The server's memory stays free, and no file is kept |
| K14 | Downloads from a CDN, spread over time | An update day doesn't break anything |
| K15 | Each payment and each use is counted only once | A bad connection never charges Meena twice |
| K16 | The database is the truth, the cache is only a quick copy | A lost cache never loses money |
| K17 | One spare server, from 10,000 MAU on | One broken server isn't noticed |
| K18 | The Mac works without our server | If everything of ours fails, dictation still works |
| K19 | Measuring and warning early | We add a server before the old ones are full |
| K20 | A test with too much work. The technical name is **load test** | We see the crash in a test, not with real people |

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
| K9 | The first release needs no server for AI work, only a place for downloads and the update check | Look at the internet traffic. Only these two are there |
| K10 | Every speed and memory test also runs on a Mac with an M1 chip and one with 8 GB | The results of all Macs are in one table |
| K11 | At most 60 account requests a minute, and 2 cloud jobs at once, for each person | Send 1,000 requests from one account. Others notice nothing |
| K12 | If the cloud AI company is at its limit, jobs wait and people see their place in the line | Start more jobs than allowed. 0 jobs are lost |
| K13 | The server never holds a whole file. It passes on small pieces and saves nothing | Run 100 jobs of 20 MB. Memory stays under 1 GB |
| K14 | All downloads come from a CDN. Updates are spread over 24 hours, and send only the changed parts where possible | Release a test update. Our own server sends 0 files |
| K15 | Every payment and use has its own number, and is counted once | Send the same payment 10 times. The balance changes once |
| K16 | The balance is always decided by the database | Delete the cache during a job. The balance is right |
| K17 | From 10,000 MAU on, there is one server more than needed, and a second live copy of the database | Turn one server off. 0 jobs are lost |
| K18 | Local work never waits for our server | Turn our server off. Dictation, voice and local Chat still work |
| K19 | We get a warning at 70% of any limit: processor, memory, disk, connections and tokens per minute | Reach 70% in a test. The warning comes within 5 minutes |
| K20 | Before each bigger stage, we test with twice the expected peak | 140 RPS and 1,400 open jobs before 1,000,000 MAU. 0 crashes |

### What we must remember

- **The users decide everything.** If 20 of 100 people use cloud AI and not 5, the cloud numbers become 4 times bigger.
- **Most numbers are guesses.** We replace them with real ones after the model test and after the first release.
- **The first release has no cloud AI.** It needs only the CDN and the update check. The account, database and cloud servers come in phase 26. We design for growth, but don't pay for it now.
- **On the Mac, the weakest point is the speed of better wording.** It needs about 60 tokens a second, or K7. K7 has a risk: a later sentence can change the meaning of an earlier one, so Argus must be able to correct it before the keys are released.
- **An 8 GB Mac is not sure.** Very little room is left in Tamil and Hindi.
- **Not calculated yet:** servers for teams and companies (phase 29), and the price of the servers. The company we rent from is chosen in step 6 or later.
- **Two requirements were made more exact:** N16 (a normal day has 100 uses and no coding) and N17 (the limit doesn't count the short time of a model update).
