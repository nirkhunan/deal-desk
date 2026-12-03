# Deal Desk — Product Overview (PRD 00)

> Working name: **Deal Desk**. Change it anywhere you like; nothing depends on it.
> Source: the "Stage-ready version" in *Creator Platform Idea Evaluation* (3 Dec 2026).

## 1. One line

An AI deal desk that gets creators paid fairly and on time — from brief to payment.

## 2. The problem

NYC creators who run brand deals without a manager:

1. **Underprice**, because rates are hidden.
2. **Sign contracts they haven't fully read** (payment terms, usage rights, exclusivity).
3. **Wait weeks or months to be paid.** 41% of creators call late payment their biggest pain with brands (Traackr survey, March 2025, via eMarketer).

## 3. The customer (v1)

**Primary:** a creator in New York City with **no manager or agency** who does **two or more brand deals a month**.

| Is | Is not (v1) |
| --- | --- |
| Solo creator running their own deals | Creators with a manager or agency |
| Instagram, TikTok or YouTube creator | Brands or agencies (they only see a pay page) |
| US-based, paid in USD | Non-US payouts, multi-currency |

**Secondary user (no account needed):** the **brand contact**, who only opens a payment link and approves delivery.

## 4. The flow the product owns

```
Brief in → Deliverables found → Rate suggested → Contract checked → Counter-offer sent
→ Deal agreed → Escrow link sent → Brand pays up front → Creator delivers → Money released
                                 ↘ Brand won't pre-pay → Invoice → Reminders → Escalation
→ Dashboard + tax records
```

## 5. Phases

Each phase ships something a creator can use on its own, and **every phase must pass its own tests plus all earlier phases' tests** before the next one starts.

| Phase | PRD | What ships | Depends on |
| --- | --- | --- | --- |
| 0 | [01-phase-0-foundations.md](01-phase-0-foundations.md) | Sign-in, creator profile, deals list and deal page, manual entry | — |
| 1 | [02-phase-1-brief-reader.md](02-phase-1-brief-reader.md) | AI reads a brief → deliverables, deadlines, terms, red flags; calendar file | 0 |
| 2 | [03-phase-2-rates-negotiation.md](03-phase-2-rates-negotiation.md) | Suggested rate with reasons; AI counter-offer draft | 0, 1 |
| 3 | [04-phase-3-contract-check.md](04-phase-3-contract-check.md) | AI contract red-flag review; simple contract generator | 0, 1 |
| 4 | [05-phase-4-invoices-escrow.md](05-phase-4-invoices-escrow.md) | Invoices, pay-up-front escrow link, release on delivery | 0 |
| 5 | [06-phase-5-chasing-tax-dashboard.md](06-phase-5-chasing-tax-dashboard.md) | Reminders and escalation, earnings dashboard, tax records | 4 |

**Demo-ready after Phase 4.** Phase 5 completes the stage-ready story.

### Later (not in these PRDs)

- Gmail and Instagram DM connection (reply drafting inside the app).
- Media kit and portfolio (Beacons already gives these away; partner or skip).
- Hire editors and videographers through a partner (e.g. Prezrve) instead of building a marketplace.
- Get-paid-early advances.
- Native mobile app; manager/team accounts; non-US creators.

## 6. Guiding rules for every phase

1. **The creator approves every outbound action.** AI drafts; nothing is sent, signed or charged without a click from the creator (or the brand, for payment).
2. **AI output is always editable and always shows its source.** Every extracted field links back to the sentence it came from.
3. **No legal, tax or financial advice.** Plain-language flags plus "talk to a lawyer/accountant" links. Show the disclaimer in-context, not only in the terms.
4. **Never hold money ourselves.** Escrow and payouts run through a licensed payments partner.
5. **Mobile first.** Creators work on their phones. Every screen must work at 375 px wide.
6. **Nothing breaks silently.** Every AI call, payment webhook and email send is logged with a status the creator (or admin) can see.

## 7. Suggested stack (adjust to what your builder supports)

| Need | Suggested | Notes |
| --- | --- | --- |
| App | Web app, responsive (React/Next.js or the builder's default) | PWA install is enough for v1 |
| Database + auth | Postgres with row-level security (e.g. Supabase) | Each creator sees only their own rows |
| File storage | Same provider's storage | Briefs, contracts, delivery proofs |
| AI | An LLM API with structured JSON output (e.g. Claude) | All prompts versioned in the repo |
| Payments + escrow | Stripe Connect (Express accounts) or equivalent | Confirm hold-until-delivery is allowed and for how long |
| Inbound email | A forwarding address per creator (e.g. Postmark/SendGrid inbound) | For "forward the brief" |
| Outbound email | Transactional email provider | Reminders, receipts |
| Scheduled jobs | Builder's cron/scheduled functions | Reminders, auto-release |

**On the Bluehost AI App Builder:** it provides the app, database, user accounts and roles, admin panel, hosting and stored API keys, so you don't pick those. It does **not** document AI API calls, Stripe Connect, webhooks, scheduled jobs, inbound email or code export. Check those first (`08-bluehost-prompts.md`, Steps A and B); the decision table there gives a fallback for each.

## 8. Core data model (all phases)

| Table | Key fields | Phase |
| --- | --- | --- |
| `creators` | id, name, email, city, niche, handles (json), follower counts (json), engagement rate, stripe_account_id, created_at | 0 |
| `brands` | id, creator_id, name, contact_name, contact_email, notes | 0 |
| `deals` | id, creator_id, brand_id, title, status, agreed_fee_cents, currency, source, created_at, updated_at | 0 |
| `deal_events` | id, deal_id, type, payload (json), actor, created_at | 0 (audit trail) |
| `briefs` | id, deal_id, raw_text, file_url, extracted (json), extraction_status, model_version, prompt_version | 1 |
| `deliverables` | id, deal_id, platform, format, quantity, due_date, status, source_quote | 1 |
| `terms` | id, deal_id, kind (usage/exclusivity/payment/revisions/…), value, source_quote, flagged | 1, 3 |
| `rate_suggestions` | id, deal_id, low_cents, mid_cents, high_cents, inputs (json), explanation | 2 |
| `contracts` | id, deal_id, file_url, text, review (json), status | 3 |
| `invoices` | id, deal_id, number, amount_cents, due_date, status, pay_mode (escrow/invoice) | 4 |
| `payments` | id, invoice_id, stripe_payment_intent_id, status, held_until, released_at, fee_cents | 4 |
| `reminders` | id, invoice_id, step, scheduled_for, sent_at, status, body | 5 |
| `tax_records` | id, creator_id, brand_id, year, total_cents, w9_url, form_1099_expected | 5 |

**Deal statuses** (one source of truth, used everywhere):
`draft → brief_ready → priced → negotiating → agreed → awaiting_payment → paid_in_escrow → delivered → released` and the side path `invoiced → overdue → escalated → paid`. Also `cancelled`, plus `disputed` and `refunded` (added in Phase 4).

## 9. Success measures

| Measure | Target for the pilot (15 creators) |
| --- | --- |
| Briefs read correctly without edits | 80% of fields |
| Deals where the creator used the suggested rate or higher | 60% |
| Deals paid up front through escrow | 40% |
| Median days from delivery to money for non-escrow deals | Under 30 |
| Creators still active after 4 weeks | 10 of 15 |

## 10. Risks to watch

| Risk | Mitigation |
| --- | --- |
| Brands refuse to pre-pay | Invoice + reminders path stays first-class; test with 10 brands before Phase 4 |
| AI misreads a brief or contract | Every field editable, source quote shown, golden-set evals before release |
| Influencers may not be covered by NYC/NY freelancer law | Lawyer check before Phase 5; reminder copy says "may" until confirmed |
| Payments partner limits on holding funds | Confirm hold period and terms with the partner before building Phase 4 |
| Sensitive data (contracts, earnings) | Row-level security, encrypted storage, no data used for AI training, delete-my-data button |

## 11. Files in this folder

- `README.md` — reading order and what to settle outside the code
- `00-overview.md` — this file
- `01`–`06` — one PRD per phase
- `07-testing-plan.md` — how everything is tested, and the regression gate
- `08-bluehost-prompts.md` — the prompts to paste into the builder, in order
- `09-test-fixtures.md` — sample briefs, contracts and expected AI outputs
