# Phase 21: Fix, then decide

Part 5 of 8: First release · Phase 21 of 30 · Status: **not started**

**We fix the ten biggest problems and decide: go on, change, or stop.**

**Why?** It is easy to add features. It is harder, and better, to fix what hurts.

**Example:** Six of ten testers say "it starts too late". We fix that first.

---

| | |
|---|---|
| **You do** | You decide what happens next. This is the most important decision in the plan. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | The same testers say "now it's better", and you have a written decision. |
| **Must be ready first** | [Phase 20: First release to real people](phase-20-first-release-to-real-people.md) |
| **Stays safe because** | No new features during this phase |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 21.1 Fix the ten problems

**One after the other, each with a test.**

- **Build:** Fix the first ten findings
- **Test it alone with:** A failing test for each problem first
- **Finished when:** All ten tests pass
- **Make it better later:** Next ten, if they matter

### 21.2 Ask the same people

**Did it really get better for them?**

- **Build:** The same testers try the fixes
- **Test it alone with:** Compare before and after
- **Finished when:** 8 of 10 confirmed fixed
- **Make it better later:** New testers find new problems

### 21.3 Make it faster

**We find the slowest step and speed it up.**

- **Build:** Remove the slowest step in each pipeline
- **Test it alone with:** Replay of real timing data
- **Finished when:** Every budget in the plan met
- **Make it better later:** Lower the budgets

### 21.4 Your decision

**Go on, change direction, or stop.**

- **Build:** Continue, change direction or stop
- **Test it alone with:** Use, trust and effort reviewed together
- **Finished when:** Written decision by the founder
- **Make it better later:** Update the order of phases 22 to 30

## This phase is finished when

Testers say the main problem is gone.

## If it fails

Change the product before building more.

---

[← Phase 20](phase-20-first-release-to-real-people.md) · [Phase 22 →](phase-22-work-with-real-projects.md)
