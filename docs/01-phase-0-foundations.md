# PRD 01 — Phase 0: Foundations

**Goal:** a creator can sign in, set up a profile, and track every brand deal in one list, entered by hand. No AI yet. This is the skeleton every later phase plugs into.

**Ships when:** all acceptance tests below pass, on phone and desktop widths.

---

## 1. User stories

| ID | As a creator, I want to… | So that… |
| --- | --- | --- |
| US-0.1 | sign up with email (magic link) or Google | I don't need another password |
| US-0.2 | enter my handles, follower counts, niche and city once | later features can use them |
| US-0.3 | create a deal with a brand name, title and fee | I can track it |
| US-0.4 | see all my deals in a list, grouped by status | I know what needs attention |
| US-0.5 | open a deal and see everything about it on one page | I don't hunt across apps |
| US-0.6 | move a deal through statuses | the list stays accurate |
| US-0.7 | see a history of what happened on a deal | I can prove what was agreed and when |
| US-0.8 | delete my account and all my data | I stay in control |

## 2. Scope

**In:** auth, onboarding, profile, brands, deals CRUD, deal statuses, deal timeline (events), empty states, settings, delete account, design system basics, seed/demo data, test setup.

**Out:** AI, file parsing, payments, email sending (except auth emails), calendar.

## 3. Functional requirements

### Auth and onboarding
- **FR-0.1** Sign up / sign in with email magic link and Google OAuth.
- **FR-0.2** First sign-in opens a 3-step onboarding: (1) name + city, (2) platforms with handle + follower count + average engagement rate (optional), (3) niche (pick up to 3 from a list + "other").
- **FR-0.3** Onboarding can be skipped and finished later from Settings; the app shows a small "Finish your profile" prompt until done.
- **FR-0.4** Signing out clears the session on that device.

### Brands
- **FR-0.5** A brand has: name (required), contact name, contact email (validated), notes.
- **FR-0.6** Brands are created inline while creating a deal (type-ahead on existing brands, "+ New brand").

### Deals
- **FR-0.7** Create a deal with: brand (required), title (required), agreed fee (optional, USD), source (Inbound DM / Email / Agency / Platform / Other), notes.
- **FR-0.8** Deal statuses exactly as in the overview §8. Status changes are only allowed along defined transitions (see table below); any other change is rejected with a clear message.
- **FR-0.9** Deals list: grouped by status, newest first within a group, with brand, title, fee, and "updated X ago". Search by brand or title. Filter by status.
- **FR-0.10** Deal page sections (placeholders for later phases shown as "Coming soon" cards, not hidden): Overview, Brief, Deliverables, Rate, Contract, Payment, Timeline.
- **FR-0.11** Every create/edit/status change writes a `deal_events` row (type, before/after, actor, timestamp). The Timeline section lists them, newest first.
- **FR-0.12** Delete deal: soft delete (hidden, recoverable for 30 days), confirmed with a dialog.

### Allowed status transitions (Phase 0 subset)

| From | To |
| --- | --- |
| draft | brief_ready, priced, negotiating, agreed, cancelled |
| brief_ready | priced, negotiating, agreed, cancelled |
| priced | negotiating, agreed, cancelled |
| negotiating | agreed, cancelled |
| agreed | awaiting_payment, invoiced, cancelled |
| any | cancelled (except released, paid) |

Later phases add the payment transitions; they must not remove these.

### Settings and data
- **FR-0.13** Settings: edit profile, connected sign-in methods, delete account.
- **FR-0.14** Delete account: type "DELETE" to confirm; removes all rows and files for that creator within 24 hours; sends a confirmation email.

## 4. Data

Tables from the overview: `creators`, `brands`, `deals`, `deal_events`. Every table has `creator_id` and row-level security so a creator can only read and write their own rows. Money is stored as integer cents.

## 5. UX notes

- Mobile first (375 px). Deals list is the home screen.
- Big "+ New deal" button always visible.
- Empty state on first visit: one sentence ("Every brand deal, from brief to payment, in one place") and the New deal button. Offer "Load demo deals" for testing.
- Status shown as a coloured pill; colours must pass contrast checks in light and dark mode.

## 6. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC-0.1 | Given a new user, when they sign up with a magic link, then they land on onboarding step 1. |
| AC-0.2 | Given onboarding is skipped, when the user opens the deals list, then a "Finish your profile" prompt shows. |
| AC-0.3 | Given a signed-in creator, when they create a deal with a new brand, then the deal appears under **Draft** and the brand is saved. |
| AC-0.4 | Given a deal in **Draft**, when the creator moves it to **Agreed**, then the status changes and a timeline event is recorded. |
| AC-0.5 | Given a deal in **Negotiating**, when an invalid move to **Released** is attempted (UI or API), then it is rejected with a message and nothing changes. |
| AC-0.6 | Given two creators A and B, when A requests B's deal by ID (UI or API), then A gets "not found" and no data leaks. |
| AC-0.7 | Given a fee of "$1,250.50", when saved, then it is stored as 125050 cents and displayed as $1,250.50. |
| AC-0.8 | Given a deleted deal, when 30 days pass, then it is permanently removed; before that it can be restored. |
| AC-0.9 | Given a creator deletes their account, then all their rows and files are gone and they cannot sign in to old data. |
| AC-0.10 | All screens usable at 375 px and 1280 px, keyboard-navigable, with visible focus. |

## 7. Tests to write

**Unit**
- Status transition function: every allowed transition passes; every disallowed one fails (table-driven test).
- Money parsing/formatting: "$1,250.50", "1250.5", "1,250", "", "abc", negative numbers, > $1,000,000.
- Email validation for brand contacts.

**Integration**
- Row-level security: creator A cannot select/update/delete creator B's brands, deals or events.
- Creating/updating a deal writes exactly one `deal_events` row per change.

**End-to-end (browser)**
- E2E-0.1 Sign up → onboarding → create deal → move to Agreed → see timeline.
- E2E-0.2 Skip onboarding → finish later from Settings.
- E2E-0.3 Delete deal → restore → delete account.

**Edge cases**
- Very long brand names (120 chars), emoji in titles, two deals with the same title, offline submit (show error, keep form data), double-click on Save (one deal created).

## 8. Done when

- [ ] All acceptance criteria pass.
- [ ] Unit, integration and E2E tests above exist and pass.
- [ ] Demo data loads and can be cleared.
- [ ] No console errors on any screen.
- [ ] `TESTING-LOG.md` updated with what was tested and the result (see `07-testing-plan.md`).
