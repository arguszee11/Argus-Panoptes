# Phase 3: Choose the ears

Part 1 of 8: Prove the models · Phase 3 of 30 · Status: **not started**

**We test which models hear English, Tamil and Hindi best, and translate correctly.**

**Why?** Dictation in Tamil is one of the biggest reasons to use Argus. It must work with real speech.

**Example:** "Naalaikku 5 manikku meeting" must become "The meeting is tomorrow at 5", never "at 9".

---

| | |
|---|---|
| **You do** | Record sentences. Find a person who speaks Hindi as their first language. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | A list: what was said, what each model heard, and which one won. |
| **Must be ready first** | [Phase 1: Agree and learn the parts](phase-01-agree-and-learn-the-parts.md) |
| **Stays safe because** | Recordings only with permission, never uploaded |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 3.1 Record real voices

**We record people speaking English, Tamil and Hindi, with their permission.**

- **Build:** English, Tamil, Hindi and mixed speech, with consent
- **Test it alone with:** Second listener checks each transcript
- **Finished when:** At least 50 clips per language
- **Make it better later:** Add noisy rooms and more speakers

### 3.2 Test English

**Two models listen to the same English recordings. We count the mistakes.**

- **Build:** Cohere Nano against Parakeet, with a list of app names
- **Test it alone with:** Recorded clips only
- **Finished when:** 19 of 20 commands right
- **Make it better later:** Extend the name list from real errors

### 3.3 Test Tamil and Hindi

**The same test for Tamil and Hindi. Native speakers judge it.**

- **Build:** Indic-Transcribe-flex against SraVaani
- **Test it alone with:** Recorded clips only
- **Finished when:** 9 of 10 usable, judged by native speakers
- **Make it better later:** Keep the one with the open licence if close

### 3.4 Test translation

**We check that the English says the same thing, with the same names and numbers.**

- **Build:** IndicTrans2 with protected names and numbers
- **Test it alone with:** Written sentences, no audio
- **Finished when:** 0 changed names, numbers or dates
- **Make it better later:** Grow the protected-word rules

## This phase is finished when

9 of 10 messages usable, 0 changed numbers.

## If it fails

Release English first, and add the weak language later.

## Words used here

| Word | Meaning |
|---|---|
| Model | A trained AI file. Each one is good at one kind of job. |
| Licence | The rules for using someone else's work. |
| Consent | A clear yes from you. |
| Transcript | The text of what you said. |
| Clip | A short recording. |

---

[← Phase 2](phase-02-choose-the-brain.md) · [Phase 4 →](phase-04-choose-the-voice-and-coder-and-test-all-together.md)
