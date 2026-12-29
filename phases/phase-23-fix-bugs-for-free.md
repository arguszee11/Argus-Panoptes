# Phase 23: Fix bugs for free

Part 6 of 8: Chat and coding · Phase 23 of 30 · Status: **not started**

**Argus fixes small bugs on your Mac, for free.**

**Why?** Many bugs are small. They don't need an expensive model.

**Example:** "The login button shows an error." Argus finds the line, fixes it and runs the tests.

---

| | |
|---|---|
| **You do** | Give real bugs from your own projects. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | 7 of 10 bugs fixed, and all tests green. |
| **Must be ready first** | [Phase 4: Choose the voice and coder, and test all together](phase-04-choose-the-voice-and-coder-and-test-all-together.md), [Phase 22: Work with real projects](phase-22-work-with-real-projects.md) |
| **Stays safe because** | It must pass tests, not just say so |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 23.1 Find the right files

**Argus finds the files that matter for the problem.**

- **Build:** Finds the files that matter
- **Test it alone with:** Questions with known answers
- **Finished when:** Right file in the first 5, 9 of 10
- **Make it better later:** Search by meaning

### 23.2 Make small changes

**It changes only the lines it must.**

- **Build:** Small exact edits instead of whole files
- **Test it alone with:** Edits with a known result
- **Finished when:** 0 damaged files
- **Make it better later:** Handle very large files

### 23.3 Test in a closed room

**Code runs where it can't harm your Mac.**

- **Build:** Project folder only, no network by default
- **Test it alone with:** Hostile project that tries to escape
- **Finished when:** 0 escapes
- **Make it better later:** Ask per project for network use

### 23.4 Repair 30 real bugs

**We count how many it really fixes.**

- **Build:** 30 real bugs in three languages
- **Test it alone with:** Hidden tests
- **Finished when:** 7 of 10 fixed, 0 false "done"
- **Make it better later:** Study each failure, fix the top cause

## This phase is finished when

7 of 10 real bugs fixed.

## If it fails

Limit it to small fixes and offer cloud AI later.

---

[← Phase 22](phase-22-work-with-real-projects.md) · [Phase 24 →](phase-24-expert-guides.md)
