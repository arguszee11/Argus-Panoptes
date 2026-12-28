# Phase 2: Choose the brain

Part 1 of 8: Prove the models · Phase 2 of 30 · Status: **not started**

**We test which AI "brain" understands requests best on your Mac.**

**Why?** Every request goes through this model. If it is slow or wrong, all of Argus is slow or wrong.

**Example:** We say "make it a bit quieter". The brain must choose "lower the volume", not "I don't know".

---

| | |
|---|---|
| **You do** | Download three models (about 6.2 GB). I give you the commands. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | A table: each model, how many of 100 it got right, and how fast it was. |
| **Must be ready first** | [Phase 1: Agree and learn the parts](phase-01-agree-and-learn-the-parts.md) |
| **Stays safe because** | Pretend actions only. Nothing real runs |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 2.1 Write the exam

**We write 100 new sentences with the right answers. No model has seen them.**

- **Build:** 100 new sentences: commands, plans, numbers, impossible requests
- **Test it alone with:** Two-person check of every expected answer
- **Finished when:** No sentence was shown to a model before
- **Make it better later:** Add 20 real sentences after each tester week

### 2.2 Test the brains

**Every model takes the same exam. The best one wins.**

- **Build:** Qwen3.5-4B, today's 4B, and the 2B-class models
- **Test it alone with:** Harness with pretend actions
- **Finished when:** Winner at 95 of 100 or better
- **Make it better later:** Test the backup when a new version appears

### 2.3 Make answers readable

**The model must answer in a fixed form, so our code can always read it.**

- **Build:** Output restricted to valid job sheet
- **Test it alone with:** 1,000 random requests
- **Finished when:** 0 broken answers get through
- **Make it better later:** Shorten the prompt to cut time

### 2.4 Measure the speed

**We measure how long you wait. If it is too long, we make it faster.**

- **Build:** Time to first and last token, cold and warm
- **Test it alone with:** Fixed 200-request replay
- **Finished when:** Warm interpretation under 700 ms in 19 of 20 cases
- **Make it better later:** Prompt cache, then a smaller model

## This phase is finished when

95 of 100 right, in under 1.5 seconds.

## If it fails

Try the backup. If all are slow, rethink "always use a model".

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Harness | A test machine. It runs the same test again and again and counts the points. |
| Token | A piece of a word. AI models read and write in tokens. |

---

[← Phase 1](phase-01-agree-and-learn-the-parts.md) · [Phase 3 →](phase-03-choose-the-ears.md)
