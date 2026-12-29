# Argus: the AI models

Dec 28, 2026 · Draft. **These are the models we test first, not final choices.** None of the new ones has run on your Mac yet.

**What is a model?** A file with trained AI inside. Each one is good at one kind of job, so Argus uses several, like a kitchen uses several tools.

**How to read this file:** for each job you see where it is used, our first choice and why, the alternate, and when we would switch.

---

## All jobs on one page

| # | Job | First choice | Alternate | Size | Where it is used |
|---|---|---|---|---|---|
| 1 | Hear "Hey Argus" | Our own small model | None. We train it again | Very small | Voice |
| 2 | Know your voice | CAM++ | ECAPA | Very small | Voice |
| 3 | Understand spoken English | Cohere Nano | Parakeet v2 | about 0.5–0.9 GB | Voice, dictation |
| 4 | Understand spoken Tamil and Hindi | Indic-Transcribe-flex | SraVaani 1.5 | about 1.3 GB | Voice, dictation |
| 5 | Translate | IndicTrans2 | Indic-Translate | about 0.25 GB | Voice, dictation, replies |
| 6 | **The brain**: understand, plan, better wording | Qwen3.5-4B | Qwen3-4B (used today) | 3.0 GB | Everywhere |
| 7 | Code and long texts | Qwen3.5-9B | MiMo 9B for code, Gemma 4 E4B for texts | 6.0 GB | Chat |
| 8 | Speak | Phonon 31M | Kokoro (used today) | 0.06 GB | Voice |
| 9 | Read the screen | Apple's own tools, then the brain | GUI-Owl 4B | No extra download | Voice, Chat, later |
| 10 | Find files by meaning | EmbeddingGemma 2 | Harrier 0.6B | 0.3 GB | Chat, later |
| 11 | Very big jobs | Cloud AI, not chosen yet | Stay on the Mac and do less | Cloud | Chat, only after your yes |

**First download:** about 5.4 to 6 GB. The coding model adds 6 GB, only for people who want it.

---

## 1. Hear "Hey Argus"

- **Job:** notice the words "Hey Argus" and nothing else.
- **First choice:** our own small model. **Why:** nobody sells one for this name, and we already built one that heard 19 of 19 calls.
- **Problem:** it woke by mistake 3 times in 2 minutes. It needs more training voices.
- **Alternate:** none. Voice starts only with "Hey Argus", never with a key (founder, Dec 29, 2026). So this model must be good enough.
- **If it still wakes by mistake more than once an hour:** we train it with more voices and test again. Suggested: Hey Argus is not released until it passes.
- A second tiny model, **Silero**, notices when someone is speaking at all. It worked well, so we keep it.

## 2. Know your voice

- **Job:** check that it is you speaking, not the TV.
- **First choice:** CAM++. **Alternate:** ECAPA.
- **Why test both:** they do the same job. We must still check whether we may sell a product with CAM++. ECAPA allows it.
- **We switch if:** CAM++ is not allowed, or ECAPA tells voices apart better.

## 3. Understand spoken English

- **Job:** turn English speech into text.
- **First choice:** Cohere Transcribe 2.0 Nano. **Why:** fewer mistakes in an independent test (5.8% wrong words, Parakeet 6.9%), also with Indian English (2.9% and 3.9%).
- **Alternate:** Parakeet v2, used today. **Its advantage:** we can give it a list of names, such as "Xcode" or "Slack".
- **We switch if:** Nano gets app names wrong. For commands, names matter most.

## 4. Understand spoken Tamil and Hindi

- **Job:** turn Tamil or Hindi speech into text.
- **First choice:** Indic-Transcribe-flex. **Why:** clearly the best on real phone calls: 9.9% wrong words in Tamil, 4.0% in Hindi.
- **Problem:** its licence has special rules. We must show its name, and "AI companion products" are banned. **A lawyer must check this.**
- **Alternate:** SraVaani 1.5. **Its advantage:** a simple, free licence. An older test shows more mistakes: 15.4% in Tamil, 7.4% in Hindi.
- **We switch if:** the lawyer says no, or SraVaani is almost as good in our test.
- **Not known yet:** how well either one hears Tamil mixed with English. We test this with real recordings.

## 5. Translate

- **Job:** Tamil or Hindi to English, and Argus's answers back into your language.
- **First choice:** IndicTrans2. **Why:** very good on clean text, small, and a simple, free licence.
- **Alternate:** Indic-Translate. Almost equal, but it has the same special licence as number 4.
- **We switch if:** IndicTrans2 is weak with mixed Tamil and English.
- **Safety:** our code compares names and numbers before and after. If they differ, the translation is not used.

## 6. The brain

- **Job:** the most important one. It understands every request, makes the plan and improves your dictated text.
- **First choice:** Qwen3.5-4B. **Why:** it is better than others of its size at choosing the right action and at jobs with several steps.
- **Problem:** it sometimes invents actions that don't exist. So our code only accepts actions from our own list.
- **Alternate:** Qwen3-4B, used today. Together with our own rules, it scored 95 of 100.
- **For Macs with 8 GB:** a smaller brain, Qwen3.5-2B or MiniCPM5-2B. It makes more mistakes.
- **We switch if:** the new one doesn't clearly beat today's model on 100 new sentences.

## 7. Code and long texts

- **Job:** fix bugs, build small apps, write long texts.
- **First choice:** Qwen3.5-9B. **Why:** well tested by others, and one model can do both jobs.
- **Problem:** it needs almost all the memory we allow. The brain must close before it opens.
- **Alternate for code:** MiMo 9B. Its makers say it is slightly better. **Alternate for texts:** Gemma 4 E4B, which is smaller.
- **We switch if:** the alternate clearly wins on real bugs or in a blind reading test.
- **On 8 GB Macs:** not possible. Argus suggests cloud AI.

## 8. Speak

- **Job:** Argus's English voice.
- **First choice:** Phonon 31M. **Why:** listeners like it a little more, and it is tiny and fast.
- **Problem:** only this one version may be used in a product we sell.
- **Alternate:** Kokoro, used today. **Its advantage:** it has been used longer and makes slightly fewer mistakes. We must use it with different helper software, because of the licence.
- **We switch if:** Phonon says names wrong. If both fail, the Mac's own voice speaks.

## 9. Read the screen (after the first release)

- **Job:** see what is in a window.
- **First choice:** Apple's own tools. **Why:** free, fast and already on the Mac. If they are not enough, the brain looks at the picture.
- **Problem:** Apple's text reading doesn't know Tamil or Hindi.
- **Alternate:** GUI-Owl 4B, made for finding buttons.
- **We switch if:** fewer than 9 of 10 buttons are found.

## 10. Find files by meaning (after the first release)

- **Job:** "find the contract about the shop" also when the file has another name.
- **First choice:** EmbeddingGemma 2. **Why:** much better at finding Tamil and Hindi files with an English question.
- **Alternate:** Harrier 0.6B.
- **We switch if:** the right file is not in the first 5 results, 9 times out of 10.

## 11. Cloud AI, for very big jobs

- **Job:** whole apps and hard bugs. Your Mac is too small for these.
- **Used only when:** you saw the price and clicked yes.
- **Possible companies:** OpenAI, Anthropic, maybe Google Gemini (founder, Dec 29, 2026). **None is chosen yet.** We compare them with the same test jobs: quality, price, and how long they keep the data.
- **Alternate:** stay on the Mac with a smaller result.

**Prices we have so far.** Only Anthropic was checked. OpenAI and Google still need the same check.

| Model | For | Price for 1 million tokens (in / out) |
|---|---|---|
| Anthropic Haiku 5.5 | Small, quick parts | $0.10 / $0.50 |
| Anthropic Sonnet 5.6 | Most building work | $2 / $10 |
| Anthropic Opus 5.6 | The hardest parts | $4 / $20 |

*A token is a piece of a word. 1 million tokens are roughly 700,000 English words. Haiku costs more for very long requests.*

- **Good to know:** with Opus 5.6, Anthropic keeps the data for 30 days. Each company has its own rules, and Argus must tell the user.

---

## How Argus chooses

| You ask for | Argus uses |
|---|---|
| A command or a short question | The brain |
| A small fix or a small app | The coding model |
| A whole app or a hard bug | Suggests cloud AI, with the price |
| Something the Mac tried and failed | Offers cloud AI, with the price |

You can always choose yourself.

## Memory: why models take turns

A Mac with 16 GB also needs memory for your other apps. So Argus may use **at most 8 GB**, and each model closes when it is not needed.

| Situation | Needs about | OK? |
|---|---|---|
| English voice command | 5.2 GB | Yes |
| Tamil or Hindi command | 5.8 GB, plus translation | Probably |
| Coding | 6.9 GB | Just enough |
| Brain and coding model together | 10 GB | **Never** |

These are calculated from other people's tests. We measure them on your Mac in phase 4.

## Decisions we need

1. **A lawyer's answer** about the Tamil and Hindi model (number 4). If you want to avoid the risk now, choose SraVaani and IndicTrans2.
2. **A real Mac with 8 GB** for testing.
3. **A person who speaks Hindi** as their first language.

*Sources: `~/ARGUS 1.1/reports/Argus local model verification.md`. How we test: `~/ARGUS 1.1/TEST_PLAN.md`. The first draft of this file, with all prototype measurements, is in `~/ARGUS 1.1/old/MODELS_first_draft.md`.*
