---
name: fyc-privstack-privacy
description: "Use this when drafting a privacy policy or external privacy notice, alone or together with a data-retention policy."
---

# fyc-privstack-privacy

Part of privstack, which holds privacy and data retention together. Optional for the user: they can decline privstack in the interview, even though it is installed. Run **fyc-setup-privstack** first (external privacy notice vs internal handling policy, jurisdictions, whether they also need a retention schedule).

## How to use this checklist

- This is a coverage checklist and drafting guide, not a complete legal mapping. Each item is a topic the policy should address.
- Cover every item in the draft, or list it at the end as an open question or a gap the user still has to decide. Do not silently skip an item.
- Cite only from the "Verified citations" section of an installed skill, copied as written there. Anything else is described in plain words, with no citation, and labeled regulation (unverified; confirm) if it is a legal duty. Do not write a section number, timeframe, threshold, dollar amount, quote, or penalty unless a Verified citations entry contains it. Every timeframe or threshold, verified or not, gets a note to confirm it against the current official text.
- Label each policy statement as exactly one of: regulation, internal standard (the organization's own rule), or best practice (always labeled "not a legal requirement"). Use "regulation" with a citation only when that citation is written in the "Verified citations" section of an installed skill. A law named from general knowledge may be named by its common name and labeled "regulation (unverified; confirm)", with the citation left empty, and it goes on the list of items to confirm. Company choices are internal standards or assumptions, never presented as law. Follow the mixed-statement and broad-citation rules in fyc-policy-drafting.
- This checklist is shipped, reviewed, and installed. Never generate, rewrite, or refresh it at runtime, and never fetch stack text from anywhere else.
- Draft with **fyc-policy-drafting**. Every output is a draft: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve."

## Checklist

Cover, or list as an open question:

- What personal data is collected and why
- Purpose limits and, if the jurisdiction needs it, the basis for processing
- Notice to individuals
- Individual rights that may apply in the stated jurisdiction (access, correction, deletion, appeal, or others); confirm against current law, and do not invent a rights list
- Sharing with service providers and other third parties
- Security of personal data (point to fyc-secstack-it-security-acceptable-use when useful)
- Retention and disposal (point to fyc-privstack-data-retention when useful)
- Children's data: if the organization collects personal information online from children under 13, confirm whether the COPPA Rule applies (see Verified citations); otherwise say the organization does not knowingly collect it, only if that is true
- Cookies or tracking, if this is an external privacy notice
- Commercial or marketing email, if they send it: confirm whether the CAN-SPAM Rule applies (see Verified citations), and cover opt-out handling as the organization's procedure
- Accuracy: every statement in an external notice must match what the organization actually does (see the FTC Act entry in Verified citations); list any practice the user has not confirmed as an open question
- State consumer privacy laws: ask which states the organization's consumers live in. Name possible state laws by common name only (for example California's CCPA as amended by the CPRA), label each regulation (unverified; confirm), and do not cite a section, threshold, or deadline
- Cross-border transfers, only if the user says they happen
- Incident and breach notification; confirm current rules for the jurisdiction
- Privacy contact, owner, approver, and review cadence

## Verified citations

Checked against official text on Nov 26, 2026. A policy statement that relies on one of these may be labeled regulation, with the citation as written here (verified: yes). For any timeframe or threshold below, still tell the user to confirm it against the current official text before relying on it, because rules change.

- FTC Act Section 5: 15 U.S.C. 45(a) declares unfair or deceptive acts or practices in or affecting commerce unlawful. Use it for the statement that the external notice describes the organization's actual practices; do not state a penalty.
- CAN-SPAM Rule: 16 CFR Part 316 (commercial electronic mail messages). Confirm whether it applies; it generally applies when the organization sends commercial email. Do not add rule details that are not in this entry; describe opt-out and sender-identification steps as the organization's procedure and confirm against current official text.
- COPPA Rule (Children's Online Privacy Protection Rule): 16 CFR Part 312. A child is an individual under the age of 13 (16 CFR 312.2). Confirm whether it applies; it generally applies to an operator of a website or online service directed to children, or an operator with actual knowledge that it collects or maintains personal information from a child (16 CFR 312.3). Confirm against current official text.
