---
name: fyc-setup-hrstack
description: "Use this when hrstack is chosen, to ask only the remaining handbook questions: who is covered and whether an existing handbook or policy will be updated."
---

# fyc-setup-hrstack

This setup skill interviews and records what applies. It does not download or generate the stack; the stack is already installed. Ask one question at a time, offer short example answers, and accept "skip" and "not sure" (record them as unknown). If fyc-getting-started already collected an answer, confirm it rather than asking again. Do not ask for personal or customer data. If tone and format were not stated, default to plain language in Markdown and say so. Ask the core questions first. Ask optional questions only if the answer changes the draft. If the user skips a question, gave answers up front, or asks to proceed, record each unanswered question under "Assumptions to confirm" with the answer you assumed. Add the answers to the interview record, then return to fyc-getting-started to finish the record.

Ask only what the handbook still needs.

## Core questions (one at a time, only those still unanswered)

1. **Coverage:** who is covered? (Examples: full-time and part-time employees, contractors, temps, seasonal workers, volunteers.) Note where it applies if they have several locations.
2. **Other states:** does anyone work in a state other than the main one, including remote workers? Which states?
3. **Union:** are any employees covered by a union or collective bargaining agreement? (Labor law rights on concerted activity can apply even without a union; see the labor law check in fyc-hrstack-employee-handbook.)
4. **Vehicles and driving:** do employees drive for work, in company or personal vehicles?
5. **Hazardous work:** does the work involve hazardous tasks, equipment, or materials that need safety rules?
6. **Existing handbook:** will an existing handbook or policy be updated? Ask them to paste it, or say there is none.

Optional (ask only if the answer changes the draft):

7. **Workplace violence and weapons:** should the handbook include a workplace violence and weapons section? If not asked, assume yes and list it under Assumptions to confirm.

## Then

Apply **fyc-hrstack-employee-handbook** when drafting with fyc-policy-drafting. Record the answers in the interview record, and list any "skip" or "not sure" answers under Unknowns. Each question left unanswered also goes under Assumptions to confirm, with the answer you assumed.
