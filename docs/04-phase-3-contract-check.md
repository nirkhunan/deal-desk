# PRD 04 — Phase 3: Contract Check

**Goal:** before a creator signs, the app reads the contract, flags risky clauses in plain English with the exact wording, compares it with what the brief promised, and suggests what to ask for. If there's no contract, it generates a simple one.

**Not legal advice.** The app explains and flags; it never says "safe to sign". Every review shows: *"This is a plain-language check, not legal advice. For anything big, ask a lawyer."* with a link to a lawyer-referral resource (to be chosen before launch).

---

## 1. User stories

| ID | As a creator, I want to… | So that… |
| --- | --- | --- |
| US-3.1 | upload the brand's contract | I know what I'm signing |
| US-3.2 | see risky clauses highlighted with the exact words | I can find them fast |
| US-3.3 | see where the contract differs from the brief | I catch bait-and-switch |
| US-3.4 | get suggested wording to ask for | I can push back clearly |
| US-3.5 | generate a simple contract when the brand has none | I'm protected on smaller deals |

## 2. Scope

**In:** upload (PDF/DOCX), text extraction, AI clause review against a fixed checklist, brief-vs-contract comparison, suggested asks, simple contract generator, export the "asks" into the counter-offer (Phase 2).

**Out:** e-signature (later; creators can sign in the brand's tool), redlining inside DOCX, lawyer marketplace.

## 3. Functional requirements

- **FR-3.1** Upload PDF/DOCX up to 15 MB; OCR for scans. Store original and text.
- **FR-3.2** Prompt `contract_review_v1` returns JSON (§4) using only the clause codes in §5. Same validation, retry and fallback rules as Phase 1 (FR-1.6).
- **FR-3.3** Every finding includes `source_quote` and the quote is verified against the contract text (unverified findings are labelled).
- **FR-3.4** Severity: `high` (money or rights at real risk), `medium`, `info`. The list is sorted high → info.
- **FR-3.5** Brief vs contract: compare fee, deliverables, due dates, usage, exclusivity, payment terms, revisions. Show a table of matches and mismatches. This comparison is done **in code** from the two structured outputs, not by the AI.
- **FR-3.6** "Ask for this" on any finding adds a suggested ask (from a fixed template per clause code, lightly personalised by AI) to the counter-offer draft.
- **FR-3.7** Contract generator: when there's no contract, generate a one-page agreement from the deal data (parties, deliverables, dates, fee, payment due within 30 days of delivery or escrow release, usage, exclusivity, revisions cap, kill fee, disclosure). Download as PDF and DOCX. Template text is fixed and reviewed by a lawyer before launch; the AI only fills fields.
- **FR-3.8** For agreed fees of $800 or more, prompt the creator to make sure there's a written contract (NYC Freelance Isn't Free Act requires one for $800+ freelance contracts; whether influencer brand deals are covered should be confirmed by a lawyer — keep the wording "may apply" until then).
- **FR-3.9** Save `model_version`, `prompt_version`, `checklist_version` with each review.

## 4. Output schema

```json
{
  "parties": { "brand_legal_name": "string|null", "creator_name": "string|null" },
  "findings": [
    {
      "code": "CL_CODE",
      "severity": "high|medium|info",
      "plain_english": "one or two sentences",
      "source_quote": "string",
      "suggested_ask": "string|null"
    }
  ],
  "extracted_terms": {
    "fee_cents": 0,
    "payment_terms_days": 0,
    "usage": { "duration_days": 0, "perpetual": false, "paid_ads": false },
    "exclusivity": { "duration_days": 0, "category": "string|null" },
    "revisions_max": 0,
    "kill_fee_percent": 0,
    "governing_law": "string|null"
  },
  "missing_protections": ["CL_CODE"]
}
```

## 5. Clause checklist (v1)

| Code | Severity | What it catches |
| --- | --- | --- |
| `CL_PAYMENT_TERMS_LONG` | high | Payment later than 30 days after delivery/invoice |
| `CL_PAYMENT_ON_PERFORMANCE` | high | Pay depends on views, sales or "brand satisfaction" |
| `CL_PERPETUAL_LICENSE` | high | Usage or licence in perpetuity / irrevocable |
| `CL_IP_ASSIGNMENT` | high | Creator gives up ownership of content |
| `CL_PAID_USAGE_UNPRICED` | high | Paid ads / whitelisting / spark ads with no extra fee or time limit |
| `CL_BROAD_EXCLUSIVITY` | medium | Exclusivity > 30 days or vague category |
| `CL_UNLIMITED_REVISIONS` | medium | No cap on revisions |
| `CL_TERMINATION_NO_KILL_FEE` | medium | Brand can cancel without paying for work done |
| `CL_ONE_SIDED_INDEMNITY` | medium | Creator covers brand's legal costs broadly |
| `CL_MORALS_CLAUSE_BROAD` | medium | Brand can cancel/claw back for vague "reputation" reasons |
| `CL_CLAWBACK` | high | Brand can take back payment already made |
| `CL_AUTO_RENEWAL` | medium | Terms renew without notice |
| `CL_GOVERNING_LAW_FAR` | info | Disputes handled outside New York |
| `CL_NO_PAYMENT_DATE` | high | No payment date at all |
| `CL_DISCLOSURE_MISSING` | info | No FTC disclosure instructions (creator still must disclose) |

`missing_protections` uses: kill fee, revision cap, payment date, usage end date.

## 6. Acceptance criteria

| ID | Given / When / Then |
| --- | --- |
| AC-3.1 | Given contract fixture C1, then all expected high-severity findings are found with correct quotes. |
| AC-3.2 | Given a contract with "net 90", then `CL_PAYMENT_TERMS_LONG` (high) appears. |
| AC-3.3 | Given a brief saying 2 Reels and a contract saying 3 Reels, then the comparison table shows a mismatch on deliverables. |
| AC-3.4 | Given a clean contract (fixture C4), then no high findings appear and the summary says no major issues found (never "safe to sign"). |
| AC-3.5 | Given "Ask for this" on a finding, then the ask appears in the Phase 2 counter-offer draft. |
| AC-3.6 | Given a deal with no contract, when "Generate contract" is used, then a PDF and DOCX download with all deal fields filled and no empty placeholders. |
| AC-3.7 | The disclaimer is visible on every review screen and in every generated contract. |
| AC-3.8 | Given an agreed fee of $800+, and no contract on file, then the written-contract prompt appears. |

## 7. Tests to write

**Unit**
- Brief-vs-contract comparator (match, mismatch, missing on one side, unit differences such as "30 days" vs "1 month").
- Contract template filler: every placeholder filled; special characters escaped; long brand names wrap.

**AI eval**
- Golden set: contracts C1–C8 in `09-test-fixtures.md`.
- Pass bar: 100% recall on `high` findings, ≥ 85% recall on medium, ≤ 1 false high finding across the set, 100% of quotes verified.

**End-to-end**
- E2E-3.1 Upload contract → review → "Ask for this" ×2 → counter-offer includes both.
- E2E-3.2 No contract → generate → download both formats.

**Edge cases**
- 40-page master services agreement (process; may take longer; show progress), contract in a scanned image, contract text pasted with tracked changes, contract mentioning a different creator's name (flag "names don't match"), prompt-injection text in the contract.

**Regression**
- Phase 0–2 suites green.

## 8. Done when

- [ ] AI eval pass bar met and logged.
- [ ] Contract template reviewed by a lawyer (record date and reviewer in `TESTING-LOG.md`).
- [ ] Disclaimer present everywhere required.
- [ ] Earlier phases' regression suites green.
