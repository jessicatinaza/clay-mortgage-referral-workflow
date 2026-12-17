# Clay Referral Partner Workflow for Mortgage

**Watch the walkthrough:** [Loom video](https://www.loom.com/share/e50b516e17c04e6591b447ff9d46df5d)

**Full write-up (PDF):** [write-up.pdf](write-up.pdf)

**Update (Dec 17):** Rebuilt the workflow with Clay's Agent and compared the two approaches. See "Comparing with Clay's Agent" in the write-up.

![Pipeline](workflow.png)

## Summary

I built a Clay workflow that turns a neighborhood of real estate companies into a short list of referral partners for a mortgage loan officer, each with a verified work email and a personalized outreach draft. It produced **15 partners from 93 scouted companies for 67 data credits, about 4.5 credits per partner**, including all testing and reruns.

I spent over three years as a mortgage loan officer, most recently as a Senior Mortgage Loan Officer, and had never used Clay before this project. The workflow uses Clay for sourcing, enrichment, AI scoring and drafting, and Claude Code with the Clay plugin for scouting before any credits were spent.

| Result | Number |
| --- | --- |
| Companies scouted (Lower East Side and Lower Manhattan) | 93 |
| Residential sales brokerages kept | 11 |
| Referral partners selected | 15 |
| Work emails found | 15 of 16 (the miss had left her firm) |
| Data credits used, all steps | 67.0 |
| Data credits per partner | 4.47 |

## The use case

Loan officers win purchase business through real estate agents, and finding the right agents by hand takes hours of searching, reading bios and guessing at emails. I built the system I wished I'd had when I was building realtor partnerships through open houses and cold calls.

I targeted referral partners rather than consumers on purpose. Clay is strongest on professionals and companies, and consumer mortgage data is now tightly restricted: since March 2026, credit bureaus can no longer sell mortgage trigger leads except in narrow cases.

**The Sales-Assist angle:** this is the kind of use case a five-person mortgage brokerage could adopt. It also expands: the same two tables, with a different search and scoring prompt, find real estate attorneys, CPAs or financial planners. One use case becomes a template, which is how a small customer grows into more Clay.

## How it works

*Chart: 93 scouted companies narrowed to 15 referral partners (Clay tables and scouting CSV · Dec 15 to 16, 2026)*

The workflow runs cheap filters first and spends credits only on rows that pass them:

1. **Scout before spending (0 credits).** Claude Code with the Clay plugin ran company searches by ZIP. The Lower East Side alone had only 9 candidates, so I widened to ZIPs 10009, 10003 and 10013 on purpose.
2. **Table 1, brokerages.** I imported the cleaned list. An AI column classified each firm from its own website (0.1 credits a row), another read team pages for headcount, and formulas set the tier and a Keep flag.
3. **Table 2, people.** Find People at the 11 kept firms, with a title filter and at most 5 per firm. The three one-person firms' principals were added by hand.
4. **Partner fit.** An AI column scored each person from 0 to 100 using only their headline and summary, with web browsing off (0.1 a row). Anyone at 60 or above was selected, plus each firm's best contact.
5. **Work email.** Clay's 11-provider waterfall, run only on selected people.
6. **Agent research.** AI read each person's bio and listing pages for a current listing, price range, property mix and neighborhoods.
7. **Outreach draft.** AI picked one verified hook and one offer, quoted its source, and flagged rows it couldn't support. I reviewed only those exceptions.

## Judgment calls that shaped the build

Most of the value came from checking results and changing course, not from the first version of any column.

- **The raw data couldn't separate brokers.** Every scouted company came back with the industry "Real Estate", with developers and single buildings mixed in. I built a classifier that reads each firm's own website. Checked by hand, it had no false positives; its one miss was a site it couldn't load.
- **"Unknown" is not "no".** Five firms had sites that were down or blocked bots. I checked them myself instead of dropping them, and kept one solo LES agent the AI couldn't read.
- **A number field can't say "unknown".** The team-size AI returned 0 when a firm had no roster, so the tier formula treats 0 as unknown rather than as a tiny firm.
- **Rules with a stated exception.** Large firms are excluded, but I kept Casa Blanca (200+ agents) because it recruits new agents and supplies them with mostly first-time-buyer leads. New agents with first-time buyers need a lender they can rely on. The known risks: new agents close fewer deals, and a lead-supplying brokerage may already favor a lender.
- **Checking a count that mattered.** A first pass counted 5 agents at REAL New York from its leadership page. A rerun found the full roster of about 120, which I confirmed on the site, and the firm moved from boutique to large.
- **Fixing my own scoring prompt.** The first version had no starting score and selected 2 of 10 people. The second let luxury agents through. Raising the luxury penalty and turning off web browsing gave sensible picks at a quarter of the cost.
- **A data-freshness catch.** The email waterfall's one miss was an agent who no longer appeared on her firm's roster, though LinkedIn still listed her there. I swapped in a current agent.
- **AI research isn't repeatable.** Reruns of the listing research found more on some rows and less on others as sites loaded or blocked. I ran it once and let the email step handle thin data, rather than tuning each row by hand.
- **Every claim traced to its source.** The email AI quotes the fact behind its hook. That caught a detail one AI step had summarized and the next step had treated as fact.
- **Loan options tied to loan limits, not to "luxury".** The email picks loan types from the listing price against the county limit ($1,249,125 in New York County for 2026, $1,283,100 for 2027), since jumbo depends on the loan amount and the down payment.

## Cost

*Chart: Finding work emails was the biggest single cost (Clay usage history and credits log · Dec 15 to 16, 2026 · includes all tests and reruns)*

The email waterfall averaged about 1.2 credits per person against a quoted 0.6, because it pays for each provider it tries; one 2-row run for hard-to-find people cost 6.1 credits. Two choices kept the rest low: AI reading team pages instead of company enrichment (0.1 to 1 credit a row against 6), and turning off web browsing for scoring, which cut one 10-row run from 4.4 credits to about 1.

## Compliance choices

Mortgage marketing is regulated, so these choices were built into the workflow rather than left to the sender:

- **No consumer data.** The workflow targets licensed professionals at their work emails. It uses no credit data and no trigger leads, which credit bureaus can no longer sell for mortgage inquiries except in narrow cases since March 2026.
- **No rates, payments, loan terms or promises of approval** in any draft. Those can trigger advertising disclosure rules, and approval can't be promised.
- **Only real products.** The offers are limited to loan types the sender can actually provide.
- **Value, never referral fees.** RESPA prohibits paying for mortgage referrals, so every offer is a service to the agent's buyers.
- **A human reviews before anything is sent.** Nothing goes out automatically. The sending tool adds the signature, NMLS ID and an opt-out line.

## How this scales for a customer

A larger plan should widen how many firms and areas a customer covers, not how many people they contact at each firm. Two or three well-chosen contacts per brokerage is good practice on any plan: more costs credits and annoys the office.

What I'd add for a customer, based on the limits I actually hit:

- **Exclusion filter.** My plan couldn't exclude companies already found, so repeat results used search quota. With it, each new search returns only new firms.
- **Scheduled runs and signals.** Re-check agents monthly and move one up when they post a listing in the loan officer's price range, instead of running a one-time list.
- **CRM sync.** Send approved partners and drafts straight into the loan officer's CRM instead of a review sheet.
- **Automated rules I'd add at volume:** confirm each contact appears on the firm's current agent page before paying for an email; for one-agent firms, take the principal from the team page instead of people search; and pick each firm's top contact with a lookup, so the per-firm rule needs no hand checks.
- **Exception review, not row-by-row review.** The AI chooses hooks and flags what it can't support. A person reads only the flagged rows, which stays manageable at 1,000 partners.

## What I'd build next

1. **A second partner type from the same template: real estate attorneys.** New York is an attorney state, so buyers' lawyers are asked "who should I use for financing?" on nearly every purchase. CPAs and financial planners come next, since they see refinance and home-equity needs early. Scouting already surfaced related firms, such as an appraisal company and a mortgage-adjacent capital firm. The build is a copy of both tables with a new search, research prompt and scoring.
2. **Listing alerts.** Re-check agents who just missed the cutoff each month, and move one up with a fresh draft when they post a listing in the price range.
3. **Sorting opted-in borrower leads.** A form where people choose to sign up, with Clay sorting them into purchase, refinance or home equity and drafting a quick reply.


![Cost](cost.png)
![brokerage_table](table1.png)
![agent_table](table2.png)
