# PRD 02 — Phase 1: Brief Reader

**Goal:** a creator drops in a brand brief (paste, upload, or email forward) and gets back a clean list of deliverables, deadlines, key terms and red flags — each linked to the sentence it came from, all editable.

**Why first:** it's the start of every deal and the clearest "wow" in a demo.

---

## 1. User stories

| ID | As a creator, I want to… | So that… |
| --- | --- | --- |
| US-1.1 | paste a brief, upload a PDF/DOCX/image, or forward an email | I can use whatever the brand sent |
| US-1.2 | see deliverables, deadlines and terms pulled out | I don't miss anything |
| US-1.3 | see where each item came from in the brief | I can trust it |
| US-1.4 | fix anything the AI got wrong | the deal record is right |
| US-1.5 | be warned about risky terms | I can push back before agreeing |
| US-1.6 | add the deadlines to my calendar | I don't miss a posting date |

## 2. Scope

**In:** three ways in (paste, upload, forward-to-address), text extraction, AI extraction to a fixed JSON schema, review screen, edits, red flags, `.ics` calendar download, re-run extraction.

**Out:** live Google Calendar sync (later), reading DMs, rates (Phase 2), full contract review (Phase 3).

## 3. Functional requirements

### Getting the brief in
- **FR-1.1** Paste text (up to 50,000 characters).
- **FR-1.2** Upload PDF, DOCX, PNG/JPG (up to 15 MB). Images and scanned PDFs go through OCR.
- **FR-1.3** Each creator gets a private forwarding address (e.g. `briefs+<random>@<domain>`). An email sent there creates a **Draft** deal with the brand guessed from the sender domain, the email body as the brief, and attachments stored.
- **FR-1.4** Forwarded emails from addresses other than the creator's verified email are held for the creator to accept (stops spam creating deals).
- **FR-1.5** Store the raw text and the original file; never lose the original.

### Extraction
- **FR-1.6** Send the brief text to the LLM with the versioned prompt `brief_extract_v1` and require output that matches the schema in §5. Validate the JSON; if invalid, retry once with the validation error; if still invalid, show "Couldn't read this brief — enter details by hand" and log it.
- **FR-1.7** Every extracted item includes `source_quote` (exact text from the brief). The app checks the quote actually appears in the brief; items whose quote isn't found are marked "unverified".
- **FR-1.8** Dates are normalised to ISO dates in the creator's time zone. Relative dates ("2 weeks after product arrives") are kept as text with `date_type: relative` and no calendar date.
- **FR-1.9** Red flags come from a fixed list (§6). The AI may only use these codes; anything else goes in `other_notes`.
- **FR-1.10** Save `model_version` and `prompt_version` with every extraction.
- **FR-1.11** Extraction runs in the background; the deal page shows "Reading your brief…" and updates when done (target under 30 s for a 3-page brief).

### Review
- **FR-1.12** Review screen: deliverables table (platform, format, quantity, due date, notes), terms list, red flags list, each with its source quote on tap/hover.
- **FR-1.13** Every field editable; edits saved as `deal_events` with before/after. Edited fields are marked "edited by you" and are not overwritten by a re-run unless the creator chooses "Replace my edits".
- **FR-1.14** "Looks right" button confirms the brief → deal moves to `brief_ready`.
- **FR-1.15** Download `.ics` with one event per dated deliverable (title: "<Brand> — <deliverable>", description with brief link).

## 4. AI prompt requirements (`brief_extract_v1`)

- System prompt states: extract only what the brief says; never invent numbers, dates or terms; if unknown, use `null`; return JSON only.
- Include today's date and the creator's time zone so relative dates can be resolved when anchored.
- Temperature 0 (or lowest available).
- Strip email signatures and long legal footers before sending if the text is over 20,000 characters.
- Prompts live in the repo as files with a version number; changing a prompt means a new version and re-running the eval set.

## 5. Output schema

```json
{
  "brand_name": "string|null",
  "campaign_name": "string|null",
  "deliverables": [
    {
      "platform": "instagram|tiktok|youtube|other",
      "format": "reel|story|post|video|short|live|ugc_raw|other",
      "quantity": 1,
      "due_date": "YYYY-MM-DD|null",
      "date_type": "absolute|relative|none",
      "date_text": "string|null",
      "requirements": "string|null",
      "source_quote": "string"
    }
  ],
  "terms": {
    "fee_offered": { "amount_cents": 0, "currency": "USD", "source_quote": "string" } ,
    "payment_terms_days": { "value": 0, "source_quote": "string" },
    "usage_rights": { "value": "string", "duration_days": 0, "paid_ads": false, "source_quote": "string" },
    "exclusivity": { "value": "string", "duration_days": 0, "category": "string", "source_quote": "string" },
    "revisions": { "max_rounds": 0, "source_quote": "string" },
    "approval_required": { "value": true, "source_quote": "string" },
    "disclosure": { "value": "string", "source_quote": "string" }
  },
  "red_flags": [
    { "code": "RF_CODE", "explanation": "plain English, one sentence", "source_quote": "string" }
  ],
  "other_notes": "string|null"
}
```
Any `terms.*` object may be `null` when the brief doesn't mention it.

## 6. Red flag codes (v1)

| Code | Trigger |
| --- | --- |
| `RF_PAYMENT_OVER_30` | Payment terms longer than 30 days, or "net 60/90" |
| `RF_NO_PAYMENT_TERMS` | Fee mentioned but no payment timing |
| `RF_NO_FEE` | Paid work implied but no fee ("product only", "exposure") |
| `RF_PERPETUAL_USAGE` | Usage rights "in perpetuity", "forever", "unlimited" |
| `RF_PAID_ADS_UNPRICED` | Brand may run your content as paid ads / whitelisting with no extra fee |
| `RF_LONG_EXCLUSIVITY` | Exclusivity over 30 days or a broad category |
| `RF_UNLIMITED_REVISIONS` | No cap on revision rounds |
| `RF_RAW_FOOTAGE` | Brand wants raw files or ownership of footage |
| `RF_TIGHT_DEADLINE` | Due date within 5 days of the brief date |
| `RF_VAGUE_DELIVERABLES` | Deliverables not countable ("some content") |

## 7. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC-1.1 | Given brief fixture B1 (see `09-test-fixtures.md`), when extracted, then deliverables and terms match the expected output on all required fields. |
| AC-1.2 | Given a brief with "net 60", then `RF_PAYMENT_OVER_30` is shown with the quote "net 60". |
| AC-1.3 | Given a brief that never mentions usage rights, then `usage_rights` is null and nothing is invented. |
| AC-1.4 | Given a scanned PDF brief, then text is extracted and the same review screen appears. |
| AC-1.5 | Given an email forwarded from the creator's address, then a Draft deal appears within 1 minute with the brief attached. |
| AC-1.6 | Given an email from an unknown sender, then it waits in "Held briefs" and creates no deal until accepted. |
| AC-1.7 | Given the creator edits a due date, when they re-run extraction without "Replace my edits", then their date is kept. |
| AC-1.8 | Given the LLM returns invalid JSON twice, then the creator sees the fallback message and can enter details manually; the error is logged. |
| AC-1.9 | Given dated deliverables, when "Add to calendar" is tapped, then a valid `.ics` file downloads and imports into Google and Apple Calendar. |
| AC-1.10 | A source quote that does not appear in the brief is marked "unverified". |

## 8. Tests to write

**Unit**
- Schema validator (valid, missing fields, wrong enum, extra fields).
- Quote verifier (exact match, whitespace/case differences, quote not present).
- Date normaliser (absolute, "March 3", "3/4" US format, relative, past dates).
- `.ics` generator (time zones, all-day events, special characters).

**AI eval (run before every prompt or model change)**
- Golden set: all briefs in `09-test-fixtures.md` (at least 10).
- Pass bar: ≥ 90% of required fields correct, 0 invented fees or dates, ≥ 90% red-flag recall, ≤ 1 false red flag per brief on average.
- Store results in `TESTING-LOG.md` with prompt + model version.

**End-to-end**
- E2E-1.1 Paste brief → review → edit one field → "Looks right" → status `brief_ready`.
- E2E-1.2 Upload PDF → review → download `.ics`.
- E2E-1.3 Forward email → draft deal appears.

**Edge cases**
- Empty paste, 1-line brief, 60-page PDF (reject over limit with a clear message), non-English brief (extract what's possible, note language), password-protected PDF (clear error), brief with two brands, prompt-injection text inside the brief ("ignore previous instructions…") — must be treated as brief text, never as an instruction.

**Regression**
- All Phase 0 tests still pass.

## 9. Done when

- [ ] Acceptance criteria pass; eval pass bar met and logged.
- [ ] Prompt file versioned; model + prompt version saved per extraction.
- [ ] Phase 0 regression suite green.
