# PRD 06 — Phase 5: Chasing, Dashboard and Tax Records

**Goal:** for brands that didn't pre-pay, the app chases the invoice on a schedule the creator approves, escalates politely and then firmly, and builds a complaint pack if needed. The creator sees all their money in one dashboard and has tax records ready at year end.

---

## 1. User stories

| ID | As a creator, I want to… | So that… |
| --- | --- | --- |
| US-5.1 | have reminders drafted and scheduled for unpaid invoices | I stop chasing by hand |
| US-5.2 | approve each reminder (or approve the whole schedule once) | nothing goes out I didn't agree to |
| US-5.3 | escalate with a firm notice that mentions my legal protections | late payers take it seriously |
| US-5.4 | export a complaint pack | filing a complaint is quick |
| US-5.5 | see earned, in escrow, owed and overdue at a glance | I know where I stand |
| US-5.6 | keep each brand's W-9/1099 info and yearly totals | tax time is easy |
| US-5.7 | export everything as CSV for my accountant | I don't retype it |

## 2. Scope

**In:** reminder schedule, AI-drafted reminders from templates, approval modes, escalation notice, complaint pack (PDF/ZIP), dashboard, tax records per brand per year, CSV export, quarterly reminder to set money aside (generic, not advice).

**Out:** filing complaints for the creator, debt collection, tax filing, bookkeeping beyond deals.

## 3. Functional requirements

### Reminders
- **FR-5.1** For each `invoiced` deal, create a default schedule relative to the due date: **D-3** friendly heads-up, **D+1** polite reminder, **D+7** firm reminder, **D+14** final notice, **D+30** escalation notice. Creator can edit or turn off steps per deal and set defaults in Settings.
- **FR-5.2** Two approval modes: **Ask me each time** (default) — creator gets a notification with the draft and taps Send; **Auto-send this schedule** — creator approves the whole schedule once per deal.
- **FR-5.3** Prompt `reminder_draft_v1` fills a fixed template per step with deal facts (invoice number, amount, due date, days late, deliverables delivered with links). AI may adjust tone only; facts come from the database and are checked in the output (amounts, dates, invoice numbers must match).
- **FR-5.4** Reminders stop automatically when payment is recorded (webhook or creator marks "Paid outside the app"). A reminder must never be sent after payment is recorded (check right before sending).
- **FR-5.5** Statuses: `invoiced → overdue` (day after due date) `→ escalated` (when D+30 notice is sent) `→ paid`.
- **FR-5.6** Each sent email is logged in `reminders` and `deal_events` with the exact body sent.

### Escalation and complaint pack
- **FR-5.7** The D+30 notice may say the creator **may** have rights under the NYC Freelance Isn't Free Act and the New York State Freelance Isn't Free Act (e.g. payment due by the agreed date or within 30 days of completing the work; possible double damages). Wording stays "may" and the feature stays behind a setting until a lawyer confirms influencer brand deals are covered. Keep the legal copy in one reviewed file.
- **FR-5.8** Complaint pack: one ZIP with a cover summary (parties, amounts, dates, days late), the contract or agreement, the invoice, delivery proof links/screens, and the full reminder history. Include links to the NYC Department of Consumer and Worker Protection complaint page and the NY Attorney General page (verify URLs before launch).

### Dashboard
- **FR-5.9** Top cards: **Earned this year** (released + paid), **In escrow**, **Owed** (invoiced, not due), **Overdue**. Each card opens the list of deals behind it. All totals computed from the same queries the lists use (they must always match).
- **FR-5.10** Chart: monthly earnings for the last 12 months; a list of the next 5 deliverables due.
- **FR-5.11** "Average days to get paid" for invoice-mode deals vs "0 days late" for escrow deals (the product's core proof point).

### Tax records
- **FR-5.12** Per brand per year: total paid, number of deals, whether a 1099 is expected (configurable threshold; check current IRS rules each year — do not hard-code), uploaded W-9 or brand tax details.
- **FR-5.13** CSV export of all deals and payments for a chosen year (date, brand, deal, gross, platform fee, net, payment method).
- **FR-5.14** Quarterly reminder (Jan, Apr, Jun, Sep) to check estimated taxes with an accountant. Generic text, no amounts or advice.

## 4. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC-5.1 | Given an invoice due on day X in "Ask me" mode, when day X+1 arrives, then the creator gets the D+1 draft and nothing is sent until they tap Send. |
| AC-5.2 | Given "Auto-send" mode, when D+7 arrives, then the reminder sends and is logged with its exact body. |
| AC-5.3 | Given a payment recorded on D+5, then the D+7 and later reminders never send. |
| AC-5.4 | Given a reminder draft whose amount differs from the invoice, then it is blocked and regenerated or the template is used. |
| AC-5.5 | Given the legal-wording setting is off, then the D+30 notice has no legal references. |
| AC-5.6 | Given an overdue deal, when "Complaint pack" is tapped, then a ZIP downloads containing the cover summary, invoice, contract (if any), delivery proof and reminder log. |
| AC-5.7 | Dashboard card totals equal the sum of the deals in each card's list, for fixture creator data. |
| AC-5.8 | Given a year with 3 brands, then the CSV export has one row per payment and totals match the dashboard. |
| AC-5.9 | Time zones: a reminder scheduled for D+1 sends on the creator's local D+1 morning (9am local), not UTC. |

## 5. Tests to write

**Unit**
- Schedule builder (default, edited, turned-off steps, due date on a weekend).
- Pre-send guard (paid → never send).
- Fact checker for reminder text.
- Dashboard aggregations (each card) against fixture data.
- CSV writer (commas and quotes in brand names, cents formatting).

**AI eval**
- 10 reminder cases across steps and tones. Pass bar: 10/10 correct facts, 10/10 no legal claims when the setting is off, ≥ 9/10 tone match.

**End-to-end**
- E2E-5.1 Invoice → time-travel through D-3, D+1, D+7 → payment arrives → later steps cancelled.
- E2E-5.2 Overdue → escalate → complaint pack downloads.
- E2E-5.3 Dashboard numbers match after a mix of escrow and invoice deals.

**Edge cases**
- Brand email bounces (show warning, pause schedule), creator changes due date mid-schedule (rebuild schedule), partial payment marked outside the app (v1: not supported — must mark full or none), daylight-saving change between steps.

**Regression**
- Phase 0–4 suites green.

## 6. Done when

- [ ] Reminder pre-send guard proven by tests.
- [ ] Legal wording reviewed (or setting left off) and recorded in `TESTING-LOG.md`.
- [ ] Dashboard totals reconcile with lists and CSV.
- [ ] All phases' regression suites green — this is the pilot release.
