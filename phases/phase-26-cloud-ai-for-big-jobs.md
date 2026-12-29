# Phase 26: Cloud AI for big jobs

Part 7 of 8: Cloud and business · Phase 26 of 30 · Status: **not started**

**Argus can suggest cloud AI, show the price, and ask.**

**Why?** Your Mac can't do everything. But the cloud must never be a surprise.

**Example:** "This job needs cloud AI, about $2. Go ahead?" You click, or you stay free.

---

| | |
|---|---|
| **You do** | Do 50 test jobs with our own money. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | The price before, the real cost after, and both close together. |
| **Must be ready first** | [Phase 25: Accounts and money](phase-25-accounts-and-money.md), [Phase 7: The center of Argus](phase-07-the-center-of-argus.md) |
| **Stays safe because** | No yes, no cloud. A limit always applies |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 26.1 Connect to cloud AI

**Our server sends the job and brings back the result.**

- **Build:** Server sends jobs to the chosen cloud AI and streams the result
- **Test it alone with:** Fake cloud AI with every error
- **Finished when:** 0 lost jobs, no charge for failures
- **Make it better later:** Cache repeated context

### 26.2 Ask before sending

**You see which files are sent and what it costs. Then you click.**

- **Build:** Exact files and cost shown before sending
- **Test it alone with:** Network recording
- **Finished when:** Nothing sent before yes, only listed files
- **Make it better later:** Remember a choice per project

### 26.3 Say the price before

**The price at the end must be close to the first one.**

- **Build:** Price range from job type and size
- **Test it alone with:** 50 past jobs
- **Finished when:** Final cost within 25%, 8 of 10
- **Make it better later:** Learn from real costs

### 26.4 Suggest the right helper

**Argus suggests cloud AI only when it is really needed.**

- **Build:** Local, coding model or cloud suggestion
- **Test it alone with:** 200 requests with a known best choice
- **Finished when:** 9 of 10 right, 0 cloud without yes
- **Make it better later:** Tune from choices people change

## This phase is finished when

0 uses without a yes. Estimate within 25%.

## If it fails

Show only a price range and lower limits.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Helper | The small Mac program that hears you, sees the keys and types. |
| Stream | Sending something piece by piece, while it is being made. |
| Context | The information the AI gets with a request. |
| Coding model | The bigger model that writes and fixes code. |

---

[← Phase 25](phase-25-accounts-and-money.md) · [Phase 27 →](phase-27-from-an-idea-to-an-app.md)
