# Phase 17: When things go wrong

Part 4 of 8: Mac control · Phase 17 of 30 · Status: **not started**

**We break Argus on purpose, and make it recover.**

**Why?** Real life has empty batteries, bad Wi-Fi and full disks.

**Example:** The Mac turns off while 23 files are moving. Later Argus says "I moved 9. Continue?"

---

| | |
|---|---|
| **You do** | Pull cables, close the lid, switch off Wi-Fi. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | Argus always says what happened, and never does a step twice. |
| **Must be ready first** | [Phase 6: Ears, keys and the small bar](phase-06-ears-keys-and-the-small-bar.md), [Phase 8: Install and update](phase-08-install-and-update.md), [Phase 14: Safety check and undo](phase-14-safety-check-and-undo.md) |
| **Stays safe because** | Never repeats an unconfirmed step |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 17.1 Break it on purpose

**A tool that switches off the microphone, internet or power whenever we want.**

- **Build:** A switch for every fault in the plan
- **Test it alone with:** Each fault alone
- **Finished when:** Every fault can be triggered
- **Make it better later:** Combine two faults

### 17.2 Continue safely

**After a crash, Argus says what was done and asks how to go on.**

- **Build:** Resume or stop after sleep, crash and power loss
- **Test it alone with:** Each fault during a file move
- **Finished when:** 0 repeated and 0 lost actions
- **Make it better later:** Shorter recovery

### 17.3 Work with less

**No internet or no microphone? Everything else still works.**

- **Build:** Behaviour without mic, model, network or permission
- **Test it alone with:** Remove each one
- **Finished when:** The remaining functions still work
- **Make it better later:** Clearer status

### 17.4 Run for three days

**Argus works for three days without a crash.**

- **Build:** Three days of scripted use
- **Test it alone with:** Unattended test Mac
- **Finished when:** No crash, memory stable within 5%
- **Make it better later:** Raise to seven days

## This phase is finished when

Every row tested and passed.

## If it fails

Fix that row before testers get Argus.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |

---

[← Phase 16](phase-16-25-more-tasks-inside-apps.md) · [Phase 18 →](phase-18-the-first-five-minutes.md)
