---
name: consumer-protection-complaints
description: Drafts consumer-protection complaints to the FTC, state consumer agencies (attorney general or division of consumer affairs), and the user's U.S. Representative or Senators. Use when a user wants to report unfair or deceptive billing, advertising, or service practices by a business. For investor-facing disclosure issues, use sec-complaint-drafter instead.
---

# Consumer Protection Complaint Drafter

## Purpose
Produce factual, document-backed complaints for consumer agencies and a companion constituent letter to elected representatives. This skill is general-purpose and not tied to any company or user.

## Step 1: Route the issue
| Issue type | Primary destination |
|---|---|
| Deceptive ads, hidden fees, misleading plan claims, billing for undelivered service | FTC (reportfraud.ftc.gov) and the state consumer agency |
| Bank, credit card, loan, or payment-product issues | CFPB (consumerfinance.gov/complaint) |
| Misleading statements to investors | SEC (see sec-complaint-drafter) |
| Privacy or data misuse | FTC and the state attorney general |
| Systemic or legislative concerns | Elected representative (in addition to the above) |

Look up the user's state agency and representative from their location. Verify current officeholders and contact details with a search, because they change after elections.

## Step 2: Gather inputs
Collect these and flag gaps as `[MISSING]`:
1. The user's name, city, state and ZIP (note that submissions may be public records).
2. The business's legal name and address, from receipts or terms of service.
3. The product, plan or service, the purchase date, and the amounts charged.
4. The exact advertised claim, with a screenshot, URL and date.
5. What was actually delivered, with measurements or logs.
6. Contact attempts with the business: dates, channels and responses.
7. The desired remedy: refund, correction, or disclosure change.

## Step 3: Verify and scope
- Complain only about what the user personally experienced and can document.
- Mark third-party claims (court rulings, news, social posts) as `[VERIFY]` and require a primary source such as a docket or the order itself.
- Use neutral language ("appears misleading", "was not disclosed"). Do not allege intent, fraud or sabotage as fact.
- Exclude speculation, stock-price arguments, and personal attacks.
- Exclude sensitive personal data the agency doesn't need.

## Step 4: Draft the agency complaint
1. **Subject:** The issue in one line.
2. **Business:** Legal name and contact details.
3. **Consumer:** Name, location, plan, and customer-since date.
4. **What happened:** Numbered, dated facts.
5. **Why it is unfair or deceptive:** The advertised claim versus what was delivered, plus any disclosure failure.
6. **Company response:** Contact attempts and outcomes.
7. **Relief requested:** Specific and reasonable.
8. **Attachments:** Numbered exhibits.

## Step 5: Draft the representative letter
- Address it to the correct member, using their district office address and the correct title.
- Open with constituent status and a one-sentence summary of the issue.
- State that complaints were filed, and name the agencies.
- Make up to three specific asks: track the complaints and request agency responses, consider whether current law is clear on the practice, and raise disclosure standards.
- Enclose documentation and give the user's contact details.
- Keep it to one page.

## Step 6: Quality checklist
- [ ] Every fact has a date, a source or an attachment.
- [ ] Opinions and unverified claims are labeled or removed.
- [ ] Tone is professional and concise.
- [ ] The routing is correct (consumer, investor or financial-product).
- [ ] Representative and agency details were verified as current.
- [ ] The same core facts appear in every version.

## Output format
1. A routing recommendation with agency links.
2. The agency complaint, which can be reused for the FTC and the state agency.
3. The representative letter.
4. A list of evidence still needed.

## Notes
- This is drafting help, not legal advice. Suggest a consumer attorney or legal aid for large losses or class-action questions.
- Remind the user that agencies rarely resolve individual disputes directly. Complaints feed investigations and patterns, so the user should also dispute charges with their card issuer where applicable, and fast, because chargeback windows are limited.
- Recommend that the user keep copies of everything they submit.
