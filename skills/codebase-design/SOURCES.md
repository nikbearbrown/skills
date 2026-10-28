# Sources: codebase-design

**This skill is a rewrite, not a copy.** It keeps the vocabulary and principles of the version the others copy (mattpocock/skills codebase-design) and folds in the companion material that version only pointed to: how to treat dependencies when deepening, and how to compare several interfaces. The improve-codebase-architecture skills in the same bundle are a different job (surveying an existing codebase for refactor candidates) and are written up as their own skill.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/codebase-design/SKILL.md) | `skills/engineering/codebase-design/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [dougborg/harness-kit](https://github.com/dougborg/harness-kit/blob/58d9239805b2c2c290c55a180cd3f539c928d802/claude-skills/codebase-design/SKILL.md) | `claude-skills/codebase-design/SKILL.md` | `58d9239805` | Apache-2.0 | Added ideas |
| [mascah/skills](https://github.com/mascah/skills/blob/3490744bd9065a67fbff94a731c7386dfd5057a2/skills/codebase-design/SKILL.md) | `skills/codebase-design/SKILL.md` | `3490744bd9` | MIT | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/codebase-design/SKILL.md) | `skills/codebase-design/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/.optional/codebase-design/SKILL.md) | `skills/.optional/codebase-design/SKILL.md` | `94a3be97d9` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: the eight-term vocabulary (module, interface, implementation, depth, seam, adapter, leverage, locality) with the terms to avoid and the reasons; deep versus shallow; the four principles (depth belongs to the interface, the deletion test, the interface is the test surface, one adapter is a hypothetical seam and two make a real one); the two testability patterns (accept dependencies, return results) and a small surface; and the rejected framings (depth as a line-count ratio, 'interface' meaning only a language keyword, 'boundary' colliding with bounded context).
- **dougborg/harness-kit**: attributing the deep-module idea to Ousterhout and the seam to Feathers; the four dependency categories named in its pointer to DEEPENING.md (in-process, local stand-in, remote but owned, true external); 'typically production and test' as the two adapters; replacing old tests rather than layering new ones; and designing alternative interfaces each under a different constraint.
- **mascah/skills**: prefer the project's own vocabulary and use these terms to explain design; a single implementation can still justify a seam for an unavailable or costly external dependency, judged from observed need; do not invent interchangeable adapters or widen a production interface only to satisfy an internal mock; compare alternatives with caller examples, error handling, constraints, test surface and migration cost; choose the smallest cohesive design; investigation alone does not authorize an unsolicited change.
- **xu91102/claude-everything-Workflow**: the ordered design checks (define caller-visible behavior, find the current seam and what leaks, deletion test, reduce what callers carry, hide policy behind the interface, one test surface, adapter only if something varies, compare at least two interfaces when consequential), the output template, and 'do not implement or persist an architectural decision unless authorized'.
- **rengwu/wayfinder-maps**: pseudocode for the testability examples instead of one language, 'entry points' instead of 'methods', and design-it-twice worded to work with or without parallel workers.

## What was changed

- The description now lists the situations and phrases that trigger it (deep module, shallow wrapper, pass-through layer, where the boundary goes, design it twice) and has a not-for clause. The upstream description ends 'or when another skill needs the deep-module vocabulary', which presumes other skills.
- The links to DEEPENING.md and DESIGN-IT-TWICE.md are replaced by two sections written for this skill. Those files were not in the bundle and were not read. What is known of them comes from one-line pointers in mattpocock/skills, dougborg/harness-kit and the others. So the treatment for each dependency category, and the example constraints for design-it-twice, are new wording and are untested.
- Vocabulary moved into one table; the ASCII box diagrams, the Relationships list and the TypeScript snippets are replaced by the table, the principles and language-neutral pseudocode.
- Added 'This skill is advice; it does not change code unless asked' and 'tests are the user's work': removing redundant old tests after a merge is proposed, with each one named, and done only with the user's agreement.
- Adopted mascah's softening of the one-adapter rule so that the rule is not applied mechanically: a single implementation can justify a seam when it fronts a costly external dependency.
- Kept the project's own domain names and used the strict vocabulary for the shape of the code only (the sources differ on this: mattpocock insists on exact terms, mascah prefers project vocabulary).

## What was dropped

- The Relationships list, the ASCII box diagrams, and the TypeScript code blocks.
- xu91102's pointer back to a central router skill, and its references/ paths.
- pandastack-style frontmatter fields and the 'Native delta' line.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: Appears to be the origin of the codebase-design family: GitHub's history for skills/engineering/codebase-design/SKILL.md lists its first commit on 2026-05-31, and xu91102/claude-everything-Workflow states 'Origin: mattpocock/skills@2ab9580' (a mattpocock/skills commit, dated 2026-07-28). The pinned file links to DEEPENING.md and DESIGN-IT-TWICE.md, which are not in the bundle (they exist in the upstream folder, which was listed but whose files were not read). Its description ends with 'or when another skill needs the deep-module vocabulary'. Its code examples are TypeScript. It requires exact use of its terms, including avoiding 'API'; whether that is helpful on a codebase with its own vocabulary is unclear.
- **dougborg/harness-kit**: A rewrite of the same content in its own words. Links to DEEPENING.md and DESIGN-IT-TWICE.md, not in the bundle. It is the only source that attributes the deep-module idea to Ousterhout in the body and explains why depth is measured as leverage. Its description lists triggering situations.
- **mascah/skills**: Short and cautious. Points to references/discipline.md and an optional 'shaping' helper, neither of which is in the bundle. Its description is one sentence and does not use the vocabulary words a person would type.
- **xu91102/claude-everything-Workflow**: Condensed, with a design-checks list and an output template. Points to references/deepening.md and references/design-it-twice.md, and sends unresolved decisions to skills/using-superpowers/SKILL.md; none are in the bundle. Header says it is adapted 'to this repository's routing and safety gates'.
- **rengwu/wayfinder-maps**: Lives under skills/.optional/. Host-neutral variant: pseudocode and a sentence allowing sequential designs where parallel workers are unavailable. Still links to DEEPENING.md (unchanged line) and DESIGN-IT-TWICE.md, not in the bundle.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **helderberto/agent-skills**: skills/codebase-design/SKILL.md is the mattpocock text with the Relationships section removed, an effort frontmatter field added, and the companion links moved to a references/ folder that is not in the bundle.
- **panda850819/pandastack**: skills/engineering/codebase-design/SKILL.md is a condensed version tracking the mattpocock text closely (glossary, principles, rejected framings), without saying where it came from. Frontmatter has host-specific keys (reads, writes, domain, classification, user-invocable); two lines read 'Native delta' and 'Done when'; the description's not-for clause names skills called review and grill. Nothing was taken.
- **MokeyBytes/capstan**: skills/codebase-design/SKILL.md has the same SHA-256 as CapitalCantrip/quality-gates. Compared with the pinned mattpocock file, a diff shows only punctuation changes (dashes to colons, a few colons to periods). Links to DEEPENING.md and DESIGN-IT-TWICE.md, not in the bundle.
- **CapitalCantrip/quality-gates**: .claude/skills/codebase-design/SKILL.md has the same SHA-256 as MokeyBytes/capstan: the mattpocock text with dashes reworded.
- **the-inconvenience-store/skills**: skills/codebase-design/SKILL.md has the same SHA-256 as the pinned mattpocock file: a byte-identical copy.
- **RollRollRoll/agent-toolkit**: skills/development/codebase-design/SKILL.md is a Chinese translation of the mattpocock text. It was read and checked: it follows the same sections in the same order, including the Relationships and Rejected framings sections. It adds one clause saying a one-adapter seam is only an extra layer of indirection. Links to references/deepening.md and references/design-it-twice.md, not in the bundle.
- **mattpocock/skills**: skills/engineering/improve-codebase-architecture/SKILL.md: the pinned improve file; primary basis of the improve-codebase-architecture skill.
- **rengwu/wayfinder-maps**: skills/.optional/improve-codebase-architecture/SKILL.md: a host-neutral variant of the improve file; used in the improve-codebase-architecture skill.
- **xu91102/claude-everything-Workflow**: skills/improve-codebase-architecture/SKILL.md: a short read-only audit variant; used in the improve-codebase-architecture skill.
- **CapitalCantrip/quality-gates**: .claude/skills/improve-codebase-architecture/SKILL.md: the mattpocock improve text with GLOSSARY.md, reworded dashes and 'Call the Skill tool with' wording; belongs to the improve job, not used.
- **marinvch/Cortex**: skills/improve-codebase-architecture/SKILL.md: the mattpocock improve text with project-specific wiki links and an added closing section; belongs to the improve job, not used.
- **the-inconvenience-store/skills**: skills/improve-codebase-architecture/SKILL.md: same SHA-256 as the pinned mattpocock improve file: a byte-identical copy.
- **mascah/skills**: skills/improve-codebase-architecture/SKILL.md: a short evidence-first variant; used in the improve-codebase-architecture skill.
- **RollRollRoll/agent-toolkit**: skills/development/improve-codebase-architecture/SKILL.md: a Chinese translation of the mattpocock improve text, checked section by section; belongs to the improve job, not used.
