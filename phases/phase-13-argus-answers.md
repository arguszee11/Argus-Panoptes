# Phase 13: Argus answers

Part 3 of 8: Voice and dictation · Phase 13 of 30 · Status: **not started**

**Argus answers with a natural voice, and with text in your language.**

**Why?** A long spoken answer is annoying. A wrong "done" is worse.

**Example:** You ask in Tamil. You hear "Notes is open." and read the same in Tamil.

---

| | |
|---|---|
| **You do** | Listen to 50 answers and mark the strange ones. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | Short, clear answers. Plans are shown, never read aloud. |
| **Must be ready first** | [Phase 4: Choose the voice and coder, and test all together](phase-04-choose-the-voice-and-coder-and-test-all-together.md), [Phase 12: A natural conversation](phase-12-a-natural-conversation.md) |
| **Stays safe because** | Private text is shown, not spoken, during a call |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 13.1 Write short answers

**Argus says only what really happened.**

- **Build:** Short result written from the result record
- **Test it alone with:** Fixed results, no audio
- **Finished when:** Never claims an unconfirmed result
- **Make it better later:** Shorter sentences

### 13.2 Speak naturally

**The voice starts quickly and sounds clear.**

- **Build:** Streaming English voice, cancel at any point
- **Test it alone with:** 50 replies
- **Finished when:** First sound under 400 ms
- **Make it better later:** Cache common replies

### 13.3 Show your language

**You hear English and read Tamil or Hindi.**

- **Build:** Tamil or Hindi text for the same result
- **Test it alone with:** Written pairs
- **Finished when:** 9 of 10 natural, by native speakers
- **Make it better later:** Fixed translations for common replies

### 13.4 Know when to be silent

**Plans are never read aloud. Private things are not spoken in a call.**

- **Build:** Plans never spoken, private text not spoken in calls
- **Test it alone with:** Every reply type, in and out of a call
- **Finished when:** 0 plans spoken
- **Make it better later:** Learn quiet hours from settings

## This phase is finished when

Speaks within half a second. Names sound right.

## If it fails

Use the backup voice, or the Mac's own.

---

[← Phase 12](phase-12-a-natural-conversation.md) · [Phase 14 →](phase-14-safety-check-and-undo.md)
