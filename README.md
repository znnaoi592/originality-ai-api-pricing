# Originality.ai API Pricing: What API Access Costs, Why It's Enterprise-Only, and What Your Volume Actually Runs (Plans, Per-1,000-Word Math, Limits)

Originality.ai doesn't sell API access on its own. The API is a feature of the Enterprise plan, which costs **$179 a month**, or **$136.58 a month billed yearly at $1,638.96**, and includes 15,000 credits a month that your API calls share with every scan your team runs in the dashboard. On published prices that comes to roughly **$0.119 per 1,000 words** of AI detection on monthly billing, or **$0.091** on yearly, and ticking the plagiarism box doubles it.

Below is the full plan table, the per-1,000-word arithmetic for each model and billing cycle, the limits that decide whether Enterprise actually holds your volume, and how the rate compares with detectors that publish a per-word API price. Most reviews of this product still quote a $30 credit pack that left the pricing page in August 2026, so a chunk of what ranks for this query is out of date.

> **Quick pick:** If you need the API, Enterprise is the only route, and yearly billing drops the per-word cost by about 24% against monthly. 👉 [Start an Enterprise subscription on yearly billing](https://app.originality.ai/signup?plan=prod_Pw7cDouY3goVWj&via=li-wen)

## All three plans as they stand on the pricing page

| Plan | Credits and what changes | Price | Billing | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | One-time trial credits, every tool unlocked, no scan history | $0 | No subscription | [Start free](https://originality.ai/?via=li-wen) |
| **Pro** | 2,000 credits/mo (200K words, AI check only), 30-day history, bulk scan, file upload, extra seats $9.95/mo monthly or $8.62/mo yearly | $14.95/mo, or $12.95/mo yearly ($155.40/yr, listed against $179.40) | Monthly or annual; credits expire at month end | [Get Pro](https://app.originality.ai/signup?plan=prod_Pw7QJzKtu7CUFU&via=li-wen) |
| **Enterprise** | 15,000 credits/mo (1.5M words), **API access**, 1-year scan history, priority support, extra seats $24.95/mo monthly or $19.04/mo yearly | $179/mo, or $136.58/mo yearly ($1,638.96/yr, listed against $2,148) | Monthly or annual; credits expire at month end | [Get Enterprise](https://app.originality.ai/signup?plan=prod_Pw7cDouY3goVWj&via=li-wen) |

The Free card describes its allowance two different ways on the same page, once as a one-time block of words and once as a small daily credit drip in the comparison grid. Read it as a sample rather than a monthly allowance, and don't plan production work around it.

## What 1,000 words costs through the API

Originality doesn't publish this number. You have to combine the plan price with the credit conversion in its help center: 1 credit covers 100 words on the 5.0 model with one check selected, AI detection plus plagiarism costs 2 credits per 100 words, and 5.0 Max costs 10 credits per 100 words. Divide the plan price by its credit allowance and the rate falls out.

| Billing | Cost per credit | AI detection only (1 credit/100 words) | AI + plagiarism (2 credits/100 words) | 5.0 Max (10 credits/100 words) |
| --- | --- | --- | --- | --- |
| Enterprise, monthly ($179) | $0.01193 | **$0.119** | $0.239 | $1.19 |
| Enterprise, yearly ($136.58/mo) | $0.00911 | **$0.091** | $0.182 | $0.91 |
| Pro, monthly ($14.95, no API) | $0.00748 | $0.075 | $0.150 | $0.75 |
| Pro, yearly ($12.95/mo, no API) | $0.00648 | $0.065 | $0.130 | $0.65 |

These are my arithmetic on published prices, not an official rate card. Two things shape the real bill more than the headline rate.

**Partial credits round up.** Each credit covers up to 100 words with one check selected, or 50 words with two. A 1,001-word document with both AI and plagiarism selected costs 21 credits, not 20, because the extra word opens a fresh credit. On a pipeline that pushes thousands of short documents, that rounding is a larger line item than the per-word rate suggests.

**The Max model multiplies everything by ten.** A 3,000-word article costs 30 credits on 5.0 and 300 on 5.0 Max. At monthly Enterprise pricing, one Max pass over a 3,000-word draft is about $3.58. Worth it for a final call on a contested piece, expensive as a default setting on every draft your CMS receives. The help center's credit table was revised in November 2026, and the launch post for 5.0 Max quoted a lower credit rate, so confirm the current figure before you build a Max-heavy budget.

A third-party tracker, AI Detector Index, converts vendor pricing into a common figure and lists Originality.ai at **$0.10 per 1,000 words**. That lands between the yearly and monthly Enterprise rates above because their conversion differs from mine. Use it as a cross-check, not as an official price.

## What $179 a month buys, and where it pinches

The plan gets you the API, 1.5 million words of single-check scanning, a year of scan history, priority support and the whole toolkit: plagiarism, readability, grammar, fact and hallucination checking, guideline checks, bulk scan, the Google Docs extension, the Moodle plugin and an MCP server.

Then come the constraints that a pricing card won't tell you:

**API calls and human scans draw from one pool.** If three editors are spot-checking freelance copy in the dashboard all month, the API has whatever is left of the 15,000 credits. There's no way to ring-fence a budget for automation, so the pipeline competes with the editorial team.

**Credits expire at the end of each month.** Subscription credits, on both Pro and Enterprise, are use-it-or-lose-it. You can't buy a big month, bank the surplus, and spend it on a launch-week batch. Only one-time pay-as-you-go credits ran on a two-year clock, and those are no longer sold at a published price.

**Top-ups happen automatically by default.** The API documentation states that accounts are set to auto-purchase credits when the balance runs low, charged to the card on file. That's a sensible safety net for a live integration and a nasty surprise for a misconfigured loop. The docs themselves recommend lowering request concurrency and adjusting or disabling the top-up threshold.

**Each scan caps at 50,000 words** for AI detection and for plagiarism separately, so a book-length manuscript needs splitting. The API also has a rate limit of 500 requests per minute, which is generous for most editorial pipelines but relevant if you're screening a backlog in one pass.

**There is no middle tier.** Pro tops out at 2,000 credits and the next step is 15,000. A team that needs 5,000 credits and an API key has to buy seven and a half times what it uses.

👉 [See the current Enterprise price and credit allowance](https://app.originality.ai/signup?plan=prod_Pw7cDouY3goVWj&via=li-wen)

## When Pro is the right answer

Pro carries 2,000 credits a month, which is 200,000 words of AI-detection-only scanning, or 100,000 words if you run plagiarism alongside it. A publisher checking 60 freelancer drafts of 3,000 words sits at 180,000 words, inside the AI-only ceiling and over the line the moment plagiarism is switched on. Leave the plagiarism box unticked for routine checks and you roughly double your coverage.

At $12.95 a month on yearly billing, Pro costs about $6.48 per 100,000 words of AI detection. It has no API, no year-long history and only standard support. If a human is doing the clicking, none of that matters.

Seats add up quietly. Three people on Pro cost $34.85 a month on monthly billing, or $30.19 a month on yearly. The same three on Enterprise run to $228.90 monthly. Only pay for the extra seats when those people genuinely need their own logins and scan tags.

👉 [Compare Pro monthly and yearly billing](https://app.originality.ai/signup?plan=prod_Pw7QJzKtu7CUFU&via=li-wen)

## How the API rate compares with vendors that publish one

Originality's per-word cost is high for a detection API, and the gap isn't small. Rates below are as published by each vendor and converted to a per-1,000-word basis where the vendor bills differently.

| Detector | Published API rate per 1,000 words | How it's billed |
| --- | --- | --- |
| AI or Not | $0.005 | Prepaid credits, $5 per million words |
| Phrasly | $0.02 | $100/mo plan including API credits |
| Sapling | ~$0.0275 | Per 1,000 characters, volume discounts |
| Undetectable AI | $0.04 | $29/mo starter with word credits |
| ZeroGPT | $0.042 | Tiered pay-as-you-go |
| Quetext | $0.10 | Prepaid wallet |
| Walter Writes | $0.16 | Monthly quota, $49 for 300,000 words |
| Pangram | $0.50 | Subscription with API |
| Copyleaks | $0.68 | Subscription or enterprise |

For reference, Originality.ai's own computed rate sits at $0.091 to $0.119 depending on billing cycle.

GPTZero is the closest comparison on the editorial side and doesn't publish an API rate at all; its API enquiries go through sales. Its self-serve plans are cheaper per word than Originality's: Premium at $12.99 a month billed yearly covers 300,000 words, Professional at $24.99 covers 500,000, and there's a free tier of 10,000 words a month, which works out to roughly $4.33 per 100,000 words against Originality's $6.48 on yearly Pro. What GPTZero doesn't put on the same credits is plagiarism, readability and fact checking.

That's the trade Originality is selling. You pay a premium per word and, in exchange, one credit pool covers detection, plagiarism and quality checks, and you can buy the API yourself with a credit card instead of booking a sales call. Whether that's worth 10 to 20 times the going rate for detection alone depends on whether you'd otherwise be paying three vendors.

## If client drafts go through the API, read this before you wire it up

**Scan text may be used for training by default.** Originality's policy allows scan content to train its models unless you opt out, and every user can opt out. Personal data isn't used for training, and institutional agreements exclude student scan history from general-purpose model training, though that exclusion is tied to the school opting out, so it needs confirming in the contract. For an agency pushing client manuscripts through an automated pipeline, the opt-out setting belongs on the pre-launch checklist.

**The output is a confidence score, not a percentage of AI text.** A "60% AI" result means the model is 60% confident the text is AI-generated, not that 60% of the words were machine-written. If your pipeline rejects anything above a threshold, you're rejecting on confidence, and the threshold needs a human review step behind it.

**Light AI editing counts as AI.** The vendor's own false-positive guidance says lightly AI-edited human writing can score as a positive. Short text is less reliable too; the company recommends at least 100 words. A 40-word product description is not a fair test.

**Non-native English writing gets flagged more often.** A 2023 study in *Patterns* (Liang et al., arXiv 2304.02819) found commonly used GPT detectors misclassified non-native English essays at substantially higher rates than native ones. Anyone automating decisions about human writers should route borderline scores to a person, especially when the writer's first language isn't English.

## Picking by volume, and what to check before you pay

- **A handful of checks a week, done by hand:** use the free trial credits, then buy one month of Pro. Don't commit to a year to evaluate a detector.
- **Steady human review under 200,000 words a month (100,000 with plagiarism):** Pro on yearly billing at $12.95 a month. Add seats only for people who need their own login.
- **Any automated pipeline:** Enterprise, because there's no other way to get a key. Yearly billing saves $509 against monthly over twelve months, but it's $1,638.96 charged upfront.
- **Detection as a cheap commodity filter at very high volume:** the vendors in the table above charge a fraction of Originality's per-word rate. You'd be giving up the bundled plagiarism and quality tools and the 5.0 Max model.

Two things to confirm before you enter card details. All fees are non-refundable under the terms, and cancelling a monthly subscription only stops the next renewal; the credits you already paid for stay usable until the end of that billing month. And the annual Enterprise charge is billed once, in full, so a team that cancels in month three has paid for the year.

If your volume and your automation plans both point at Enterprise, set the auto top-up threshold before the first batch job runs rather than after.

👉 [Open the Enterprise signup page and check the yearly total](https://app.originality.ai/signup?plan=prod_Pw7cDouY3goVWj&via=li-wen)
