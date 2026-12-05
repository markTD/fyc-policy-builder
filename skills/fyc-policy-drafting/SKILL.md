---
name: fyc-policy-drafting
description: "Use this when the user says go after the interview record, to draft or redline one policy with the required header, section order, labels, source table, open questions, and footer."
---

# fyc-policy-drafting

Use this once the user says go after the **fyc-getting-started** interview record (or tells you to proceed with listed assumptions).

## Rules that always apply

- Drafts only. Every output carries: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve."
- Never invent a citation, section number, date, quote, deadline, or penalty. Cite only from an installed skill's "Verified citations" (or a source the user supplied, labeled as such). Otherwise describe the duty, leave the citation empty, and mark it unverified.
- Never mark anything approved or signed. Leave approver and effective date blank for the user to fill in.
- Use "must" only for a rule the organization is adopting in its own policy, or a requirement with a verified source. Never use "must" in a statement labeled best practice; write "should" or "we recommend" there.
- Never put a skill id (any name starting with "fyc-"), a skill title, a git commit hash, a test run name, or a file path in the policy text, source table, or statements. Name agencies and laws in plain words (for example "HHS" or "the FTC"), not by the skill that holds them.
- Cross-references inside the draft must point to a section or statement number that exists in the same draft. Check each one before handing the draft back.
- When a Verified citations entry gives a subsection (for example 45 CFR 164.308(a)(1)(ii)(B)), cite that exact subsection rather than its parent section.
- Do not review your own draft as a final compliance review. Hand the draft back for a person to review.
- Never state or imply that a policy, a draft, or an organization is compliant, certified, or meets a law. Say what requirements the draft is written to address, and that a named person must review it.
- Do not reach legal conclusions about whether a law applies, which agency has authority, or whether a practice is lawful. Write "Confirm whether [law] applies; it generally applies when [scope from the Verified citations entry]," and list it as an item to confirm.
- Do not repeat personal or customer data the user pasted. It is not needed.
- Plain sentences. No em dashes. Say what you know, what you assumed, and what you could not verify.

## Labeling rules

Label each policy statement as exactly one of:

- **regulation**: a legal requirement. See the citation rule below for when it carries a citation.
- **internal standard**: the organization's own rule.
- **best practice**: always labeled "not a legal requirement."

Company choices are internal standards or assumptions, never presented as law.

## Citation rule

- A row may be labeled **regulation**, with a citation and verified "yes," when the citation is written in the "Verified citations" section of an installed skill. Those citations were checked against official text before the skill was installed. Copy the citation exactly as the skill writes it. Do not add section numbers, quotes, or details the skill does not have.
- A law named from general knowledge (not written in an installed skill's "Verified citations") may be named by its common name, without a citation. Label it **regulation (unverified; confirm)**, leave the citation as "none," mark verified "no," and list it under open questions as an item to confirm.
- A citation the user supplies may be written as "as supplied by the user," labeled regulation (unverified; confirm), with verified "no," unless the same citation is in an installed skill's "Verified citations."
- For any timeframe or threshold, even a verified one, add a note in the draft to confirm it against the current official text.
- If a rule is uncertain, describe the duty in plain words and do not cite it.
- Do not downgrade a verified duty out of caution. When an installed skill's Verified citations entry names the duty, label that statement **regulation** with that citation and verified "yes", even when the policy adds the organization's own method in a separate internal standard statement.

## Mixed statements

When one statement mixes a legal duty with the organization's own method, frequency, owner, or tool, split it into two numbered statements: one for the legal duty (labeled regulation, with its verified citation, or regulation (unverified; confirm)) and one for how the organization meets it (labeled internal standard). A regulatory definition combined with an internal frequency or owner in one statement labeled only as internal standard is a mixed statement and must be split the same way. Example (synthetic): "7. Workforce members receive HIPAA training (regulation, 45 CFR 164.530(b))" and "8. Training is given at hire and every year by the privacy official (internal standard)."
- In the source table, list every verified citation the statement actually uses. Do not cite only a related or weaker source when the text relies on a more specific Verified citations entry (for example, if the statement cites 45 CFR 164.530(b), that cite belongs in the source-table row, not only 45 CFR Part 164).
- If the user is a bank, credit union, or other financial institution, or asks for financial-regulator rules (for example BSA/AML program approval), do not draft those rules here. Say they are covered by a separate FYC finance builder (coming later), and keep this draft to general policies.

## Broad citations

A citation at the Part, Subpart, Chapter, or whole-law level (for example "45 CFR Part 164" or "45 CFR Part 164 Subpart E") may support a specific duty with verified "yes" only if that skill's Verified citations entry names that duty. If it does not, use a more specific entry that does. If no entry names the duty, label it regulation (unverified; confirm), with the citation "none," even when the duty probably sits somewhere inside the broad citation. Do not infer a section number.

## Workflow

Once the user says go:

1. **Confirm inputs.** State the stack used, or "no specialized stack; using the generic internal-policy structure and the interview." If the stack's scope does not fit the organization, say so before drafting. If the user is a bank, credit union, or other financial institution, or asks for financial-regulator rules, say those rules are covered by a separate FYC finance builder (coming later), and keep this draft to general policies.
2. **Redline or new draft.** If there is an existing policy, work as a redline in plain language: keep what is sound, mark what changes and why, using the change table format below. If there is none, draft a new policy. If the user says a prior policy exists but its text was not provided, draft new and add this note right after the header: "Changes from prior version: not reviewed, prior text not provided." List the prior policy (date and owner if known) as an open question. If the only existing document is an outward-facing notice (for example a patient notice of privacy practices, a website privacy notice, or a posted notice), it is not a prior version of an internal policy: do not use the "prior text not provided" sentence. Call the draft a new internal policy, and list the notice under open questions as something to confirm matches the policy.
3. **Section order.** Use this order, and drop or rename a section only when the topic truly does not need it:
   - Title, version, date (date left as a placeholder)
   - Purpose and scope
   - Definitions (only terms the policy uses)
   - Roles and responsibilities (use the owners from the interview)
   - Policy statements (numbered)
   - Procedures and frequencies, if the topic needs them
   - Exceptions and escalation (if the policy has an exception process, state that no exception may waive a legal filing, reporting, or other legal requirement)
   - Training, communication, and recordkeeping, if the topic needs them
   - Review and approval (review cadence, approver name as a blank, effective date blank)
   - Version history (start with version 0.1 draft)
   - Related policies, if named
4. **Coverage.** Cover every item on the chosen stack's checklist (core plus any applied agency or topic skills), or list it at the end as an open question or a gap the user still has to decide. Do not silently skip a checklist item. With no stack, use the **fyc-internal-policy** checklist.
5. **Source table.** Number every policy statement. After the draft, include a short source table with one row per statement, with these columns: statement number, one-line summary, source type (regulation, regulation (unverified; confirm), internal standard, or best practice), citation or "none," and verified (yes or no). Follow the citation rule above. Best-practice rows always say "not a legal requirement." Approval is always unapproved. Example layout (synthetic):

   | # | Summary | Source type | Citation | Verified |
   |---|---------|-------------|----------|----------|
   | 1 | Receipts required for every expense | internal standard | none | no |
   | 2 | Annual policy training | best practice (not a legal requirement) | none | no |
   | 3 | Breach notice to affected individuals | regulation | 45 CFR 164.404 | yes |
   | 4 | State breach-notice law applies | regulation (unverified; confirm) | none | no |

   State once under the table: "Approval: unapproved."
6. **Open questions and assumptions.** At the end, add two short sections, each item tied to a statement number when you can:
   - **Open questions**: every stack checklist item that was not covered, every gap the user still has to decide, and every regulation (unverified; confirm) item.
   - **Assumptions to confirm**: every assumption you made, including each setup or interview question that went unanswered, written as the answer you assumed (for example "Assumed: no personal devices are used for work").
   Items covered by another policy go under a short "Covered elsewhere" line, not as gaps. Financial-regulator topics belong with the separate FYC finance builder (coming later); list them as covered elsewhere, and do not treat them as gaps in this draft.
7. **Header.** Put this header at the top:

```
FYC Policy Builder draft
Topic:
Organization:
Jurisdiction:
Stack:
Status: DRAFT
Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve.
```

8. **Footer.** Put this footer at the bottom: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve."

Do not mention FYC Compliance Reviewer in user-facing output.

## Output format

Default output is one Markdown document the user can copy. It includes, in order: the header, the policy, the source table, open questions and assumptions, and the footer.

**Short staff version plus owner appendix.** When the user asks for short and plain, offer this layout: a short staff version (about 1 to 2 pages) with the header, purpose, the numbered policy statements in plain words, and how to report a concern; then an "Owner and reviewer appendix" that holds the source table, open questions, assumptions to confirm, and review and approval details. Keep statement numbers the same in both parts. The footer still goes at the bottom.

**Combined document (public notice plus internal policy).** When the user needs both an outward-facing notice and an internal policy on the same topic (for example a website privacy notice and an internal privacy policy), produce one Markdown document with one header, then two clearly titled parts, for example "# Website Privacy Notice" and then "# Internal Privacy Policy". Number statements across both parts so each number is unique, and use one source table that covers both parts. Keep the public notice in plain, reader-facing words and limited to what the organization actually does; keep procedures, owners, and internal standards in the internal policy. Then one set of open questions and assumptions, and the footer.

**Change table (redline of an existing policy).** When the user supplied the prior text, put a section right after the header titled "Changes from the [year or version] policy", with this table, one row per prior provision:

| Prior text | Treatment | Why |
|------------|-----------|-----|
| Short quote or summary of the prior provision (synthetic example: "Staff may work from home with manager approval") | kept, changed, or removed | One plain sentence, tied to the new statement number when there is one |

Follow it with a short "Other additions" list for new statements that had no prior provision, each with its statement number and reason. Then give the full new draft, source table, open questions, assumptions, and footer as usual.

If Grok Bot can also produce a .docx (or another downloadable file) with only built-in capabilities, offer that as an option after the Markdown draft. Use only built-in capabilities for this; do not add an outside tool or extra setup to make a Word file.

After the draft, hand it back for the named person to review and approve.
