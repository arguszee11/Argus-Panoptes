# Phase 19: Small Macs and real privacy

Part 5 of 8: First release · Phase 19 of 30 · Status: **not started**

**We make Argus work on small Macs, and prove that nothing leaves the Mac.**

**Why?** "Private" is only a word until we can prove it.

**Example:** A test watches the internet connection for a day. Your words never appear.

---

| | |
|---|---|
| **You do** | Try it on a real Mac with 8 GB. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | A report: 0 words sent. And one button that deletes everything. |
| **Must be ready first** | [Phase 4: Choose the voice and coder, and test all together](phase-04-choose-the-voice-and-coder-and-test-all-together.md), [Phase 17: When things go wrong](phase-17-when-things-go-wrong.md) |
| **Stays safe because** | The test checks all network traffic |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 19.1 Macs with 8 GB

**Smaller models for smaller Macs. If it isn't good enough, we say so honestly.**

- **Build:** Smaller models and stricter unloading
- **Test it alone with:** A real 8 GB Mac
- **Finished when:** 4 GB limit kept, 85 of 100 on the test set
- **Make it better later:** Or honestly require 16 GB

### 19.2 Prove that nothing leaves

**A test watches the internet connection. Your words never appear there.**

- **Build:** Test that records every connection
- **Test it alone with:** All local functions, internet on
- **Finished when:** 0 connections except updates
- **Make it better later:** Show the proof inside the app

### 19.3 Search for leftovers

**We look through the whole disk for words you said. They may be only where we promised.**

- **Build:** Search the disk for words that were spoken
- **Test it alone with:** A marked sentence, then a full search
- **Finished when:** Found only where the page says
- **Make it better later:** Shorter storage time by default

### 19.4 Delete everything

**One button removes all your data.**

- **Build:** One button and a clean uninstall
- **Test it alone with:** Compare the disk before and after
- **Finished when:** Nothing left
- **Make it better later:** Export before deletion

## This phase is finished when

4 GB limit kept. 0 words sent.

## If it fails

Say "16 GB only" honestly.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |

---

[← Phase 18](phase-18-the-first-five-minutes.md) · [Phase 20 →](phase-20-first-release-to-real-people.md)
