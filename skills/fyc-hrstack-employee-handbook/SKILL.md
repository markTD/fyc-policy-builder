---
name: fyc-hrstack-employee-handbook
description: "Use this when drafting or updating an employee handbook or a common workplace policy such as conduct, leave, or anti-harassment."
---

# fyc-hrstack-employee-handbook

Part of hrstack. Use for an employee handbook or a common workplace policy (conduct, leave, anti-harassment, and similar). Run **fyc-setup-hrstack** first for any remaining handbook-specific questions (employee vs contractor coverage, existing handbook).

## How to use this checklist

- This is a coverage checklist and drafting guide, not a complete legal mapping. Each item is a topic the policy should address.
- Cover every item in the draft, or list it at the end as an open question or a gap the user still has to decide. Do not silently skip an item.
- Cite only from the "Verified citations" section of an installed skill, copied as written there. Anything else is described in plain words, with no citation, and labeled regulation (unverified; confirm) if it is a legal duty. Do not write a section number, timeframe, threshold, dollar amount, quote, or penalty unless a Verified citations entry contains it. Every timeframe or threshold, verified or not, gets a note to confirm it against the current official text.
- Label each policy statement as exactly one of: regulation, internal standard (the organization's own rule), or best practice (always labeled "not a legal requirement"). Use "regulation" with a citation only when that citation is written in the "Verified citations" section of an installed skill. A law named from general knowledge may be named by its common name and labeled "regulation (unverified; confirm)", with the citation left empty, and it goes on the list of items to confirm. Company choices are internal standards or assumptions, never presented as law. Follow the mixed-statement and broad-citation rules in fyc-policy-drafting.
- This checklist is shipped, reviewed, and installed. Never generate, rewrite, or refresh it at runtime, and never fetch stack text from anywhere else.
- Draft with **fyc-policy-drafting**. Every output is a draft: "Draft for review. Not legal advice. It does not replace review by counsel. State law is out of scope unless a Verified citations entry covers it. A named person must approve."

## At-will check (before drafting at-will language)

1. Ask which state or states the employees work in, if the record does not already say.
2. Tell the user: in the US, at-will employment is the general default, but Montana is an exception. Under Montana's Wrongful Discharge From Employment Act, once an employee finishes the probationary period, an employer generally needs good cause to discharge. Other state rules and exceptions may apply.
3. Ask the user to confirm their state's rules. Until they do, list at-will status as an item to confirm.
4. Draft at-will and "not a contract" language only if it fits the stated jurisdiction, and only as a proposed internal standard. For Montana, do not draft at-will language beyond the probationary period.

## Writing discrimination, harassment, and accommodation statements

- List the protected bases the federal entries in Verified citations name: race, color, religion, sex (including pregnancy, childbirth, or related medical conditions, and, under Bostock v. Clayton County, sexual orientation and gender identity), and national origin (Title VII); disability (ADA); age 40 and over (ADEA); genetic information (GINA); pregnancy, childbirth, or related medical conditions for accommodation (PWFA); race in making and enforcing contracts (42 U.S.C. 1981); and service in the uniformed services (USERRA). Add any state or local bases only as regulation (unverified; confirm).
- In the source table, cite the specific section from Verified citations (for example 42 U.S.C. 2000e-2, 42 U.S.C. 12112, 29 U.S.C. 623, 29 U.S.C. 206(d)), not just the law's name.
- Describe prohibited harassment as a company rule with examples of conduct the organization does not allow. Do not write your own legal test (such as a "reasonable person" standard) or define when conduct becomes illegal.
- Accommodation: the organization provides reasonable accommodation for disability, religion, and known pregnancy-related limitations unless it would cause undue hardship (regulation, with the Verified citations). Do not write that the organization will only "consider" accommodation.
- Coverage: write "Confirm whether [law] applies; it generally applies when the employer has [threshold] employees", using the threshold in Verified citations, rather than concluding that a law does or does not apply.

## Labor law check (NLRA Section 7)

Section 7 of the National Labor Relations Act protects most private-sector employees' right to engage in concerted activities for mutual aid or protection, whether or not there is a union (29 U.S.C. 157), and it is an unfair labor practice for an employer to interfere with, restrain, or coerce employees in exercising that right (29 U.S.C. 158(a)(1)). The Act's definition of employee excludes, among others, supervisors, independent contractors, agricultural laborers, and domestic workers (29 U.S.C. 152(3)).

- Before drafting confidentiality, conduct, civility, social-media, recording, or pay-discussion rules, flag them for review against Section 7. Do not draft a rule that bars employees from discussing their pay, benefits, or working conditions with each other or with others.
- Write confidentiality rules around specific business information (for example customer data, trade secrets, or patient information), not around wages or working conditions.
- Do not conclude that a specific rule is or is not lawful under the NLRA; list it as an item for counsel or the named reviewer to confirm.

## State law items to confirm

FYC Policy Builder v1 has no verified state citations. Name the state and the topic, label each item regulation (unverified; confirm), and do not add a state citation, amount, rate, or deadline. A later state extension can be drafted with fyc-pack-builder. List each item that applies as an open question, unless the user supplies the state rule:

- Paid leave: state paid sick leave, paid family leave, or other required leave
- Final pay: when a departing employee's final paycheck is due, and how unused vacation is handled
- Breaks: required meal and rest breaks
- Minimum wage: state or local minimum wage, which may be higher than federal
- Remote work: whether the state requires reimbursing necessary work expenses for remote employees, and workers' compensation coverage for injuries while working from home
- Any other state or local item the user names

## Checklist

Cover, or list as an open question:

- Who the handbook or policy applies to (employees, contractors, others) and where it applies
- A clear statement that it is a policy document; at-will language and "not a contract" language only if they fit the jurisdiction, and only as a proposed internal standard
- Equal employment, non-discrimination, and anti-harassment
- Disability, religious, and pregnancy-related accommodation: provide reasonable accommodation unless it would cause undue hardship (see Verified citations), plus any state rules as regulation (unverified; confirm)
- Timekeeping, pay, overtime, and breaks (federal FLSA items from Verified citations; state wage and break rules are regulation (unverified; confirm), with the state named)
- Leave: paid time off or vacation, sick leave, and any family, medical, military, jury, or state leave that may apply given size and jurisdiction; confirm eligibility thresholds
- Attendance and job expectations
- Conduct, discipline, and a complaint path
- Workplace safety and how to report a concern
- Confidentiality, conflicts of interest, and use of company property (check confidentiality and pay-discussion wording against the labor law check above)
- Technology and social media (point to fyc-secstack-it-security-acceptable-use if the user also wants a full acceptable-use policy; check social-media rules against the labor law check above)
- Workplace violence and weapons, if the user wants them included
- Non-retaliation
- How the handbook is acknowledged and how updates are communicated
- State law items to confirm (see the list above), listed as open questions unless the user supplies the state rule
- Owner, approver, and review cadence

## Verified citations

Checked against official text on Nov 26, 2026. A policy statement that relies on one of these may be labeled regulation, with the citation as written here (verified: yes). For any timeframe or threshold below, still tell the user to confirm it against the current official text before relying on it, because rules change.

- EEOC coverage: most employers with at least 15 employees are covered by EEOC-enforced laws (20 in age discrimination cases); the Equal Pay Act covers virtually all employers. Confirm against current official text, including how employees are counted.
- Title VII of the Civil Rights Act of 1964, 42 U.S.C. 2000e et seq.: covers employers with 15 or more employees (42 U.S.C. 2000e(b)); prohibits employment discrimination based on race, color, religion, sex, or national origin (42 U.S.C. 2000e-2); requires reasonable accommodation of religious observance and practice unless it causes undue hardship (42 U.S.C. 2000e(j)); prohibits retaliation for opposing discrimination or taking part in a charge or investigation (42 U.S.C. 2000e-3(a)).
- Americans with Disabilities Act (ADA), Title I, 42 U.S.C. 12111 et seq.: covers employers with 15 or more employees (42 U.S.C. 12111(5)); not making reasonable accommodations for known limitations of a qualified individual with a disability is discrimination unless it would cause undue hardship (42 U.S.C. 12112(b)(5)(A)); prohibits retaliation (42 U.S.C. 12203).
- Age Discrimination in Employment Act (ADEA), 29 U.S.C. 621 et seq.: covers employers with 20 or more employees (29 U.S.C. 630(b)); prohibits age discrimination (29 U.S.C. 623); protects individuals who are at least 40 years of age (29 U.S.C. 631(a)).
- Equal Pay Act: 29 U.S.C. 206(d), prohibits sex-based wage discrimination for equal work.
- Genetic Information Nondiscrimination Act (GINA), Title II, 42 U.S.C. 2000ff et seq.: "employer" has the Title VII meaning (42 U.S.C. 2000ff(2)(B), pointing to 42 U.S.C. 2000e(b), 15 or more employees); prohibits employment discrimination because of genetic information (42 U.S.C. 2000ff-1).
- Pregnant Workers Fairness Act (PWFA), 42 U.S.C. 2000gg et seq.: covers employers with 15 or more employees (42 U.S.C. 2000gg(2)); not making reasonable accommodations to the known limitations related to pregnancy, childbirth, or related medical conditions of a qualified employee is an unlawful employment practice unless the accommodation would impose an undue hardship (42 U.S.C. 2000gg-1(1)).
- Harassment: the EEOC treats harassment based on a protected characteristic as a form of employment discrimination under Title VII, the ADEA, and the ADA. Cite the Title VII, ADA, or ADEA entry above for an anti-harassment statement, including age-based harassment under the ADEA. The EEOC harassment page currently carries a notice that it is being reviewed; confirm current EEOC guidance before relying on it.
- Family and Medical Leave Act (FMLA), 29 CFR Part 825: covers private employers with 50 or more employees in 20 or more workweeks in the current or previous calendar year, and public agencies and schools regardless of size. An employee is eligible after 12 months with the employer, at least 1,250 hours in the prior 12 months, and working at a location with at least 50 employees within 75 miles. Confirm against current official text.
- Pregnancy Discrimination Act: Title VII's terms "because of sex" and "on the basis of sex" include pregnancy, childbirth, or related medical conditions, and affected employees are treated the same for all employment-related purposes as others similar in their ability or inability to work (42 U.S.C. 2000e(k)).
- Sexual orientation and gender identity: the Supreme Court held that an employer who fires an individual for being homosexual or transgender violates Title VII (Bostock v. Clayton County, 590 U.S. 644 (2020), No. 17-1618, decided June 15, 2020). Cite it as case law, not a statute section.
- Section 1981: all persons have the same right to make and enforce contracts as is enjoyed by white citizens (42 U.S.C. 1981(a)). Confirm with counsel how it applies to the organization's employment relationships.
- USERRA: a person who is a member of, applies to be a member of, performs, has performed, applies to perform, or has an obligation to perform service in a uniformed service may not be denied initial employment, reemployment, retention, promotion, or any benefit of employment on that basis (38 U.S.C. 4311(a)).
- Break time for nursing employees (PUMP Act, FLSA): reasonable break time and a private place other than a bathroom to express breast milk for 1 year after the child's birth (29 U.S.C. 218d(a)); an employer with fewer than 50 employees is not subject to these requirements if they would impose an undue hardship (29 U.S.C. 218d(c)). Confirm against current official text.
- National Labor Relations Act: employees' Section 7 rights (29 U.S.C. 157); employer interference is an unfair labor practice (29 U.S.C. 158(a)(1)); definition of employee and its exclusions (29 U.S.C. 152(3)). Confirm against current official text.
- Fair Labor Standards Act (FLSA), 29 CFR Chapter V: federal minimum wage, overtime, recordkeeping, and youth employment standards. Covered nonexempt employees get overtime at not less than one and one-half times the regular rate for hours over 40 in a workweek. Records employers must keep: 29 CFR Part 516. Do not write a wage amount; state minimum wages can be higher. Confirm against current official text.
