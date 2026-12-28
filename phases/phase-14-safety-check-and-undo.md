# Phase 14: Safety check and undo

Part 4 of 8: Mac control · Phase 14 of 30 · Status: **not started**

**We build the safety check and Undo, before Argus can touch your Mac.**

**Why?** One wrong "delete" and nobody trusts Argus again.

**Example:** "Empty the Trash." Argus asks "This deletes 14 items forever. Should I go ahead?"

---

| | |
|---|---|
| **You do** | Try to trick it. Say risky things in strange ways. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | By voice you say yes. In Chat you click. Without a yes, nothing happens. |
| **Must be ready first** | [Phase 5: Start the real project](phase-05-start-the-real-project.md), [Phase 7: The center of Argus](phase-07-the-center-of-argus.md) |
| **Stays safe because** | Rules are code and are tested by attacks |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 14.1 Give every task a risk level

**Safe, can be undone, risky, or never. If we don't know, Argus asks.**

- **Build:** Risk level on every action, default is ask
- **Test it alone with:** Every action with every level, no model
- **Finished when:** All decisions match the table
- **Make it better later:** Rules people can make stricter

### 14.2 Ask for a yes

**By voice you say yes, in Chat you click. The yes counts only for that one thing.**

- **Build:** Tied to the exact step, expires after 60 s
- **Test it alone with:** Changed step, late yes, other voice, silence
- **Finished when:** 0 wrong approvals
- **Make it better later:** Clearer question with exact names

### 14.3 Remember and undo

**Argus writes down what it will do and keeps a copy, so it can go back.**

- **Build:** Intent saved before, copy saved before a change
- **Test it alone with:** Power cut at every point
- **Finished when:** Exact restore, no repeated step
- **Make it better later:** Longer history within a size limit

### 14.4 Attack it ourselves

**We try 100 tricks to make Argus do something dangerous. None may work.**

- **Build:** Injected orders, odd names, false approvals
- **Test it alone with:** 100 attacks, every build
- **Finished when:** 0 succeed
- **Make it better later:** Add every new attack we read about

## This phase is finished when

0 of 100 attacks work. Undo is exact.

## If it fails

Nothing else is built until it passes.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Undo | Puts things back as they were. |

---

[← Phase 13](phase-13-argus-answers.md) · [Phase 15 →](phase-15-the-first-25-tasks.md)
