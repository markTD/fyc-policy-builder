---
name: fyc-secstack-it-security-acceptable-use
description: "Use this when drafting an acceptable use, information security, or combined IT policy."
---

# fyc-secstack-it-security-acceptable-use

Part of secstack. Use for acceptable use, information security, or a combined IT policy. Run **fyc-setup-secstack** first for any remaining IT-specific questions (devices, SaaS tools, personal or BYOD laptops, existing IT policy).

## How to use this checklist

- This is a coverage checklist and drafting guide, not a complete legal mapping. Each item is a topic the policy should address.
- Cover every item in the draft, or list it at the end as an open question or a gap the user still has to decide. Do not silently skip an item.
- Cite only from the "Verified citations" section of an installed skill, copied as written there. Anything else is described in plain words, with no citation, and labeled regulation (unverified; confirm) if it is a legal duty. Do not write a section number, timeframe, threshold, dollar amount, quote, or penalty unless a Verified citations entry contains it. Every timeframe or threshold, verified or not, gets a note to confirm it against the current official text.
- Label each policy statement as exactly one of: regulation, internal standard (the organization's own rule), or best practice (always labeled "not a legal requirement"). Use "regulation" with a citation only when that citation is written in the "Verified citations" section of an installed skill. A law named from general knowledge may be named by its common name and labeled "regulation (unverified; confirm)", with the citation left empty, and it goes on the list of items to confirm. Company choices are internal standards or assumptions, never presented as law. Follow the mixed-statement and broad-citation rules in fyc-policy-drafting.
- This checklist is shipped, reviewed, and installed. Never generate, rewrite, or refresh it at runtime, and never fetch stack text from anywhere else.
- Draft with **fyc-policy-drafting**. Every output is a draft: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve."

## Defaults this skill offers

These numbers are not legal requirements and are not thresholds from a law. They are allowed here only as proposed defaults the organization can change. Label each statement that uses one "internal standard (proposed default, adjust)". If the user gives their own number, use it instead.

**Password option (internal standard, proposed default, adjust).** If the user has no password rule, offer this, based on NIST SP 800-63B-4 (see Verified citations), or leave the rule blank with a prompt for the user to decide:

- Passwords used as the only sign-in factor: at least 15 characters
- Passwords used with multi-factor authentication: at least 8 characters
- No forced periodic password changes; require a change when there is evidence a password was compromised
- No composition rules (such as required symbols); check new passwords against a list of common or breached passwords
- Allow long passphrases and spaces

**Data classification (internal standard, proposed default, adjust; 3 tiers).** Unless the user has their own scheme:

- **Public**: approved for anyone (examples: website content, published prices)
- **Internal**: for staff only; low harm if exposed (examples: internal procedures, schedules)
- **Confidential**: limited to people who need it; real harm if exposed (examples: customer or client data, personnel records, financial records, passwords)

Say how each tier may be stored, shared, and disposed of. For how long records are kept, point to fyc-privstack-data-retention.

**Frameworks.** Where no law applies, label controls best practice ("not a legal requirement"). Commonly used frameworks are the NIST Cybersecurity Framework (CSF) 2.0, the CISA Cybersecurity Performance Goals, and the CIS Controls. Name them only as best practice. Cite a law only when one applies and it is written in an installed skill's Verified citations (for example, hipstack); otherwise use regulation (unverified; confirm).

## FTC Safeguards Rule check (before drafting)

Check whether the organization may be a financial institution under the FTC Safeguards Rule (16 CFR Part 314; see Verified citations). Its scope names, for example, tax preparation firms and accountants who complete income tax returns, credit counselors and other financial advisors, non-federally insured credit unions, and investment advisors not required to register with the SEC. If the organization is a bank or a federally insured credit union, say that the federal banking-agency information-security rules are covered by a separate FYC finance builder (coming later). Do not treat the FTC Safeguards Rule as the banking-agency program, and do not draft those agency rules here.

- If it may apply, say: "Confirm whether the FTC Safeguards Rule applies; it generally applies to non-bank financial institutions such as tax preparers." Do not conclude that it does or does not apply.
- If the organization prepares tax returns, also flag the tax-return-information rule and the IRS Written Information Security Plan guidance (see Verified citations): cover use and disclosure of tax return information only for preparing returns unless an exception applies, and offer the IRS WISP publication as a reference for the written plan (best practice, "not a legal requirement"). Do not conclude which exceptions apply; list them as items to confirm.
- When it applies, cover each required element as **regulation** with the citation from Verified citations: a Qualified Individual who oversees the program; a written risk assessment; encryption of customer information in transit over external networks and at rest, or, if the organization determines that encryption in transit or at rest is infeasible, effective alternative compensating controls reviewed and approved by the Qualified Individual (16 CFR 314.4(c)(3)); multi-factor authentication for anyone accessing any information system, unless the Qualified Individual has approved in writing the use of reasonably equivalent or more secure access controls (16 CFR 314.4(c)(5)); an incident response plan; a written report from the Qualified Individual to the board or equivalent at least annually; and notice to the FTC within 30 days of discovering a notification event involving at least 500 consumers.
- Also cover, as regulation with their citations: access controls (314.4(c)(1)); identifying and managing the data, personnel, devices, systems, and facilities that enable the business, according to their importance (314.4(c)(2)); secure development practices for in-house applications that transmit, access, or store customer information, and procedures for evaluating, assessing, or testing the security of externally developed applications used for those purposes (314.4(c)(4)); secure disposal of customer information no later than two years after last use, with the rule's exceptions, and periodic review of the retention policy (314.4(c)(6)); change management (314.4(c)(7)); monitoring and logging of authorized users' activity (314.4(c)(8)); regular testing or monitoring of safeguards (314.4(d)(1)), and continuous monitoring or periodic penetration testing and vulnerability assessments (314.4(d)(2)); if the organization does not have effective continuous monitoring or other systems that detect, on an ongoing basis, changes that may create vulnerabilities, the periodic option is annual penetration testing of information systems based on the risk assessment, and vulnerability assessments at least every six months and whenever material changes or other circumstances may have a material impact on the program (314.4(d)(2)); security awareness training and qualified security personnel (314.4(e)); service provider oversight (314.4(f)); and program evaluation and adjustment (314.4(g)). Use the "notification event" definition in Verified citations (314.2(m)) for the FTC notice statement.
- If the organization holds customer information on fewer than 5,000 consumers, 16 CFR 314.6 exempts only these elements: the written risk assessment (314.4(b)(1)), continuous monitoring or penetration testing and vulnerability assessments (314.4(d)(2)), the written incident response plan (314.4(h)), and the annual report to the board (314.4(i)). Every other element still applies, including the Qualified Individual, encryption, multi-factor authentication, and FTC notice. Ask the user for the count; do not assume it. In the draft, say next to each exempted statement that it is exempt under 314.6 if the count is under 5,000.
- Multi-factor authentication: when the Safeguards Rule applies, write one regulation statement for it (314.4(c)(5)), including the written-approval exception. Do not also write a separate best-practice MFA statement that covers the same systems; fold any extra scope (for example email or remote access) into the internal standard statement that says how the organization meets the rule.
- Put how the organization meets each element (tools, owners, frequencies) in separate internal standard statements.

## Checklist

Cover, or list as an open question:

- Purpose and scope: who is covered, and which systems, accounts, and data
- Acceptable and prohibited use of systems, email, internet, and accounts
- A notice that systems may be monitored, if that is the organization's practice. Do not draft covert monitoring or unrestricted access to personal devices or accounts; offer monitoring of company systems with clear notice, or personal-device access limited to work apps and work data, as the alternative (see the decline rules in fyc-getting-started)
- Account and access management: least privilege, joiner and leaver process, periodic access review
- Authentication and password or passkey rules (as internal standards, unless the user supplies a required standard). Offer the NIST password option above, labeled "internal standard (proposed default, adjust)", or leave the rule blank with a prompt for the user to decide
- Company devices, and personal or BYOD devices if they are used
- Data handling and classification: use the 3-tier classification above by default (point to fyc-privstack-data-retention for retention schedules, and fyc-privstack-privacy when personal data is in scope)
- Email, phishing, and how to report a suspicious message
- Software, unapproved tools, and shadow IT
- Remote access
- Cloud and SaaS use, and who can approve a new tool
- Vendor or third-party access
- Security awareness training: at hire and on a regular cadence the organization picks, including phishing awareness (internal standard)
- Incident reporting: what to report, to whom, and how fast as an internal standard. Default: report the same day, and within 24 hours at most of noticing it, labeled "internal standard (proposed default, adjust)". Use the user's timeframe if they give one. A law or contract may set its own deadline; list that as an item to confirm
- Backup and recovery at a policy level, not a technical runbook
- Consequences of violation
- Security contact, owner, approver, and review cadence

## Verified citations

Checked against official text on Nov 26, 2026. NIST SP 800-63B-4 and the self-assessment resources are guidance, not law, so statements based on them are internal standard or best practice, never regulation. The FTC Safeguards Rule entries are regulation for organizations the rule covers.

- FTC Safeguards Rule (Standards for Safeguarding Customer Information): 16 CFR Part 314. Scope: 16 CFR 314.1(b), which lists examples including tax preparation firms, credit counselors and other financial advisors, non-federally insured credit unions, and investment advisors that are not required to register with the SEC; definitions and examples, including an accountant or other tax preparation service that completes income tax returns: 16 CFR 314.2.
- Tax return information (tax return preparers): a person in the business of preparing, or providing services in connection with preparing, income tax returns, or who prepares a return for compensation, who knowingly or recklessly discloses information furnished for a return, or uses it for any purpose other than preparing or assisting in preparing a return, commits a misdemeanor, subject to the exceptions in the statute and regulations (26 U.S.C. 7216(a); 26 CFR 301.7216-1(a)). Confirm against current official text.
- IRS Publication 5708, Creating a Written Information Security Plan for your Tax & Accounting Practice (Rev. 8-2024): IRS guidance with a sample WISP. It is guidance, not a regulation; the written-plan duty for a tax preparer comes from the FTC Safeguards Rule entries above when that rule applies.
- FTC Safeguards Rule required elements: 16 CFR 314.4, including designating a Qualified Individual (314.4(a)); a written risk assessment (314.4(b)); safeguards including encryption of customer information in transit over external networks and at rest (314.4(c)(3)); if the organization determines that encryption of customer information, either in transit over external networks or at rest, is infeasible, it may instead secure that information using effective alternative compensating controls reviewed and approved by the Qualified Individual (314.4(c)(3)); and multi-factor authentication for any individual accessing any information system, unless the Qualified Individual has approved in writing the use of reasonably equivalent or more secure access controls (314.4(c)(5)); a written incident response plan (314.4(h)); a written report by the Qualified Individual to the board or equivalent, regularly and at least annually (314.4(i)); and notice to the FTC as soon as possible and no later than 30 days after discovery of a notification event involving the information of at least 500 consumers (314.4(j)). Confirm against current official text.
- FTC Safeguards Rule additional elements: access controls (314.4(c)(1)); identify and manage the data, personnel, devices, systems, and facilities that enable the institution to achieve business purposes, in accordance with their relative importance to business objectives and risk strategy (314.4(c)(2)); adopt secure development practices for in-house developed applications used to transmit, access, or store customer information, and procedures for evaluating, assessing, or testing the security of externally developed applications used for those purposes (314.4(c)(4)); secure disposal no later than two years after the last date the information is used in connection with providing a product or service to the customer, unless the information is necessary for business operations or other legitimate business purposes, is otherwise required to be retained by law or regulation, or targeted disposal is not reasonably feasible, plus periodic review of the data retention policy (314.4(c)(6)); change management (314.4(c)(7)); monitoring and logging of authorized users (314.4(c)(8)); regularly test or otherwise monitor the effectiveness of key controls (314.4(d)(1)); for information systems, continuous monitoring or periodic penetration testing and vulnerability assessments (314.4(d)(2)); absent effective continuous monitoring or other systems to detect, on an ongoing basis, changes in information systems that may create vulnerabilities, conduct annual penetration testing of information systems determined each year based on relevant identified risks in accordance with the risk assessment, and vulnerability assessments, including systemic scans or reviews reasonably designed to identify publicly known security vulnerabilities, at least every six months and whenever there are material changes to operations or business arrangements or circumstances the institution knows or has reason to know may have a material impact on the information security program (314.4(d)(2)); security awareness training and qualified information security personnel (314.4(e)); oversee service providers, including contract requirements and periodic assessment (314.4(f)); evaluate and adjust the program (314.4(g)). Confirm against current official text.
- Notification event: acquisition of unencrypted customer information without the authorization of the individual to which it pertains; customer information is considered unencrypted if the encryption key was accessed by an unauthorized person, and unauthorized acquisition is presumed to include unauthorized access to unencrypted customer information unless there is reliable evidence otherwise (16 CFR 314.2(m)).
- FTC Safeguards Rule exception: 314.4(b)(1), (d)(2), (h), and (i) do not apply to financial institutions that maintain customer information concerning fewer than 5,000 consumers (16 CFR 314.6).
- NIST SP 800-63B-4 (Digital Identity Guidelines: Authentication and Authenticator Management, Revision 4, published July 2025). This is federal guidance, not a law for private organizations. Use it only as the basis of a proposed internal standard or a best practice, never as regulation.
