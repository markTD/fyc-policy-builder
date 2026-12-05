---
name: fyc-setup-secstack
description: "Use this when secstack is chosen, to ask only the remaining IT questions: devices, personal or BYOD use, SaaS tools, and any existing IT or acceptable-use policy."
---

# fyc-setup-secstack

This setup skill interviews and records what applies. It does not download or generate the stack; the stack is already installed. Ask one question at a time, offer short example answers, and accept "skip" and "not sure" (record them as unknown). If fyc-getting-started already collected an answer, confirm it rather than asking again. Do not ask for personal or customer data. If tone and format were not stated, default to plain language in Markdown and say so. Ask the core questions first. Ask optional questions only if the answer changes the draft. If the user skips a question, gave answers up front, or asks to proceed, record each unanswered question under "Assumptions to confirm" with the answer you assumed. Add the answers to the interview record, then return to fyc-getting-started to finish the record.

Ask only what IT still needs.

## Core questions (one at a time, only those still unanswered)

1. **Devices:** what devices do people use for work? (Examples: company laptops, phones, shared workstations.)
2. **Personal or BYOD use:** do people use personal laptops or phones for work? If so, for what (email only, files, client data)?
3. **SaaS tools:** which kinds of cloud or SaaS tools do they use? (Examples: email, file sharing, accounting, chat.) Categories are enough.
4. **Security contact:** who is the security contact people report to? A role is enough.
5. **Client-data duties:** is the organization in a regulated profession or does it hold client data with its own duties (examples: CPA firm, law firm, healthcare, financial services)? Ask too whether it prepares tax returns, gives financial or credit advice, lends, or otherwise offers financial products or services to individuals. If so, the FTC Safeguards Rule may apply (see fyc-secstack-it-security-acceptable-use); note it so the draft covers it, and so the matching stack or open questions can cover the rest.
6. **Existing policy:** is there an existing IT or acceptable-use policy? Ask them to paste it, or say there is none.

Optional (ask only if the answer changes the draft):

7. **Monitoring:** does the organization monitor systems, email, or devices, or want the right to? (Examples: no monitoring, email filtering only, device management.)
8. **New tools:** who approves a new app or SaaS tool before people use it?
9. **Backups:** how are files and systems backed up today, even if informally?

## Then

Apply **fyc-secstack-it-security-acceptable-use** when drafting with fyc-policy-drafting. Record the answers in the interview record, and list any "skip" or "not sure" answers under Unknowns. Each question left unanswered also goes under Assumptions to confirm, with the answer you assumed.
