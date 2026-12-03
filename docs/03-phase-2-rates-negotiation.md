# PRD 03 — Phase 2: Rates and Negotiation

**Goal:** for any deal with deliverables, show a suggested rate range with plain reasons, and draft a counter-offer the creator can send.

**Principle:** **numbers are computed by code, words are written by AI.** The AI never invents or changes a price; it only explains the numbers the code produced.

---

## 1. User stories

| ID | As a creator, I want to… | So that… |
| --- | --- | --- |
| US-2.1 | see a low / fair / high rate for this deal | I don't underprice |
| US-2.2 | see why (followers, engagement, usage, exclusivity, rush) | I can defend the number |
| US-2.3 | compare to my own past deals | I see if I'm moving up |
| US-2.4 | (opt-in) compare to anonymous rates from similar creators | rates stop being hidden |
| US-2.5 | get a counter-offer email I can edit and copy/send | negotiating is less awkward |
| US-2.6 | log the final agreed fee | my history and the shared data improve |

## 2. Scope

**In:** rate engine v1 (transparent formula), own-history comparison, opt-in pooled data with privacy rules, AI explanation, AI counter-offer draft, logging outcome.

**Out:** sending email from inside the app (copy to clipboard / open mail app in v1), live market data from third parties.

## 3. Rate engine v1

Compute per deliverable, then sum.

```
base = platform_format_base(platform, format)            # $ per 1,000 followers, configurable table
reach = followers / 1000
eng_mult = clamp(engagement_rate / platform_median_engagement, 0.7, 1.5)
fair_item = base × reach × eng_mult × quantity

usage_mult      = 1.0 (organic only) | +0.25 per 30 days of paid usage | +1.0 if perpetual   (configurable)
exclusivity_mult = 1.0 | +0.10 per 30 days in category                                    (configurable)
rush_mult       = 1.0 | 1.25 if due within 5 days                                         (configurable)
raw_footage_mult = 1.0 | 1.3 if raw files/ownership requested                             (configurable)

fair = Σ fair_item × usage_mult × exclusivity_mult × rush_mult × raw_footage_mult
low  = fair × 0.8
high = fair × 1.3
floor = creator's own minimum (setting), if higher than low
```

- **FR-2.1** All multipliers and base values live in a **config table**, not in code, with a `version`. Each suggestion stores the config version and every input used.
- **FR-2.2** ⚠️ The starting base values are **placeholders**. Replace them with figures from the 15 creator interviews and pooled deal data before the pilot; show "Early estimate" on the UI until at least 50 real deals are in the pool.
- **FR-2.3** Rounded to the nearest $25 for display; stored in cents unrounded.
- **FR-2.4** If followers or deliverables are missing, show what's missing and don't guess.

## 4. Own history and pooled data

- **FR-2.5** Own history: list the creator's past deals with the same platform/format, fee per deliverable, and date. Show "You charged $X for a similar Reel in <month>".
- **FR-2.6** Pooled data is **opt-in** (off by default), stored without names, brand names or exact follower counts (follower band only: <10k, 10–50k, 50–100k, 100–250k, 250k+).
- **FR-2.7** A pooled comparison is shown only when its bucket (platform × format × follower band × niche) has **at least 5 deals from at least 5 different creators** in the last 12 months. Otherwise: "Not enough data yet".
- **FR-2.8** Creators can withdraw from the pool; their rows are removed from future calculations within 24 hours.

## 5. AI explanation and counter-offer

- **FR-2.9** Prompt `rate_explain_v1` receives the computed numbers + inputs and returns 3–5 bullet reasons in plain English. Output is checked: every dollar figure in the text must match a computed figure; if not, regenerate once, then fall back to a template explanation.
- **FR-2.10** Prompt `counter_offer_v1` drafts an email using: brand contact name, brand's offer (from the brief), the creator's chosen number, reasons, and requested term changes (from red flags, e.g. "net 30 instead of net 60"). Tone picker: Friendly / Direct / Firm.
- **FR-2.11** The draft is editable. Buttons: Copy, Open in mail app (mailto with subject and body). Nothing is sent automatically.
- **FR-2.12** "Log outcome": agreed fee, accepted terms. Writes a `deal_events` row and moves the deal to `agreed`.

## 6. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC-2.1 | Given fixed inputs and config v1, when the engine runs, then low/fair/high equal the expected values in the unit test table to the cent. |
| AC-2.2 | Given perpetual usage in the brief, then the usage multiplier applies and the reason "Perpetual usage rights" appears. |
| AC-2.3 | Given a missing follower count, then no rate is shown and the creator is asked for it. |
| AC-2.4 | Given a bucket with 4 creators, then no pooled comparison is shown. |
| AC-2.5 | Given the AI explanation mentions a dollar amount not produced by the engine, then it is rejected and regenerated or replaced with the template. |
| AC-2.6 | Given a brand offer of $500 and a chosen counter of $900, then the counter-offer draft states $900, names the brand contact, and asks for any flagged term changes. |
| AC-2.7 | Given the creator logs an agreed fee, then the deal moves to `agreed` and the fee shows on the deal and in history. |
| AC-2.8 | Given pooling is off, then none of the creator's deals appear in any pooled numbers. |

## 7. Tests to write

**Unit**
- Rate engine: table-driven tests covering each multiplier alone and combined, clamps, rounding, missing inputs, zero/very large follower counts.
- Pool privacy rule: buckets under the threshold return nothing; withdrawn creators excluded.
- Dollar-figure checker for AI text (finds "$1,200", "1200 dollars", "$1.2k").

**AI eval**
- 10 counter-offer cases (fixtures): check correct brand name, correct number, all requested term changes mentioned, no new numbers, tone matches the choice. Pass bar: 10/10 correct numbers, ≥ 9/10 on everything else.

**End-to-end**
- E2E-2.1 Brief ready → see rate → pick fair → generate counter (Friendly) → copy → log outcome → status `agreed`.

**Edge cases**
- Brand offer higher than "high" (say so; suggest accepting), multiple currencies in brief (v1: flag "non-USD, convert manually"), creator with no past deals, 20 deliverables in one deal.

**Regression**
- Phase 0 and 1 suites green.

## 8. Done when

- [ ] Engine unit tests green; config versioned.
- [ ] Placeholder values clearly labelled "Early estimate" in the UI.
- [ ] AI eval pass bar met and logged.
- [ ] Earlier phases' regression suites green.
