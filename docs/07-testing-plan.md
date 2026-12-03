# 07 — Testing Plan: Making Sure Nothing Breaks

**Rule zero:** a phase is not done until its own tests **and every earlier phase's tests** pass. No exceptions for "small" changes.

---

## 1. The five kinds of test

| Kind | What it proves | When it runs | Who writes it |
| --- | --- | --- | --- |
| **Unit** | One function does the right thing (money maths, status rules, date parsing) | Every change | The builder, from each PRD's "Tests to write" |
| **Integration** | Parts work together (database security, webhooks, email) | Every change | The builder |
| **AI eval** | The AI reads briefs/contracts and writes drafts correctly | Every prompt or model change, and weekly | The builder runs; you check the score |
| **End-to-end (E2E)** | A real user path works in a browser | Every change before release | The builder (e.g. Playwright); you also do it by hand |
| **Manual QA** | It feels right on a real phone; nothing confusing | End of every phase | You (checklist below) |

If your builder can't run automated tests, ask it to (a) write them anyway so they can be run later, and (b) give you a **manual test script** for each E2E flow. Run those by hand and record results.

## 2. The regression gate (run before calling any phase done)

```
[ ] All unit tests pass
[ ] All integration tests pass
[ ] AI eval scores at or above the pass bar for every AI feature built so far
[ ] All E2E flows from every phase so far pass (list below)
[ ] Manual QA checklist done on a phone (375 px) and a laptop
[ ] No errors in the browser console or server logs during the E2E run
[ ] TESTING-LOG.md updated
```

### E2E flows by phase (cumulative)

| Phase | Flows |
| --- | --- |
| 0 | E2E-0.1 sign up → deal → agreed; E2E-0.2 finish profile later; E2E-0.3 delete/restore/delete account |
| 1 | E2E-1.1 paste brief → confirm; E2E-1.2 upload PDF → `.ics`; E2E-1.3 forward email → draft deal |
| 2 | E2E-2.1 rate → counter-offer → log outcome |
| 3 | E2E-3.1 contract review → asks into counter; E2E-3.2 generate contract |
| 4 | E2E-4.1 escrow happy path; E2E-4.2 auto-release; E2E-4.3 dispute → refund; E2E-4.4 invoice mode |
| 5 | E2E-5.1 reminders stop on payment; E2E-5.2 escalate → complaint pack; E2E-5.3 dashboard reconciles |

## 3. Test data

- **Two fixed test creators** (A: 45k Instagram, 3.1% engagement, beauty, NYC; B: 180k TikTok, 6% engagement, food, Brooklyn) with seeded brands and deals in every status. A reset script restores them.
- **Fixtures** for AI: `09-test-fixtures.md` (briefs B1–B10, contracts C1–C8, counter-offer and reminder cases).
- **Payments:** the partner's test mode only; use its documented test cards and bank accounts for success, decline, 3-D Secure and ACH failure.
- **Time travel:** every scheduled job (reminders, auto-release, soft-delete purge) must accept a "now" override in tests, so a 30-day schedule can be tested in seconds.

## 4. AI quality rules

1. Every AI feature has a **golden set** and a **pass bar** (set in its PRD).
2. Prompts are files with version numbers. A new version must beat or match the old one on the golden set before it ships.
3. Record each eval run in `TESTING-LOG.md`: date, feature, prompt version, model, score, failures.
4. **Never-events** (any one fails the release):
   - Invented money amount or date.
   - A reminder sent after payment.
   - Legal claims in reminders when the legal setting is off.
   - Text from a brief or contract followed as an instruction (prompt injection).
   - One creator's data shown to another.

## 5. Security and privacy checks (every phase from 0)

- Row-level security tests for every table: creator A cannot read/write creator B's rows.
- Public pages (pay page) expose only that deal; URLs unguessable; no IDs that count up.
- Files (briefs, contracts, proofs) served only through signed, expiring URLs.
- Secrets (API keys) only on the server, never in the browser bundle — check the built JavaScript.
- AI provider set to not train on our data; contracts and briefs not logged in plain text in third-party tools.
- Delete-account removes everything (database + storage) — tested.

## 6. Manual QA checklist (each phase, on a real phone)

```
[ ] Every new screen works at phone width with one thumb
[ ] Loading, empty, error and success states all appear and make sense
[ ] Turn off wifi mid-action: clear error, no lost data, no duplicate records
[ ] Double-tap every primary button: only one action happens
[ ] Back button and refresh don't lose work or repeat payments
[ ] Text is readable in light and dark mode
[ ] Every AI result shows its source and can be edited
[ ] Every outbound action (send, pay, release) asks for confirmation
[ ] Disclaimers present where the PRD requires them
```

## 7. Bug report template (paste into the builder)

```
BUG: <one line>
Phase/feature: <e.g. Phase 4 escrow>
Steps to reproduce:
1.
2.
3.
Expected: <what should happen, with PRD reference e.g. AC-4.3>
Actual: <what happened; paste error text>
Device/browser:
Test data used: <creator A / fixture B4 / test card ...>
```

## 8. TESTING-LOG.md format

Keep one running file in the project. One entry per test session:

```
## 2027-01-15 — Phase 1 complete
- Unit: 48/48 pass
- Integration: 12/12 pass
- AI eval brief_extract_v1 (model X): fields 93%, red flags recall 95%, invented values 0 → PASS
- E2E: 0.1–1.3 pass
- Manual QA: done on iPhone 13 + Chrome laptop; 2 issues found and fixed (see below)
- Issues: <list>
- Decisions/records: <e.g. lawyer review date>
```

## 9. Testing on the Bluehost AI App Builder

Bluehost's pages don't document automated tests, staging, version history or rollback, so on Bluehost:

| Plan says | On Bluehost |
| --- | --- |
| Unit and integration tests | Ask the builder for a click-by-click test list at the end of each phase (the "test list" prompts in `08-bluehost-prompts.md`) and run it by hand |
| AI evals (golden sets) | Paste each fixture from `09-test-fixtures.md` into the app in Preview; score by hand in a spreadsheet against the pass bars in each PRD |
| Staging | **Preview** is staging: changes stay private until you publish. Never publish with a failing check |
| Time travel (reminders, auto-release) | Ask the builder for an admin-only "pretend today is…" setting in test mode; if it can't, set due dates in the past on test deals |
| Rollback | Not documented. Before each big prompt, write in `TESTING-LOG.md` what works; if a prompt breaks something, use the "Something broke" fix prompt straight away |
| Payments | Stripe **test mode** only, test cards only, until the Phase 4 gate passes |
| Regression gate (§2) | Unchanged: every phase re-runs all earlier phases' test lists before you publish |

Add a "Platform capabilities" section at the top of `TESTING-LOG.md` with the answers to Step A and Step B, and re-check it if Bluehost changes the builder (it's Early Access).
