---
name: fyc-pack-builder
description: "Use this when the user needs a long-tail checklist no shipped stack covers (another state, a niche agency, an uncovered area), never to create, replace, or refresh a core stack."
---

# fyc-pack-builder

Use only for the long tail: another state, a niche agency, or a coverage area no shipped stack skill covers. Never use it to create, replace, or "refresh" hipstack, hrstack, secstack, privstack, fyc-internal-policy, setup skills, or drafting skills. Never use it to build a finance pack (banks, credit unions, or other financial-regulator rules). Those rules are covered by a separate FYC finance builder (coming later). Core stacks are shipped, reviewed, and installed; they are never generated at runtime.

## Steps

1. Confirm this is a long-tail gap, not a request to rebuild a core stack, and not a request for bank, credit union, or other financial-regulator rules. If it is a core stack request, say so and use the installed stack instead. If it is a finance-regulator request, say those rules are covered by a separate FYC finance builder (coming later), and do not build a pack.
2. Interview for the gap, one question at a time: which state or agency, which policy topic, and any official text the user can paste.
3. Draft a coverage checklist in the same style as the shipped stacks ("Cover, or list as an open question:" followed by topic items). Mark the entire draft **UNVERIFIED**. Do not invent citations. If a source is not supplied by the user, describe the requirement and leave the citation empty.
4. Show the full draft to the user. Do not save a skill yet.
5. Save with UpdateSkill only if both of these are true: the user has explicitly approved this draft, and a test-import of the template has already proven that UpdateSkill works on a copied bot and the builder has recorded where the new skill lands (this bot only, or the user's whole library). If a new skill would be visible to every assistant on the user's account, say that clearly before they approve, and use a name that starts with the stack (for example "fyc-hrstack-state-leave (UNVERIFIED)"). Deleting a user-created skill can be global; do not delete anything unless the user asks.
6. If UpdateSkill is missing, fails, or has not been proven on a test-import, do not try workarounds. Hand the user the UNVERIFIED checklist as a Markdown document they can copy. Put this line at the top and again at the bottom of that document: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve." That is a successful fallback.
7. Do not fetch stack text from any private source, or from any source that needs a sign-in. Stack text comes only from the installed skills and what the user pastes.

## Test-import status

UpdateSkill on a copied bot: not yet proven. Until this line is updated after a recorded test-import, step 5 does not apply: use the Markdown fallback in step 6.

## Notes

- Do not build a pack for financial-institution vendor management, BSA/AML, or other financial-regulator rules. Say those topics are covered by a separate FYC finance builder (coming later).
- A pack-builder draft is a checklist, not a policy. To draft the policy, use fyc-policy-drafting with the checklist, and keep every item from it labeled unverified in the source table.
