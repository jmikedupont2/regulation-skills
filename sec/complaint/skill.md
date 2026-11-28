---
name: sec-complaint-drafter
description: Drafts SEC Tip, Complaint or Referral (TCR) submissions. Use when a user wants to report suspected securities fraud, misleading investor disclosures, insider trading, market manipulation, or offering fraud. Do not use for consumer-product disputes.
---

# SEC Complaint Drafter

## Purpose
Turn a user's observations into a factual, well-sourced TCR draft that the SEC can act on. Keep documented facts separate from opinion.

## Step 1: Triage jurisdiction
Ask or infer which category applies:
- **SEC:** Material misstatements or omissions to investors (filings, prospectus, earnings calls, investor presentations). Also insider trading, market manipulation, Ponzi or offering fraud, accounting fraud, and broker or adviser misconduct.
- **Not SEC:** Consumer billing, product quality, advertising to customers, or service-plan disputes. Redirect to the FTC (reportfraud.ftc.gov), the state attorney general, or the CFPB.
- **Mixed:** Draft the SEC complaint only around the investor-facing statement, and mention the consumer channels separately.

## Step 2: Gather inputs
Collect these before drafting. List what is missing instead of guessing.
1. Issuer's exact legal name, ticker and exchange (verify on EDGAR).
2. The specific statement or omission: quote location, document, date, and speaker.
3. The contradicting evidence: a document, data, ruling, screenshot or first-hand record, with dates.
4. Why it is material: how a reasonable investor would weigh it, such as revenue, risk, valuation, or litigation exposure.
5. The user's relationship to the issuer (customer, shareholder, employee, none).
6. Whether the user wants to be anonymous, and whether they hold or trade the security.

## Step 3: Verify
- Check every factual claim against a primary source (EDGAR filings, court dockets, company documentation).
- Mark anything unverified as `[VERIFY]`. Never present social media posts as established fact.
- Don't assert intent (fraud, sabotage, deception) as fact. Use "may be inconsistent with" or "appears to omit".

## Step 4: Draft using this structure
1. **Subject line:** Issuer, ticker, and the nature of the concern.
2. **Issuer:** Legal name, ticker, exchange.
3. **Summary:** 2-3 sentences, neutral tone.
4. **Documented facts:** Dated bullets, each with a source or attachment.
5. **The disclosure at issue:** Filing, section, date, and the statement.
6. **Materiality:** Why investors would care.
7. **Timing:** Any urgent catalysts, such as lockup expirations, offerings, or earnings dates.
8. **Relationship and contact:** Or a request for anonymity.
9. **Attachments:** Numbered exhibit list.

## Step 5: Quality checklist
- [ ] The complaint is about investor-facing disclosure, not just product dissatisfaction.
- [ ] Facts, opinions and speculation are clearly separated.
- [ ] Every fact has a source, date and attachment.
- [ ] No defamatory or unsupported accusations.
- [ ] No confidential or personal data beyond what's needed.
- [ ] Tone is professional and concise (one to two pages).

## Step 6: Submission guidance
- File via the SEC's online TCR form at sec.gov/tcr.
- Tell the user that whistleblower award eligibility has specific rules (original information, thresholds). They should consult a securities attorney before filing if they might qualify.
- Remind the user to keep copies of everything submitted.
- State plainly that this is drafting help, not legal advice.

## Output format
Return:
1. A short jurisdiction assessment.
2. The completed draft with `[VERIFY]` and `[MISSING]` placeholders.
3. A list of evidence still needed.
