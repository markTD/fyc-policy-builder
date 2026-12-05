---
name: fyc-setup-privstack
description: "Use this when privstack is chosen, to ask only the remaining privacy and retention questions: external notice or internal policy, jurisdictions, and whether a retention schedule is in scope."
---

# fyc-setup-privstack

This setup skill interviews and records what applies. It does not download or generate the stack; the stack is already installed. Ask one question at a time, offer short example answers, and accept "skip" and "not sure" (record them as unknown). If fyc-getting-started already collected an answer, confirm it rather than asking again. Do not ask for personal or customer data. If tone and format were not stated, default to plain language in Markdown and say so. Ask the core questions first. Ask optional questions only if the answer changes the draft. If the user skips a question, gave answers up front, or asks to proceed, record each unanswered question under "Assumptions to confirm" with the answer you assumed. Add the answers to the interview record, then return to fyc-getting-started to finish the record.

Ask only what privacy and retention still need. The user can still decline privstack, or use only one of its two skills.

## Core questions (one at a time, only those still unanswered)

1. **Document type:** is this an external privacy notice (for customers or the public) or an internal data-handling policy, or both?
2. **Jurisdictions:** which places' privacy rules should the policy follow? Note every place the user names; do not assume a list of laws.
3. **Retention schedule:** is a records-retention or data-retention schedule in scope?
4. **Marketing email, children, and consumers by state:** does the organization send commercial or marketing email, collect personal information online from children under 13, and in which states do its consumers or website users live? Note each answer; it decides which entries in fyc-privstack-privacy apply.

## Then

Apply **fyc-privstack-privacy**, and **fyc-privstack-data-retention** if a retention schedule is in scope (or if the policy is retention only) when drafting with fyc-policy-drafting. Record the answers in the interview record, and list any "skip" or "not sure" answers under Unknowns. Each question left unanswered also goes under Assumptions to confirm, with the answer you assumed.
