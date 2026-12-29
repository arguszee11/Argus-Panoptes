# Phase 25: Accounts and money

Part 7 of 8: Cloud and business · Phase 25 of 30 · Status: **not started**

**We build accounts, the balance and spending limits.**

**Why?** Money must be exact, always. One wrong bill and people leave.

**Example:** Someone adds $5 and sets a limit of $3 a day. Argus never goes above it.

---

| | |
|---|---|
| **You do** | Choose the sign-in service, the hosting and the payment company with me. |
| **Claude does** | Shows you a plan for each stage, builds it after your yes, tests it and shows you the result |
| **You will see** | Your account page: balance, limit and every cost. |
| **Must be ready first** | [Phase 21: Fix, then decide](phase-21-fix-then-decide.md) |
| **Stays safe because** | Stores no words. Local Argus works without it |

## The four stages

We do them one at a time. Each one has its own test, so we can repair or improve it without touching the others. The bold line is all you need. The small list is for building it.

### 25.1 Sign in and out

**Only needed for cloud AI. You can delete your account.**

- **Build:** Sign-in, sessions, devices, deletion
- **Test it alone with:** Stolen and expired sessions
- **Finished when:** 0 access after sign-out
- **Make it better later:** Passkeys

### 25.2 Count every cent

**Every cost is written down and can't be changed later.**

- **Build:** Every charge as an entry that can't be edited
- **Test it alone with:** 1 million random entries
- **Finished when:** Totals match to the cent
- **Make it better later:** Clear statement for people

### 25.3 Limits

**Argus stops at the limit you set.**

- **Build:** Per person, per job, per day
- **Test it alone with:** Many jobs at the same moment
- **Finished when:** Limit never passed
- **Make it better later:** Warn at 80%

### 25.4 Be ready for problems

**We practise what to do if something is lost or stolen.**

- **Build:** Monitoring, backups, key change
- **Test it alone with:** Restore and key-change drill
- **Finished when:** Restored under 1 hour, key changed under 15 minutes
- **Make it better later:** Practise every 3 months

## This phase is finished when

Every cent matches in a month of test use.

## If it fails

No cloud for users until the numbers match.

---

[← Phase 24](phase-24-expert-guides.md) · [Phase 26 →](phase-26-cloud-ai-for-big-jobs.md)
