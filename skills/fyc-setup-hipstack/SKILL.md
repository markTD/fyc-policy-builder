---
name: fyc-setup-hipstack
description: "Use this when hipstack is chosen, to ask only the remaining HIPAA questions: care setting, covered entity or business associate, and any existing notice of privacy practices."
---

# fyc-setup-hipstack

This setup skill interviews and records what applies. It does not download or generate the stack; the stack is already installed. Ask one question at a time, offer short example answers, and accept "skip" and "not sure" (record them as unknown). If fyc-getting-started already collected an answer, confirm it rather than asking again. Do not ask for personal or customer data. If tone and format were not stated, default to plain language in Markdown and say so. Ask the core questions first. Ask optional questions only if the answer changes the draft. If the user skips a question, gave answers up front, or asks to proceed, record each unanswered question under "Assumptions to confirm" with the answer you assumed. Add the answers to the interview record, then return to fyc-getting-started to finish the record.

Ask only what HIPAA still needs.

## Core questions (one at a time, only those still unanswered)

1. **Care setting:** what kind of care or service is this? (Examples: primary care clinic, dental office, therapy practice, billing company.)
2. **Role under HIPAA:** is the organization a covered entity, a business associate, both, or not sure?
3. **Notice of privacy practices:** covered entities only (skip for a business associate only). Do they have an existing notice of privacy practices (NPP), and is it current? Ask them to paste it, or say there is none.
4. **Business associate agreements:** do they work with business associates (vendors that handle PHI for them), and are business associate agreements (BAAs) in place with each? For a business associate, ask instead about its contracts with covered entities and with any subcontractors that handle PHI. Only the categories are needed, not names or data.

## Then

Apply **fyc-hipstack-hipaa** when drafting with fyc-policy-drafting, using its covered entity / business associate branch for the role answer. Record the answers in the interview record, and list any "skip" or "not sure" answers under Unknowns. Each question left unanswered also goes under Assumptions to confirm, with the answer you assumed.
