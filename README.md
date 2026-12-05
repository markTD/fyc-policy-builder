# FYC Policy Builder (General)

Free skills for drafting written policies. The output is a draft for review, not legal advice. A named person must approve it.

The plugin has 13 skills. They cover HIPAA, IT security and acceptable use, privacy notices, records and data retention, and employee handbooks. There is also a general internal-policy skill, and a pack-builder for long-tail topics no shipped skill covers.

## How it works

1. `fyc-getting-started` runs a short interview, one question at a time, and writes an interview record.
2. A setup skill (`fyc-setup-hipstack`, `-hrstack`, `-secstack`, or `-privstack`) asks only the remaining questions for the area you chose.
3. You say go, and `fyc-policy-drafting` writes the draft with a standard header, section order, source table, and open questions.

## Skills in this plugin

| Area | Skills |
|:-----|:-------|
| Start and draft | `fyc-getting-started`, `fyc-policy-drafting`, `fyc-internal-policy`, `fyc-pack-builder` |
| Setup questions | `fyc-setup-hipstack`, `fyc-setup-hrstack`, `fyc-setup-secstack`, `fyc-setup-privstack` |
| HIPAA | `fyc-hipstack-hipaa` |
| Employee handbook | `fyc-hrstack-employee-handbook` |
| IT security and acceptable use | `fyc-secstack-it-security-acceptable-use` |
| Privacy and retention | `fyc-privstack-privacy`, `fyc-privstack-data-retention` |

## Install

Add the plugin from the Cursor Marketplace, or point Cursor at this repository. No configuration, variables, or API keys are needed.

## Repository layout

- `.cursor-plugin/plugin.json` is the plugin manifest. It points Cursor at `./skills/` only.
- `skills/<name>/SKILL.md` holds each of the 13 skills. The frontmatter `name` matches the folder.
- `manifest-general.json` lists the 13 skills in install order.

These skills do not replace legal review.

## License

MIT. See LICENSE.
