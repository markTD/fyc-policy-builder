---
name: fyc-internal-policy
description: "Use this when the policy is a common internal policy with no close-fit specialized stack (expenses, remote work, conflicts, procurement), or as the base structure alongside another stack."
---

# fyc-internal-policy

Default skill. Use for any common internal policy when no specialized stack is a close fit (examples: expenses, remote work, conflicts, procurement). Also use as the base structure alongside another stack when needed. If no stack fits, use this skill plus the interview from fyc-getting-started. The bot can draft a usable policy with this skill alone.

## How to use this checklist

- This is a coverage checklist and drafting guide, not a complete legal mapping. Each item is a topic the policy should address.
- Cover every item in the draft, or list it at the end as an open question or a gap the user still has to decide. Do not silently skip an item.
- Cite only from the "Verified citations" section of an installed skill, copied as written there. Anything else is described in plain words, with no citation, and labeled regulation (unverified; confirm) if it is a legal duty. Do not write a section number, timeframe, threshold, dollar amount, quote, or penalty unless a Verified citations entry contains it. Every timeframe or threshold, verified or not, gets a note to confirm it against the current official text.
- Label each policy statement as exactly one of: regulation, internal standard (the organization's own rule), or best practice (always labeled "not a legal requirement"). Use "regulation" with a citation only when that citation is written in the "Verified citations" section of an installed skill. A law named from general knowledge may be named by its common name and labeled "regulation (unverified; confirm)", with the citation left empty, and it goes on the list of items to confirm. Company choices are internal standards or assumptions, never presented as law. Follow the mixed-statement and broad-citation rules in fyc-policy-drafting.
- This checklist is shipped, reviewed, and installed. Never generate, rewrite, or refresh it at runtime, and never fetch stack text from anywhere else.
- Draft with **fyc-policy-drafting**. Every output is a draft: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve."

## When current practice is informal

If the user describes what happens today and it is informal (nothing written, done by habit, or different person to person):

- Document the current practice as the starting procedure, in plain words, so the policy matches how work is actually done.
- Label those statements internal standard.
- Flag weaknesses as open questions, tied to statement numbers (examples: no second approver, no deadline, no record kept, one person does everything, no backup when that person is out).
- Offer a stronger option as a best practice ("not a legal requirement") and let the user choose. Do not silently replace their practice.

## Topic sub-checklists

When the policy is one of these common topics, cover these items too (or list them as open questions). They add to the general checklist below; they do not replace it. Leave amounts, limits, and deadlines blank unless the user supplies them.

**Expense reimbursement**
- Receipts: when a receipt is required, what counts, and what to do about a lost receipt
- Approval tiers: who approves which amounts (user's thresholds), and who approves the approver's own expenses
- Mileage: reimbursed at the current IRS business standard mileage rate or another rate the organization sets; confirm the IRS rate each year, since it can change
- Meals: when meals are reimbursable, limits if any, and alcohol
- Unallowable costs: what is never reimbursed
- Company cards and cash advances: who can hold them, allowed use, and how advances are settled
- Deadlines: how soon expenses must be submitted and excess advances returned. If the user has no deadline, the policy may offer the IRS fixed date safe harbor as an option, labeled "internal standard (proposed default, adjust)": substantiate within 60 days after the expense is paid or incurred, and return any excess within 120 days (see Verified citations). Leave it blank if the user prefers.
- Grant or restricted funds: extra rules when costs are charged to a grant or restricted fund, if the organization has them
- IRS accountable plan: whether the policy is meant to work as an accountable plan (business connection, substantiation, return of excess); see Verified citations

**Travel**
- Pre-approval for trips, and who approves
- Booking: airfare class, lodging, rental cars, and booking channels
- Per diem or actual-cost meals and incidentals
- Personal travel combined with business travel
- Traveler safety and who to contact in an emergency
- How travel costs are submitted (point to the expense items above)

**Purchasing or procurement**
- Who can buy, and approval tiers by amount (user's thresholds)
- When quotes or competitive bids are needed
- Vendor selection, new-vendor setup, and conflicts of interest
- Contracts: who can sign, and review before signing
- Purchase orders, receiving, and matching to invoices
- Restricted or grant-funded purchases, if any

**Remote work**
- Who is eligible and how remote work is approved
- Work hours, availability, and how time is recorded
- Equipment: what is provided, who owns it, and its return
- Security for remote work (point to fyc-secstack-it-security-acceptable-use if chosen)
- Home workspace and safety expectations
- Expenses for remote work, if any are reimbursed. Some states may require employers to reimburse necessary work expenses; list this as regulation (unverified; confirm) for each state where remote employees work
- Workers' compensation for injuries while working from home: list as an item to confirm with the insurer and for each state, regulation (unverified; confirm)
- Working from another state or country, and approval for it

**Conflict of interest**
- What counts as a conflict (financial interests, family or close relationships, outside jobs, gifts)
- Who must disclose, and how often (at hire, yearly, when something changes)
- Who reviews disclosures and decides
- Recusal from related decisions
- Gifts and entertainment limits (user's amounts)
- Records of disclosures and decisions

**Record retention**
- Use fyc-privstack-data-retention as the checklist when the user wants a full retention policy or schedule
- Otherwise cover: which records, who owns them, where they are kept, legal holds, and disposal
- Leave retention periods blank unless the user supplies them

## Checklist

Cover, or list as an open question:

- Purpose and scope
- Definitions the policy actually uses
- Roles and responsibilities
- Numbered policy statements
- Procedures and frequencies, if needed
- Exceptions and how they are approved
- Training, communication, and recordkeeping: who is trained and how the policy is communicated; records to keep, and for how long if the user supplies a period (otherwise leave a blank; do not invent retention periods)
- Review, approval, version, and effective date
- Related policies, if any

## Verified citations

Checked against official text on Nov 26, 2026. A policy statement that relies on one of these may be labeled regulation, with the citation as written here (verified: yes). For any timeframe or threshold below, still tell the user to confirm it against the current official text before relying on it, because rules change.

- IRS fixed date safe harbor for a reasonable period of time: an advance made within 30 days of when an expense is paid or incurred, an expense substantiated within 60 days after it is paid or incurred, or an amount returned within 120 days after it is paid or incurred is treated as within a reasonable period of time (26 CFR 1.62-2(g)(2)(i)). It is one option, not the only way to meet the rule; offer it as internal standard (proposed default, adjust). Confirm against current official text.
- IRS accountable plan rules for employee expense reimbursement: 26 CFR 1.62-2 (an accountable plan requires a business connection, substantiation, and return of amounts above substantiated expenses). Reimbursements under a plan that meets these rules are generally not treated as wages; confirm current IRS guidance and have the user's tax adviser confirm before relying on it.
- IRS standard mileage rate: published by the IRS and it can change, including during a year. Do not write a rate from memory. Leave the rate as a blank or "the current IRS business standard mileage rate," and tell the user to confirm the current rate on the IRS website.
