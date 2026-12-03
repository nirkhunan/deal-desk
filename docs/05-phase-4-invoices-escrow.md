# PRD 05 — Phase 4: Invoices and Pay-Up-Front Escrow

**Goal:** once a deal is agreed, the creator sends the brand one link. The brand pays up front; the money is held by the payments partner; it's released to the creator when the work is delivered. If the brand won't pre-pay, the same link becomes a normal invoice (and Phase 5 chases it).

**Rule:** we never hold money ourselves. All funds sit with a licensed payments partner (suggested: Stripe Connect, Express accounts, "separate charges and transfers").

**Before building:** confirm with the payments partner (and a lawyer) that (a) holding funds until delivery is allowed under their terms, (b) the maximum hold period, (c) which entity is merchant of record, (d) refund and dispute rules. Record the answers in `TESTING-LOG.md`. Adjust FR-4.9 to the confirmed hold limit.

---

## 1. User stories

| ID | As a… | I want to… | So that… |
| --- | --- | --- | --- |
| US-4.1 | creator | connect a payout account once | I can get paid |
| US-4.2 | creator | send one link that asks the brand to pay up front | I don't chase money later |
| US-4.3 | creator | fall back to a normal invoice when a brand won't pre-pay | I still get a proper invoice |
| US-4.4 | brand contact | pay by card or bank transfer without making an account | paying is easy |
| US-4.5 | brand contact | see that the money is held until the content is delivered | I'm comfortable paying first |
| US-4.6 | creator | mark work delivered with links/proof | money gets released |
| US-4.7 | brand contact | approve delivery or raise a problem | I'm protected too |
| US-4.8 | creator | see exactly where my money is (held, released, paid out) | no guessing |

## 2. Scope

**In:** payout onboarding, invoice generation (PDF + numbered), brand pay page, escrow payment, delivery marking, brand approval, auto-release, simple dispute hold, payouts, receipts, fees, refunds (full), webhooks, admin view.

**Out:** partial releases per deliverable (later), multi-currency, early-pay advances, international payouts.

## 3. Functional requirements

### Creator setup
- **FR-4.1** "Get paid" setup launches the partner's hosted onboarding (identity, bank). Store only the connected account ID and status. Block sending payment links until status is "payouts enabled".

### Invoice and link
- **FR-4.2** From an `agreed` deal, "Request payment" creates an invoice: sequential number per creator (e.g. `DD-2026-0007`), creator and brand details, deliverables, agreed fee, platform fee line (if brand pays it), due date, payment link, and the line "Payment is held securely until delivery is confirmed."
- **FR-4.3** Two modes chosen by the creator: **Escrow (pay up front)** — default; **Invoice (pay after delivery)** — due date default 30 days after delivery.
- **FR-4.4** The creator sends the link by copying it or by an email sent from the app (preview first; creator clicks Send). Deal moves to `awaiting_payment` (escrow) or `invoiced` (invoice).

### Brand pay page (no account)
- **FR-4.5** Public page at an unguessable URL. Shows creator name, brand, deliverables, amount, how escrow works in 3 steps, the release rule, and the dispute option. Pay by card or US bank transfer (ACH) via the partner's hosted checkout.
- **FR-4.6** After payment: confirmation page + emailed receipt to the brand contact; creator gets a notification "Paid into escrow — you can start". Deal moves to `paid_in_escrow`.

### Delivery and release
- **FR-4.7** Creator marks each deliverable delivered with a link (post URL) or upload. When all are delivered, deal moves to `delivered` and the brand gets an email: "Approve delivery or report a problem".
- **FR-4.8** Brand approves → funds transferred to the creator's connected account → deal `released`. Both sides get receipts.
- **FR-4.9** Auto-release: if the brand neither approves nor reports a problem within **7 days** of the delivery email (configurable; must be inside the partner's hold limit), funds release automatically. Reminder to brand on day 3 and day 6.
- **FR-4.10** Report a problem: brand picks a reason + message; funds stay held; deal shows `disputed` (add to status list); creator is notified and can reply. v1 resolution is manual by an admin (us) with three outcomes: release, refund, or split agreed by both in writing. Every step logged in `deal_events`.

### Money, fees and records
- **FR-4.11** Platform fee is a config value (percentage + who pays it: brand or creator). Shown clearly on the invoice and pay page before payment.
- **FR-4.12** Refunds: full refund allowed before release (creator-initiated or admin dispute outcome). After release, refunds are out of scope for v1 (handled outside the app).
- **FR-4.13** Payment status page per deal: Requested → Paid (held) → Delivered → Released → Paid out to bank, with dates and amounts.
- **FR-4.14** Webhooks from the partner are the source of truth for payment state. Verify signatures; process idempotently (same event twice = one effect); store raw events; retry failures; alert admin on repeated failure.
- **FR-4.15** Cancelled deal with escrow paid → must be refunded or resolved before the deal can close.

### Status transitions added in this phase

| From | To |
| --- | --- |
| agreed | awaiting_payment, invoiced |
| awaiting_payment | paid_in_escrow, invoiced (brand won't pre-pay), cancelled |
| paid_in_escrow | delivered, refunded |
| delivered | released, disputed |
| disputed | released, refunded |
| invoiced | paid (Phase 5 adds overdue/escalated) |
| refunded | cancelled |

This phase **narrows** Phase 0's "any → cancelled" rule: `paid_in_escrow`, `delivered` and `disputed` can't move to `cancelled` directly — the money must be refunded first (FR-4.15). Update the transition tests to match.

## 4. Security and compliance

- Never store card or bank numbers; only partner IDs.
- Pay page URLs are random (≥ 128 bits), expire when paid or cancelled, and show no other deals.
- Rate-limit the pay page and dispute form.
- Admin actions (release/refund) need a second confirmation and are logged with the admin's identity.
- Use the partner's **test mode** for every test; never test with real cards.

## 5. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC-4.1 | Given a creator without payouts enabled, then "Request payment" is disabled with a link to finish setup. |
| AC-4.2 | Given an agreed deal of $1,000 in escrow mode, when the brand pays with a test card, then the deal shows `paid_in_escrow`, the brand gets a receipt and the creator a notification. |
| AC-4.3 | Given `paid_in_escrow`, when the creator marks all deliverables delivered and the brand approves, then funds transfer to the creator's account and the deal shows `released`. |
| AC-4.4 | Given delivery with no brand response, when 7 days pass (time-travel in tests), then funds auto-release and both get emails; reminders went out on day 3 and 6. |
| AC-4.5 | Given the brand reports a problem, then funds stay held, the deal shows `disputed`, and only an admin action can release or refund. |
| AC-4.6 | Given the same webhook delivered twice, then the payment is recorded once. |
| AC-4.7 | Given an invalid webhook signature, then the event is rejected and logged. |
| AC-4.8 | Given invoice mode, then the invoice PDF shows a due date 30 days after delivery and no escrow wording. |
| AC-4.9 | Given a paid-in-escrow deal is cancelled, then it cannot close until refunded. |
| AC-4.10 | Invoice numbers are unique and sequential per creator, even when two invoices are created at the same moment. |
| AC-4.11 | The platform fee shown before payment equals the fee charged, to the cent. |

## 6. Tests to write

**Unit**
- Fee calculation (brand pays vs creator pays; rounding to cents; minimum fee).
- Invoice numbering under concurrency.
- Status machine: all Phase 4 transitions allowed/blocked.
- Auto-release scheduler logic (day 3/6 reminders, day 7 release, paused when disputed).

**Integration (partner test mode)**
- Card success, card decline, 3-D Secure challenge, ACH success, ACH failure after a few days, refund, transfer, payout.
- Webhook replay, out-of-order events (e.g. "transfer created" before "payment succeeded" is processed), signature failure.

**End-to-end**
- E2E-4.1 Agreed → request escrow → brand pays (test card) → deliver → approve → released.
- E2E-4.2 Same, but brand silent → auto-release after time-travel.
- E2E-4.3 Brand reports a problem → admin refunds.
- E2E-4.4 Brand won't pre-pay → switch to invoice mode → invoice PDF correct.

**Edge cases**
- Brand pays twice (second attempt blocked or auto-refunded), brand pays after the deal was cancelled, creator's payout account gets restricted after payment (funds stay held; creator alerted), amount over $50,000 (allowed but flagged for admin review), pay page opened on a phone.

**Regression**
- Phase 0–3 suites green.

## 7. Done when

- [ ] Partner and lawyer answers recorded; hold limit set.
- [ ] All integration tests pass in test mode.
- [ ] Admin view can see every payment state and act on disputes.
- [ ] Earlier phases' regression suites green.
- [ ] **Demo-ready:** the 90-second demo runs end to end in test mode.
