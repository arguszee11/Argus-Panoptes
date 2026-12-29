# Phase 11: Hey Argus and your voice

Part 3 of 8: Voice and dictation · Phase 11 of 30 · Status: **not started**

**"Hey Argus" works well, and Argus knows your voice.**

**Why?** The prototype woke by mistake 3 times in 2 minutes. That destroys trust.

**Example:** The TV says something like "Hey Argus". Nothing happens.

---

| | |
|---|---|
| **You do** | Collect voices of at least 20 people, with their permission. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | A 20-hour test with at most 20 mistakes. |
| **Must be ready first** | [Phase 6: Ears, keys and the small bar](phase-06-ears-keys-and-the-small-bar.md) |
| **Stays safe because** | Sound before the wake word is never kept |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 11.1 Collect voices

**We record at least 20 people, so Argus knows how "Hey Argus" can sound.**

- **Build:** Consented voices, languages, rooms and near words
- **Test it alone with:** Split by speaker, never by clip
- **Finished when:** At least 20 speakers
- **Make it better later:** More accents and children

### 11.2 Teach the wake words

**Argus learns to react to "Hey Argus", and to nothing else.**

- **Build:** Own "Hey Argus" model
- **Test it alone with:** 20 hours of recorded normal life
- **Finished when:** 19 of 20 calls, at most 1 false wake an hour
- **Make it better later:** Retrain on the false wakes

### 11.3 Know your voice

**You speak for 30 seconds once. After that Argus knows you.**

- **Build:** On-device voice profile, 30-second setup
- **Test it alone with:** 5 other people, 20 tries each
- **Finished when:** Others rejected 95 of 100
- **Make it better later:** Refresh the profile with permission

### 11.4 Use little battery

**Listening all day must hardly use the battery.**

- **Build:** Low-power path in silence
- **Test it alone with:** 24-hour run
- **Finished when:** Under 3% of one core
- **Make it better later:** Skip models when the room is silent

## This phase is finished when

At most 1 false wake an hour, over 20 hours.

## If it fails

Train it with more voices and test again. There is no key to use instead.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Profile | Saved information about you or your Mac. |
| Clip | A short recording. |

---

[← Phase 10](phase-10-dictation-in-tamil-and-hindi.md) · [Phase 12 →](phase-12-a-natural-conversation.md)
