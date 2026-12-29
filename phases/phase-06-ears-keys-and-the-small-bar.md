# Phase 6: Ears, keys and the small bar

Part 2 of 8: Platform · Phase 6 of 30 · Status: **not started**

**We build the small Mac program that hears, notices keys and shows the bar.**

**Why?** The prototype's voice squeaked while the microphone was open. This part must fix that.

**Example:** Argus speaks while you speak, and both are clear.

---

| | |
|---|---|
| **You do** | Allow the microphone and typing. Listen for any squeak. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | The small bar at the bottom of the screen that reacts to your keys and voice. |
| **Must be ready first** | [Phase 5: Start the real project](phase-05-start-the-real-project.md) |
| **Stays safe because** | Asks for each permission only when needed |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 6.1 Start with the Mac

**Argus starts quietly and asks for permissions, one at a time.**

- **Build:** Background helper that starts at login and asks for permissions
- **Test it alone with:** Clean account, each permission refused in turn
- **Finished when:** Correct message for every refusal
- **Make it better later:** Fewer steps in System Settings

### 6.2 Sound without squeak

**Argus can speak and listen at the same time, without noise.**

- **Build:** Capture and playback with Apple's echo cancellation
- **Test it alone with:** Play speech while recording for 10 minutes
- **Finished when:** No squeak, Argus's own voice not transcribed
- **Make it better later:** Tune for AirPods and headsets

### 6.3 Notice the keys

**Argus sees when you press and let go of fn + Control, for dictation.**

- **Build:** Fn + Control, held or tapped
- **Test it alone with:** 500 scripted presses
- **Finished when:** Every press and release seen
- **Make it better later:** Let people choose other keys

### 6.4 Show the small bar

**The bar shows what Argus is doing: listening, working or finished.**

- **Build:** Native small window on top with one view per state
- **Test it alone with:** A fake engine sends every state
- **Finished when:** Correct on every desktop and in full screen
- **Make it better later:** Design review with 5 people

## This phase is finished when

10 minutes of sound in and out, no squeak.

## If it fails

Try Apple's other sound method before going on.

## Words used here

| Word | Meaning |
|---|---|
| Engine | The center of Argus. It follows a request from start to finish. |
| Helper | The small Mac program that hears you, sees the keys and types. |

---

[← Phase 5](phase-05-start-the-real-project.md) · [Phase 7 →](phase-07-the-center-of-argus.md)
