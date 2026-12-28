# Phase 5: Start the real project

Part 2 of 8: Platform · Phase 5 of 30 · Status: **not started**

**We start the real project, with automatic checks on every change.**

**Why?** The prototype showed that small mistakes hide easily. A machine should catch them, not you.

**Example:** Like a spelling checker that doesn't let a wrong word be saved.

---

| | |
|---|---|
| **You do** | Create the new project on GitHub and approve the plan. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | A green tick when all is fine, a red cross when something broke. |
| **Must be ready first** | [Phase 1: Agree and learn the parts](phase-01-agree-and-learn-the-parts.md) |
| **Stays safe because** | No secrets, recordings or models in the project |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 5.1 Make the project

**One clean place for all the code of Argus.**

- **Build:** One project: helper, engine, runner, app, server
- **Test it alone with:** Fresh clone on a second account
- **Finished when:** Builds with one command
- **Make it better later:** Cut build time

### 5.2 Check every change

**A machine checks every change. A broken change can't get in.**

- **Build:** Format, types, tests, coverage
- **Test it alone with:** A change that breaks each rule
- **Finished when:** Every broken change is blocked
- **Make it better later:** Run only what a change affects

### 5.3 Check that parts fit

**We test that the parts still understand each other after a change.**

- **Build:** Shared message definitions, checked on both sides
- **Test it alone with:** Replay of recorded messages
- **Finished when:** An incompatible change can't merge
- **Make it better later:** Publish a change list for each contract

### 5.4 Keep secrets out

**Passwords, recordings and forbidden code are blocked automatically.**

- **Build:** Blocks keys, recordings, models and GPL code
- **Test it alone with:** Planted fake key and GPL package
- **Finished when:** Both are blocked
- **Make it better later:** Add new patterns after each review

## This phase is finished when

A broken change is stopped automatically.

## If it fails

Fix the checks before writing any feature.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Contract | A fixed agreement: what one part gives and what the other part gets. |
| Engine | The center of Argus. It follows a request from start to finish. |
| Runner | The part that opens, uses and closes the AI models. |
| Helper | The small Mac program that hears you, sees the keys and types. |
| Coverage | How much of the code is checked by tests. |
| GPL | A licence that could force us to make our own code public. |

---

[← Phase 4](phase-04-choose-the-voice-and-coder-and-test-all-together.md) · [Phase 6 →](phase-06-ears-keys-and-the-small-bar.md)
