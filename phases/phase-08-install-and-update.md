# Phase 8: Install and update

Part 2 of 8: Platform · Phase 8 of 30 · Status: **not started**

**We make Argus a normal app that installs and updates itself.**

**Why?** Nobody uses an app that shows a security warning when it opens.

**Example:** You send a link to a friend. They open Argus without your help.

---

| | |
|---|---|
| **You do** | Create an Apple developer account ($99 a year). |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | Argus opens on a clean Mac with no warning, and goes back alone after a bad update. |
| **Must be ready first** | [Phase 6: Ears, keys and the small bar](phase-06-ears-keys-and-the-small-bar.md), [Phase 7: The center of Argus](phase-07-the-center-of-argus.md) |
| **Stays safe because** | Only signed files are accepted |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 8.1 Open without a warning

**Apple checks Argus, so the Mac trusts it.**

- **Build:** Developer ID signing and Apple's check
- **Test it alone with:** Clean Mac, downloaded from the web
- **Finished when:** Opens with no security warning
- **Make it better later:** Smaller download

### 8.2 Download the models

**The download shows its size and continues if the internet stops.**

- **Build:** Resumable download with size shown and hash check
- **Test it alone with:** Cut the connection, damage a file
- **Finished when:** Bad files are never loaded
- **Make it better later:** Mirror server, smaller packs

### 8.3 Update itself

**New versions arrive quietly. Your settings stay.**

- **Build:** Background download, install on restart
- **Test it alone with:** Two fake versions
- **Finished when:** Settings and history survive
- **Make it better later:** Release to 5% of people first

### 8.4 Go back if it breaks

**If a new version doesn't start, the old one comes back alone.**

- **Build:** Keeps the last working version
- **Test it alone with:** Publish a version that can't start
- **Finished when:** Returns alone after 2 failed starts
- **Make it better later:** Automatic stop when failures rise

## This phase is finished when

A clean Mac shows no warning. A bad update goes back.

## If it fails

Don't give it to anyone until this works.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Hash | A fingerprint of a file. It shows if the file was changed or damaged. |

---

[← Phase 7](phase-07-the-center-of-argus.md) · [Phase 9 →](phase-09-dictation-in-english.md)
