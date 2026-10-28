# Sources: domain-modeling

**This skill is a rewrite, not a copy.** It keeps the shape of the version the other glossary-and-ADR skills copy (mattpocock/skills): challenge terms against the glossary, sharpen fuzzy words, stress-test with scenarios, check the code, write each term down as it settles, and offer an ADR only when three tests all pass. It adds an Avoid list per term, a place to park unresolved ambiguities, and a rule about what may be written without asking. The other two same-named skills in the bundle are a different job (structure of a data model) and are in domain-model-design.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/domain-modeling/SKILL.md) | `skills/engineering/domain-modeling/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [helderberto/agent-skills](https://github.com/helderberto/agent-skills/blob/9da6f631c6375f9ebc7ee14ffeee4598dc7e446c/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `9da6f631c6` | MIT | Added ideas |
| [dougborg/harness-kit](https://github.com/dougborg/harness-kit/blob/58d9239805b2c2c290c55a180cd3f539c928d802/claude-skills/domain-modeling/SKILL.md) | `claude-skills/domain-modeling/SKILL.md` | `58d9239805` | Apache-2.0 | Added ideas |
| [CapitalCantrip/quality-gates](https://github.com/CapitalCantrip/quality-gates/blob/e4971ea4e5029234851c0c07ed5d018e46063bac/.claude/skills/domain-modeling/SKILL.md) | `.claude/skills/domain-modeling/SKILL.md` | `e4971ea4e5` | MIT | Added ideas |
| [mascah/skills](https://github.com/mascah/skills/blob/3490744bd9065a67fbff94a731c7386dfd5057a2/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `3490744bd9` | MIT | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [marinvch/Cortex](https://github.com/marinvch/Cortex/blob/7287e5f9c4b569641a8950ecf3056864d58fdfd5/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `7287e5f9c4` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: the split between actively changing the model and merely reading a glossary; lazy file creation; single-context versus multi-context layout with a map file; the four in-session behaviours (challenge a term against the glossary, sharpen fuzzy language, stress-test with concrete scenarios, cross-reference the code); update the glossary inline instead of batching; keep the glossary free of implementation detail; and the three-part test for offering an ADR (hard to reverse, surprising without context, a real trade-off).
- **helderberto/agent-skills**: an Avoid list of rejected synonyms for every term, splitting a word that means two things into two named terms and retiring the overloaded one, and the completion condition that every flagged ambiguity is resolved or explicitly parked.
- **dougborg/harness-kit**: follow the repository's existing convention for glossary and ADR locations before using defaults; the GLOSSARY.md and GLOSSARY-MAP.md names; the framing as one precise word per concept used the same way in conversation, docs and code; and a closing 'done when' check. Its description, which lists the situations that should trigger the skill, informed the new description.
- **CapitalCantrip/quality-gates**: the GLOSSARY.md / GLOSSARY-MAP.md file names as the default (its text is otherwise the mattpocock text with CONTEXT renamed and dashes replaced).
- **mascah/skills**: do not silently treat current code as the intended design (ask when a stated definition conflicts with what the code does); the fields of a useful ADR (context, decision, alternatives, rationale, consequences, a condition for reconsidering); link to an ADR from the spec instead of copying its reasoning; routine reversible choices need no ADR.
- **xu91102/claude-everything-Workflow**: the idea that the skill should fire only when terms, entities, invariants, lifecycle or context boundaries actually change, not for ordinary code complexity; the default of not modifying tracked docs merely because the skill triggered (turned into: answer a question about terms without creating files); a glossary entry as one or two sentences with a canonical term and an Avoid list; an ADR that leads with one short paragraph and adds other sections only when they carry information.
- **marinvch/Cortex**: 'an empty glossary is worse than none: it looks maintained' as the reason for lazy creation; the rule that only terms specific to this domain belong in the glossary, however heavily the project uses general programming concepts; infer which context a topic belongs to in a multi-context repository and ask if unclear; the explanation of why each of the three ADR tests matters.

## What was changed

- The description now names what the skill does and lists the phrases a person would type ("what should we call this", two words that mean the same thing, one word that means two things, a glossary or ADR to write). The pinned upstream description is "Use when the user wants to pin down domain terminology or a ubiquitous language, record an architectural decision, or when another skill needs to maintain the domain model". The new one drops the clause about other skills and adds a not-for clause.
- The upstream links to CONTEXT-FORMAT.md and ADR-FORMAT.md are replaced by a short glossary entry shape and a short ADR shape written fresh. Those two companion files were not in the downloaded bundle and were not read.
- The default glossary name is GLOSSARY.md, with an existing convention such as CONTEXT.md winning if the repository has one. The upstream repository itself later changed its convention from CONTEXT.md to GLOSSARY.md (seen in its commit history by title; the title gives no reason). Naming it GLOSSARY.md also avoids confusion with agent-instruction files that mention context.
- Added a 'Writing safely' section: say what was written, do not change a settled definition or an accepted ADR without agreement, supersede an ADR instead of rewriting it, and do not create files when the user only asked a question. The supersede rule and the ask-first-for-changed-definitions rule are additions by the rewrite; none of the sources read states them as written here (xu91102's persistence gate is the nearest).
- Added an Open questions list for ambiguities that cannot yet be resolved (from helderberto's 'explicitly parked'), and an ADR rule to offer first and write only after the user agrees.
- Added a worked glossary entry (Order, Cancellation, an open question). The 'cancellation' and 'account' prompts follow the examples in the mattpocock text; the Order entry and the partial-return scenario are new.
- Replaced the two file-tree diagrams with prose; replaced 'the user' wording consistently; no references to other skills except one pointer to domain-model-design.

## What was dropped

- The two directory-tree diagrams (replaced by prose).
- From marinvch/Cortex: the vault firewall rules, the table separating the vault's context folder from a repository's CONTEXT.md, /install-project, the [[codebase-design]] wiki link and the capability frontmatter, all of which belong to that project.
- From xu91102/claude-everything-Workflow: its router, Spec Gate and grilling-handoff plumbing, the docs/agent-workflow/project-context.md dependency, and the 'do not interview or choose for the user' routing rule.
- From helderberto/agent-skills: the /create-adr and /explain-code routing and the effort frontmatter field. Its omission of the three-part ADR test was not followed; the mattpocock test is kept.
- From mascah/skills: the references/discipline.md pointer and wording tied to its spec and workflow documents.
- The description clause 'or when another skill needs to maintain the domain model'.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: Appears to be the origin of this family. GitHub's history for skills/engineering/domain-modeling/SKILL.md lists its first commit on 2026-05-31, and later commits that change the description (2026-08-13), rename the CONTEXT.md convention to GLOSSARY.md (2026-08-15) and strip em dashes (2026-08-19). Marinvch/Cortex states 'Adapted from mattpocock/skills'. For repositories that state nothing, origin was judged from byte-identical or near-identical text only. The pinned file links to CONTEXT-FORMAT.md and ADR-FORMAT.md, neither of which is in the bundle. It does not say what to do when an inline update would change a definition the user already settled, or an accepted ADR (unclear whether that is deliberate). Its description ends with 'or when another skill needs to maintain the domain model', which presumes other skills.
- **helderberto/agent-skills**: Condensed rewrite. Its frontmatter has an effort field, which is specific to one host. The not-for clause and the body route decisions to /create-adr and explaining code to /explain-code, neither of which is in the bundle, and it does not carry the three-part test for when an ADR is worth writing. Good additions: an Avoid list for each term and an explicit completion condition.
- **dougborg/harness-kit**: Self-contained except that it links to GLOSSARY-FORMAT.md and ADR-FORMAT.md, which are not in the bundle. Its description lists the situations that should trigger it. It ends with a 'done when' check.
- **CapitalCantrip/quality-gates**: Same text as Bossmann007/cursor-kit with CONTEXT.md renamed to GLOSSARY.md throughout (verified by diff). Links to GLOSSARY-FORMAT.md, not in the bundle.
- **mascah/skills**: Very short. Points to references/discipline.md for how to write, which is not in the bundle. Its description is one 'Use when' sentence that names the job but not the phrases a person would type. It is the only source that warns against treating current code as the intended design.
- **xu91102/claude-everything-Workflow**: Rewritten for its own workflow. Depends on docs/agent-workflow/project-context.md, a router and 'Spec Gate', and a grilling handoff, none of which are in the bundle. Its description is a single short sentence. Its default of not modifying tracked docs merely because the skill triggered is the most conservative treatment of file writes among the sources.
- **marinvch/Cortex**: Expanded rewrite tied to its own project: it refers to a vault's context folder and decisions/log.md, /install-project, a [[codebase-design]] wiki link, and CONTEXT-FORMAT.md and ADR-FORMAT.md (which it says are vendored in its own repository but are not in the bundle). The description says it 'runs inside a target repo, not the vault'. Frontmatter includes a capability field.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **rengwu/wayfinder-maps**: skills/domain-modeling/SKILL.md has the same SHA-256 as the pinned mattpocock/skills file: a byte-identical copy.
- **leobbaroni/cockpit**: skills/domain-modeling/SKILL.md has the same SHA-256 as the pinned mattpocock/skills file: a byte-identical copy.
- **the-inconvenience-store/skills**: skills/domain-modeling/SKILL.md differs from the pinned mattpocock/skills file only in the description line (diff shows no other change). Its description matches the current upstream description apart from the file name (CONTEXT.md here, GLOSSARY.md upstream now).
- **Bossmann007/cursor-kit**: skills/domain-modeling/SKILL.md is the-inconvenience-store's text with em dashes replaced by colons and short rewordings; no other change found in the diff. Still uses CONTEXT.md and links to CONTEXT-FORMAT.md, not in the bundle.
- **RollRollRoll/agent-toolkit**: skills/development/domain-modeling/SKILL.md is a Chinese translation of the mattpocock text. It was read and checked: it follows the same sections in the same order (file structure, the in-session behaviours, the three conditions for an ADR). It links to references/context-format.md and references/adr-format.md, which are not in the bundle.
- **xd4o/praxis**: skills/domain-modeling/SKILL.md is a different job: designing a data model or schema from invariants. Used in the domain-model-design skill.
- **elct9620/ai-coding-skills**: skills/domain-modeling/SKILL.md is a different job: domain-driven-design building blocks (entity, value object, aggregate, domain event). Used in the domain-model-design skill.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- oribarilan/97: no license declared

## Same-named skills not read

Listed for this skill but never downloaded or read, so nothing was taken from them. Their license is not the reason.

- Camgineer/cstack: MIT; listed in the bundle's excluded list with no downloaded file (the bundle builder puts skills without a fetched file there), so nothing could be read or taken
