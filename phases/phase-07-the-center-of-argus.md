# Phase 7: The center of Argus

Part 2 of 8: Platform · Phase 7 of 30 · Status: **not started**

**We build the center of Argus, which follows a request from start to finish, and the part that opens and closes models.**

**Why?** If a model crashes, Argus itself must keep running.

**Example:** The model stops. Two seconds later Argus says "Please say that again".

---

| | |
|---|---|
| **You do** | Try it with the internet switched off. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | A typed sentence goes in and an answer comes out, with memory shown. |
| **Must be ready first** | [Phase 5: Start the real project](phase-05-start-the-real-project.md), [Phase 4: Choose the voice and coder, and test all together](phase-04-choose-the-voice-and-coder-and-test-all-together.md) |
| **Stays safe because** | Works with the internet off |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 7.1 Follow a request

**A request goes in, passes every step and an answer comes out.**

- **Build:** Sessions, messages between parts and the empty request steps
- **Test it alone with:** Fake models and fake helper
- **Finished when:** 1,000 requests with no leak or crash
- **Make it better later:** Measure each pipeline step

### 7.2 Run the models separately

**The models run in their own program. If one crashes, Argus keeps going.**

- **Build:** Separate process that loads, runs and cancels models
- **Test it alone with:** Load test without the engine
- **Finished when:** Cancel takes effect under 100 ms
- **Make it better later:** Second runtime for Windows

### 7.3 Save memory

**Models open when needed and close when not. Never two big ones together.**

- **Build:** One large model at a time, idle unload
- **Test it alone with:** Scripted load order with memory pressure
- **Finished when:** Limits never passed
- **Make it better later:** Learn when to preload from use

### 7.4 Restart what is stuck

**A watcher notices a stuck part and restarts it.**

- **Build:** Health checks, restart, stop after repeated crashes
- **Test it alone with:** Kill each process at random
- **Finished when:** Back under 5 s, no repeated action
- **Make it better later:** Shorter recovery for the runner

## This phase is finished when

Models unload when idle. Limits are kept.

## If it fails

Split the runner out, so a crash can't stop Argus.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Engine | The center of Argus. It follows a request from start to finish. |
| Runner | The part that opens, uses and closes the AI models. |
| Helper | The small Mac program that hears you, sees the keys and types. |

---

[← Phase 6](phase-06-ears-keys-and-the-small-bar.md) · [Phase 8 →](phase-08-install-and-update.md)
