# Phase 4: Choose the voice and coder, and test all together

Part 1 of 8: Prove the models · Phase 4 of 30 · Status: **not started**

**We test Argus's voice, the coding model, and everything running together.**

**Why?** Each model may work alone, but together they may need too much memory.

**Example:** You speak a command while a coding job is open. The Mac must not freeze.

---

| | |
|---|---|
| **You do** | Listen to voices and choose. Borrow a Mac with 8 GB. Ask a lawyer about one licence. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | The final list of models, one winner for each job. |
| **Must be ready first** | [Phase 2: Choose the brain](phase-02-choose-the-brain.md), [Phase 3: Choose the ears](phase-03-choose-the-ears.md) |
| **Stays safe because** | Only models we may legally sell with |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 4.1 Choose the voice

**You hear two voices without knowing which is which, and choose.**

- **Build:** Phonon against Kokoro
- **Test it alone with:** 50 fixed replies, blind listening
- **Finished when:** First sound under 400 ms, names clear
- **Make it better later:** Add a pronunciation list

### 4.2 Choose the coder

**The coding model gets 20 small broken projects. We count how many it repairs.**

- **Build:** Qwen3.5-9B on real small bugs
- **Test it alone with:** 20 sample projects with failing tests
- **Finished when:** At least 14 of 20 fixed
- **Make it better later:** Improve the context given, before changing model

### 4.3 Test the memory

**We run everything for 30 minutes and watch that the Mac has enough memory.**

- **Build:** Real load and unload order on 16 GB and 8 GB Macs
- **Test it alone with:** 30-minute scripted session
- **Finished when:** Peak within 8 GB and 4 GB
- **Make it better later:** Smaller context, then a smaller model

### 4.4 Check the permissions to use

**We make sure we may legally use every model in a product we sell.**

- **Build:** Written record for every model and library
- **Test it alone with:** Lawyer review of unclear licences
- **Finished when:** No unclear licence in the manifest
- **Make it better later:** Replace the item, never argue the licence

## This phase is finished when

One winner per job, inside 8 GB. An 8 GB Mac tried.

## If it fails

Use smaller models, or drop 8 GB Macs from 1.1.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Manifest | A list of files, with version and fingerprint. |
| Licence | The rules for using someone else's work. |
| Context | The information the AI gets with a request. |
| Coding model | The bigger model that writes and fixes code. |

---

[← Phase 3](phase-03-choose-the-ears.md) · [Phase 5 →](phase-05-start-the-real-project.md)
