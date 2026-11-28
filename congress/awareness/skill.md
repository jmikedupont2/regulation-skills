````markdown
---
name: representative-letter
description: Drafts a constituent letter to a user's U.S. Representative about a consumer-protection issue, such as misleading advertising, unclear billing, or unmet plan limits in a product or service. Use when the user wants to ask their member of Congress to follow up with a federal agency or to consider policy changes. Contains no personal data. Fill in all bracketed fields from the user's own facts.
---

# Representative Letter Drafter

## Purpose
Produce a concise, factual, one-page constituent letter that asks a member of Congress to follow up with an agency and consider clearer consumer protections. The letter works for any consumer, any business and any state.

## Step 1: Find the representative
Send the user to the House's lookup tool:
https://www.house.gov/representatives/find-your-representative

- The user enters their ZIP code to get the representative's name, office addresses and online contact form.
- Tell the user to confirm the current officeholder before sending, because seats change after elections.
- Most offices require a home address to confirm constituency, so recommend the office's web contact form or a mailed letter.
- Do not guess or assume the representative's name, address or party.

## Step 2: Gather inputs
Collect these and mark gaps as `[MISSING]`:
1. The user's name, address, email and phone (used only in the letter header).
2. The company's name and the product or plan.
3. The purchase date, price and amounts charged.
4. The exact advertised claim, with a screenshot or URL and date.
5. What was actually delivered, with dates and measurements.
6. Contact attempts with the company, and their outcomes.
7. Agency complaints already filed (FTC, state agency, CFPB), with dates and reference numbers.
8. The desired outcome: a follow-up inquiry, a policy change, or both.

## Step 3: Scope and verify
- Include only facts the user personally experienced and can document.
- Mark third-party claims (rulings, news, social posts) as `[VERIFY]` until the user confirms them against a primary source.
- Use neutral language. Do not allege intent, fraud or bad motives as fact.
- Leave out stock-market arguments, personal attacks and speculation.
- Never invent details about the user.

## Step 4: Letter template

```
[Your full name]
[Your address]
[Email] | [Phone]

[Date]

The Honorable [Representative's name]
U.S. House of Representatives
[Office address from house.gov]

Re: [Short subject, e.g., Consumer billing and advertising practices of AI software services]

Dear Representative [Last name]:

I am your constituent and a paying customer of [company]. I am writing
about [one-sentence summary of the issue].

What happened. On [date], I purchased [plan or product] at [price],
advertised as [exact claim]. In practice, [what was received, with dates
and amounts]. I contacted the company on [date], and [its response or
lack of one]. I have enclosed [receipts, screenshots, correspondence].

Actions I have taken. I filed complaints with [agency] on [date] and
[agency] on [date]. [Reference numbers if available.]

What I am asking. I respectfully request that your office:
1. Inquire with [agency] about the status of my complaint and request a
   written response.
2. Consider whether current federal law gives consumers clear protection
   in situations like this.
3. Support clearer disclosure requirements for [the relevant practice].

[One or two sentences on why this matters to consumers generally.]

Thank you for your attention and your service. I would welcome a reply
at the contact details above.

Sincerely,
[Signature]
[Printed name]

Enclosures: [numbered list]
```

## Step 5: Quality checklist
- [ ] The representative and address came from the house.gov lookup.
- [ ] The letter fits on one page.
- [ ] Every fact has a date and an attachment.
- [ ] Unverified claims are labeled or removed.
- [ ] The asks are specific, reasonable and within Congress's role (oversight inquiry, legislative consideration).
- [ ] Tone is courteous and professional.
- [ ] Account numbers and card details are redacted from enclosures.

## Output format
Return:
1. The lookup link and a reminder to verify the officeholder.
2. The completed letter, with `[MISSING]` and `[VERIFY]` placeholders.
3. A list of enclosures still needed.

## Notes
- If the user wants casework help with a federal agency, tell them to ask the office for its Privacy Act release form.
- Delete the "Actions I have taken" section if no complaints have been filed yet.
- This is drafting help, not legal advice.
- Pair this skill with `consumer-protection-complaints` for the agency filings.
````
