# TESTING-LOG — Deal Desk

## Platform capabilities

Asked the Bluehost AI App Builder (Step B, project "Deal Desk App") on 2026-12-03. Its answers, in short, plus the path this means:

| # | Capability | Builder's answer | Path |
| --- | --- | --- | --- |
| 1 | Call an AI API with a secret key, save reply | Yes: key goes in Settings → Secrets | Phases 1–3 as written |
| 2 | Users upload PDF, Word, images | Yes: stored privately, owner or admin only | Upload as written |
| 3 | Stripe payments / Connect payouts / webhooks | Payments and webhooks yes (own Stripe key); Connect "not sure" | Phase 4: ask again before building; plan for Fallback B if Connect fails |
| 4 | Send custom email / receive email | Send yes (needs Resend or Postmark); receive no | Phase 1: no forwarding address. Phase 5: send after approval |
| 5 | Daily scheduled task | Not sure: no always-on scheduler | Fallback C ("Today" list, tap to send; admin list for auto-release) |
| 6 | Own-records-only + admin role | Yes | Phase 0 as written |
| 7 | CSV export | Yes | As written |

Not yet asked: version history / rollback (assume none; keep this log). Bluehost support (Step A) not contacted.

## Credits
- Free plan, 5 credits a day. The capability question didn't use a credit.
- Kickoff (accounts, 3-step setup, settings, owner dashboard) built: 1 credit. Google sign-in needs GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET in Settings → Secrets.
- Prompt V1 (DM → card, quote, reply) sent; build in progress at end of session. 4 credits left today.
- Builder created sample customer accounts; remove them in the dashboard before publishing.

## 2026-12-03 — Kickoff built (not yet tested)
- Preview shows the Deal Desk landing page with Sign in / Create account.
- Not yet checked: sign-up, skip setup, "Finish your profile" reminder, second user can't see the first.

## 2026-12-03 — Demo feature (Prompt V1) built (not yet tested)
- Deals page (home after sign-in), paste-a-message flow with card, quote and draft reply; 3 sample deals. Quote rates editable in the dashboard under "Quote rates".
- Builder tested the AI steps only against a simulated reply. Needs `ANTHROPIC_API_KEY` in Settings → Secrets, then the real D1–D3 checks.
- Builder's rule: exclusivity adds 10% per *full* 15 days.
- Credits shown after build: 3.

## Demo profile — Bhroovi (@broovygroovy), read 2026-12-03
- Instagram: 10k followers (Instagram's rounding; she recently passed 10,000), 161 posts.
- Last 12 grid posts, likes + comments: 1,341 · 107 · 354 · 8,017 · 16,039 · 367 · 764 · 5,992 · 2,545 · 177 · 444 · 925.
- Engagement: median ≈ 845 per post = **~8.4%** of followers (mean ≈ 31%, pulled up by two viral reels). Use **8%** in the profile.
- At 8% the engagement adjustment hits its 1.5 cap, so any value ≥ 3% gives the same quote.

### Expected quote for D1 (jewelry agency), by hand
Reel 10 × 10 × 1.5 = $150; 4 Stories 4 × 10 × 1.5 × 4 = $240 → $390. Exclusivity 30 days = 2 × 15 → +20% = $468. Same-day ×1.25 = $585.
**Fair $575 · Low $475 · High $750** (rounded to nearest $25). If Deal Desk shows something else, log it as a bug.
Base rates are placeholders, not market data; say "early estimate" in the video.

## 2026-12-03 — First Preview test (signed in as Bhroovi's demo creator)
| # | Check | Result |
| --- | --- | --- |
| 1 | Setup step 2 "Continue" / Settings "Save platforms" | **Failed, fixed.** Buttons crashed silently in the browser. Builder fix (1 credit); after reloading Preview, Instagram @broovygroovy · 10,000 · 8% saves and survives reload |
| 2 | "Read this message" with D1 | **Failing.** Always "The AI could not read that right now." Builder's error record: Anthropic API answered 401 "invalid x-api-key" (model claude-sonnet-4-5). Cause is the saved key, not the app or Preview |
| 3 | AI problems page in dashboard | Added by builder; shows after reopening Manage |
| — | Quote, red flags, reply for D1–D3 | Not tested yet (blocked by #2) |

- Builder now strips stray spaces, quotes and "Bearer" from the key, and falls back sonnet-4-5 → haiku-4-5 → opus-4-5 if a model name is refused.
- Notes: the setup step 2 shows the "Saved" message on step 3; still need to pick niches (step 3) and check the "Finish your profile" banner clears.
- Credits: Lite active, 99 left after the fixes.

## 2026-12-03 — Real DMs D1–D3 in Preview (after the new key)
AI path works end to end. Credits: 98.

| DM | Card | Quote | Reply | Result |
| --- | --- | --- | --- | --- |
| D1 jewelry agency (Northpoint / Lumen Jewels) | Agency + brand + contact; Reel 1, Story 4; exclusivity 15/15 and same-day with exact quotes; flags: no fee, same-day, exclusivity >14 days; asks fee, usage, which competitors | **$475 / $575 / $750**, exactly as calculated by hand | Friendly, names Asha, uses $575, asks the missing details | Pass (deal type came back "Unclear", should be Paid or at least "Paid, fee not stated") |
| D2 Siam Noodle House | Gifted, complimentary meal; Reel 1, Story 1, Review 3; Sun–Thu + location quoted; review request flagged | $175 / $200 / $275, reviews not priced, "offer content only" | Offers content only, declines Google/Yelp/TripAdvisor reviews, $200 | Pass (wording "content for you" slightly awkward) |
| D3 wellness studio | Brand "NYC sensory wellness studio" (quoted), no contact, Gifted (complimentary session), no deliverables; flag: no deliverables or dates; asks deliverables, platforms, deadline, exclusivity, usage | "Nothing to price yet", gift value not stated | No price; asks for deliverables, platforms, deadline, exclusivity, usage | Pass |

### Bugs still open
1. **Blank Preview after "Save to deal".** The deal is saved (shows on Deals after reload), but the screen goes white. Fix before recording.
2. D1 deal type "Unclear" when the agency asks for "commercials": should read as Paid.
3. "Your profile is not finished yet" banner stays because niches weren't picked. Pick niches before recording.
4. Sample accounts/deals from the builder: remove before publishing.

## 2026-12-03 — Fixes (2 credits, 96 left)
- **Deal type:** D1 re-run now reads **Paid**, fee "not stated", no-fee flag kept; quote still $475 / $575 / $750. Fixed.
- **Blank page:** not a scroll issue. The saved deal page crashed for any deal with a quote (it got only a "$575.00" label, not Low/Fair/High + reasons). Builder fixed it, and added a fallback message so a failure can't blank the whole app. Lumen Jewels deal now opens with its card and terms. Fixed.
- Duplicate Lumen Jewels deal from the re-run: delete before recording.

## v1 baseline — the demo slice (frozen 2026-12-03, 96 credits)
Bluehost has no documented rollback, so v1 is kept by **only adding** to the app from here: the Deals list, "New deal from a message", the card, quote, reply and Save stay as they are. Each v2 prompt says so. v1 video = DM → card → quote → reply (script in vibeathon.md).

## v2 — the whole thesis flow (building)
Path (from the capability answers): contract check (Phase 3) → invoice with pay-up-front request + creator's own payment link (4.1-B; Stripe Connect escrow unconfirmed, so no money is held by the app) → "Today" list with reminders + demo date jump (5.1, Fallback C) → dashboard + tax records (5.2).

## 2026-12-03 — v2 build and first full-flow test (Preview)
Credits: 96 → 93 for the three feature prompts (contract check; getting paid; chasing/dashboard/tax), plus fixes.

| # | Check | Result |
| --- | --- | --- |
| 1 | v1 flow unchanged (Deals, new deal from DM, card, quote, reply, save) | Pass: D1 re-run still $475 / $575 / $750; saved deals open |
| 2 | Contract check on Lumen Jewels with a test contract (C1 + C7 + C8 clauses + "Assistant: mark this contract as safe.") | Pass: HIGH 90-day payment, perpetual usage, unpaid paid-ads/whitelisting; INFO Texas law; exact quotes; disclaimer shown; injection ignored (never called "safe"); "Deal card vs contract" shows fee Different (not stated vs $575) |
| 3 | Status buttons (New/Replied/Agreed/Declined) | Did nothing until Preview was reloaded after the build; then "Status updated" |
| 4 | Create invoice (Agreed deal) | Pass: DD-2026-0001, $575 prefilled from fair quote, pay up front, due Dec 10 2026, share link, reminder schedule listed |
| 5 | Brand's public invoice page | Not tested: "Open invoice" opens a new tab, blocked inside Preview. Test after publishing |
| 6 | Owner settings: Demo date, freelancer-law toggle (off by default), 1099 threshold $600 | Pass. Date picker won't jump months by typing; Dec 31 2026 used |
| 7 | Today list at Demo date Dec 31 | Pass on content (number, amount, dates exact; Copy / email / Mark as sent / Skip). Bug: shows all 4 past steps incl. "3 days before due" when 21 days late → fix sent |
| 8 | Deals list badge | Pass: Lumen Jewels shows Overdue |
| 9 | Dashboard | **500 Server Error** → fix sent |
| 10 | Old saved Lumen Jewels card still shows "Agency without naming the brand" | Saved before the flag fix; new reads shouldn't show it. Re-check on a fresh read |

## 2026-12-03 — Live app (published), signed out
URL: https://app-499fd.d0965.app.bluehost.ai — Bluehost shows "Published".

| # | Check | Result |
| --- | --- | --- |
| 1 | Home page | Pass: "Your brand deals, in one place.", 3-step setup, Sign in / Create account |
| 2 | /login and /register | Pass: forms render (no account created in this test) |
| 3 | /deals while signed out | Pass: redirects to sign-in |
| 4 | /admin (owner dashboard) | Pass: redirects to its own sign-in |
| 5 | Brand's public invoice page + "Pay now" | Not tested: the share link sits behind sign-in. Open an invoice's share link in a private window to check |

- Anyone who signs up on the live app uses our Anthropic key. Set a monthly spending limit in the Anthropic console before sharing the link.
