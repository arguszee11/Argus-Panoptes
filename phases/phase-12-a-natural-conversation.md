# Phase 12: A natural conversation

Part 3 of 8: Voice and dictation · Phase 12 of 30 · Status: **not started**

**Argus learns to have a conversation: wait, listen, go quiet, stop.**

**Why?** These are your own rules. They make it feel like talking to a person.

**Example:** "Open Notes and…" (you think) "…add milk." That is one job, not two.

---

| | |
|---|---|
| **You do** | Try the silence time with five people. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | Argus goes quiet when you speak, and waits when you pause. |
| **Must be ready first** | [Phase 9: Dictation in English](phase-09-dictation-in-english.md), [Phase 11: Hey Argus and your voice](phase-11-hey-argus-and-your-voice.md) |
| **Stays safe because** | Stop works even when the model is stuck |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 12.1 Know when you finished

**Argus waits 2.5 seconds of silence before it starts.**

- **Build:** 2.5 s silence, adjustable from 2 to 3 s
- **Test it alone with:** Recorded speech with marked pauses
- **Finished when:** No cut-off in 95 of 100
- **Make it better later:** Shorter wait when a sentence is clearly complete

### 12.2 Go quiet for you

**You start speaking, and Argus stops speaking.**

- **Build:** Speech stops output
- **Test it alone with:** Play speech over a reply
- **Finished when:** Quiet under 300 ms in 19 of 20 cases
- **Make it better later:** Ignore coughs and laughter

### 12.3 Keep one job

**What you add after a pause goes into the same job.**

- **Build:** New speech changes the current job sheet
- **Test it alone with:** Text events only, no audio
- **Finished when:** 19 of 20 merged correctly
- **Make it better later:** Detect a truly new request

### 12.4 Stop at once

**"Stop Argus" always works, even when the AI is stuck.**

- **Build:** "Stop Argus", × and the mic switch, without a model
- **Test it alone with:** Frozen model, busy engine
- **Finished when:** Under 500 ms in every state
- **Make it better later:** More natural stop phrases

## This phase is finished when

Same plan 19 of 20. Quiet in 0.3 seconds.

## If it fails

Change the silence time and test with 5 people.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Engine | The center of Argus. It follows a request from start to finish. |

---

[← Phase 11](phase-11-hey-argus-and-your-voice.md) · [Phase 13 →](phase-13-argus-answers.md)
