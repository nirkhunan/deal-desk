# Fluence

**Know your worth. Get paid for it.** Fluence is an AI deal desk that gets creators paid fairly and on time, from the first brand DM to the money arriving.

*(Built as "Deal Desk", renamed Fluence on 3 December 2026.)*

Built by Bhroovi Gupta and Nirkhunan Kuppuram for the Small Business AI Builder Tour Vibeathon (New York, December 2026), on the [Bluehost AI App Builder](https://www.bluehost.com/ai-app-builder).

## The problem

NYC creators who run their own brand deals, with no manager:

1. **Underprice**, because rates are hidden.
2. **Sign contracts they haven't fully read**: payment terms, usage rights, exclusivity.
3. **Wait weeks or months to be paid.**

Plenty of tools cover the ends of a deal (finding brands, a media kit). The gap is in the middle: reading the brief, pricing it, checking the contract and chasing the money, all in one flow.

## What it does

| Step | What Deal Desk does |
| --- | --- |
| 1. A brand DMs you | Paste the DM. Deal Desk finds the agency, brand and contact, the deliverables, the deal type (paid, gifted or unclear) and the terms, each with the exact words they came from. |
| 2. Red flags | It flags no fee stated, long or vague exclusivity, same-day posting, reviews in exchange for freebies, and missing deliverables or dates. It also lists what to ask the brand. |
| 3. Your quote | A low / fair / high quote from your followers and engagement, worked out by a fixed formula (not the AI), with every step of the price shown. It's labelled as an early estimate. |
| 4. Your reply | A Friendly, Direct or Firm reply with your number. It asks for what's missing and offers content only when the brand wants reviews. Nothing is ever sent for you. |
| 5. Negotiation | Your target, walk-away and stretch numbers on one bar, with each brand offer marked. Fixed rules suggest the next move (counter, meet halfway, accept) and priced trade-offs (shorter exclusivity, organic only, one Story more or less). Accepting sets the final fee that the invoice uses. |
| 6. Contract check | Paste the contract. It flags clauses such as payment in 90 days, usage forever and unpaid ads/whitelisting, sorted by severity with the exact words. "Add to my reply" turns them into a counter-offer. It's a plain-language check, not legal advice. |
| 7. Getting paid | Invoices, with "pay up front (before I post)" as the default and a public pay page using your own payment link. Deals are marked Invoiced, Paid or Overdue. A neutral "Nudge the brand" message, for email or Instagram DM, works even before the due date. |
| 8. Chasing and records | A "Today" list of drafted payment reminders, plus a dashboard of earned, owed and overdue money and per-brand tax records. |

### Tested on real DMs

Three real brand DMs from Bhroovi's Instagram (anonymised in [`docs/09-test-fixtures.md`](docs/09-test-fixtures.md)):

- A jewelry brand via an agency asking her to "share the commercials".
- A restaurant offering a free meal for a Reel, a Story and reviews.
- A wellness studio offering a free session with no details.

Results are in [`docs/TESTING-LOG.md`](docs/TESTING-LOG.md).

Also: drop in a screenshot of the DM and Fluence copies out the text; each deal shows the brand's profile and the original DM; your profile page previews your Instagram, TikTok and YouTube.

## What's honest about it

- **The app doesn't hold money.** True pay-up-front escrow needs a licensed payments partner (for example, Stripe Connect). That's the next step; for now the brand pays through the creator's own payment link.
- **The quote formula uses placeholder rates.** They aren't market data yet. Real rates come from creator interviews and, over time, from the deals themselves.
- **Freelancer-law wording is off by default.** It stays off until a lawyer confirms whether influencers are covered by New York's Freelance Isn't Free laws.

## In this repo

| Path | What it is |
| --- | --- |
| [`docs/00-overview.md`](docs/00-overview.md) | Product overview: customer, phases, rules, data model |
| [`docs/01`–`06`](docs/) | One PRD per phase, from foundations to chasing, dashboard and tax |
| [`docs/07-testing-plan.md`](docs/07-testing-plan.md) | How every phase is tested |
| [`docs/08-bluehost-prompts.md`](docs/08-bluehost-prompts.md) | The prompts used to build it on Bluehost AI App Builder, in order |
| [`docs/09-test-fixtures.md`](docs/09-test-fixtures.md) | Test briefs, contracts, DMs and expected results |
| [`docs/10-prompts-as-sent.md`](docs/10-prompts-as-sent.md) | The v2 prompts and fixes exactly as sent |
| [`docs/11-fluence-prompts.md`](docs/11-fluence-prompts.md) | v3: the Fluence rename, visuals, negotiation and brand nudge, plus the v3 demo script |
| [`docs/TESTING-LOG.md`](docs/TESTING-LOG.md) | What was built, what was tested and what broke |
| [`docs/vibeathon.md`](docs/vibeathon.md) | Event plan and the two 1-minute video scripts |
| `video/` | Demo videos (added after recording) |

## Try it

- **Live app:** https://app-499fd.d0965.app.bluehost.ai (published). Create an account, finish the 3-step profile and paste a brand DM.
- **Demo video:** shared from Google Drive for the Vibeathon. It shows real DMs, so it is not in this public repo.

## About the source code

Fluence was built entirely by prompting the Bluehost AI App Builder (it generated a Laravel app). Bluehost doesn't offer a code export or a GitHub connection yet, so this repo holds everything we wrote ourselves: the product spec, the exact build prompts, the test fixtures and the testing log. With [`docs/08-bluehost-prompts.md`](docs/08-bluehost-prompts.md), Prompt V1 in [`docs/vibeathon.md`](docs/vibeathon.md), the v2 prompts in [`docs/10-prompts-as-sent.md`](docs/10-prompts-as-sent.md) and the v3 prompts in [`docs/11-fluence-prompts.md`](docs/11-fluence-prompts.md) you can rebuild it from scratch.
