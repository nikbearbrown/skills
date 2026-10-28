# Sources: domain-model-design

**This skill is a rewrite, not a copy.** It joins two same-named skills that cover one job, designing the structure of a domain or data model, from different depths: xd4o/praxis (invariants first, ownership, make illegal states unrepresentable) and elct9620/ai-coding-skills (entity, value object, aggregate, bounded context, domain event). The glossary-and-ADR skills in the same bundle are a different job and are in the domain-modeling skill.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [xd4o/praxis](https://github.com/xd4o/praxis/blob/6abe4614e98cb9d0cc89086a0e5decd7c5633bf8/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `6abe4614e9` | MIT | Primary basis |
| [elct9620/ai-coding-skills](https://github.com/elct9620/ai-coding-skills/blob/ca5d6fbfe86065b5e6407028acfb65b080bfea56/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `ca5d6fbfe8` | Apache-2.0 | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/domain-modeling/SKILL.md) | `skills/domain-modeling/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |

## What was taken

- **xd4o/praxis**: the order of work (name entities in the domain's own words, state an invariant for every entity, assign lifecycle ownership and cardinality to every relationship, make forbidden states unrepresentable or flag them as runtime-guarded); the point that a foreign key shows reference, not ownership; the red-flags list ('I'll just add the obvious fields', 'it's a simple domain', 'the app layer will catch it'); the report fields; and the library-lending rules used in the worked example (a copy lent to one member at a time, a hold on an available copy).
- **elct9620/ai-coding-skills**: the applicability check for whether a rich model is warranted; the entity versus value-object comparison; aggregate design from a use case to the smallest set that enforces one rule, with a root, and other aggregates referenced by id only; the too-large and too-small sizing signs; reference versus snapshot for data owned by another aggregate; variants of a value object sharing one interface; past-tense immutable domain events; the same real-world thing being different models in different contexts; and the incremental steps for splitting a monolithic model (condensed).
- **xu91102/claude-everything-Workflow**: writing lifecycle as state, event, next state, and keeping unresolved consequential decisions as an explicit list in the output.

## What was changed

- The description keeps the situations xd4o/praxis lists (design the schema, model this domain, what entities do we need) and adds entity-or-value-object, aggregate boundary and 'make illegal states unrepresentable', plus a not-for clause for database-engine choice, glossary work and thin CRUD. The upstream descriptions are 'MANDATORY modeling protocol. You MUST invoke...' (xd4o) and 'Make sure to use this skill whenever the user works on business rules... even for simple CRUD features' (elct9620).
- Removed the mandatory, all-caps and custom HARD-GATE framing. The one gate that mattered is kept in plain words: do not present a model until each step has an answer.
- Joined the two sources into one flow and ordered it so aggregate boundaries come after ownership and before the forbidden-states check.
- Made it language-neutral. The Ruby examples are gone; one worked example (library lending) is a table written for this skill.
- Replaced xd4o's HIGH/MEDIUM/LOW confidence line with 'say which rules rest only on runtime guards, and say plainly if the model is not ready'. The source gives no basis for how the confidence rating is assigned.
- Replaced the box-drawing report tree with a plain list.
- Added a 'Changing an existing model' paragraph: check whether existing rows violate a new rule, propose the change as a plan, and run migrations or alter stored data only when asked. This is an addition by the rewrite; neither source says it. The monolith-splitting steps in that paragraph are elct9620's, condensed.
- States up front that the output is a model, not migrations.

## What was dropped

- All Ruby code (value-object, entity and event classes, polymorphic discount example).
- elct9620's four pass/fail completion tables, the 'Related Skills' and 'Relationship to architecture' sections that point to skills named schema, design-patterns and architecture, the directory-naming guidance (single domain folder versus per-context folders) and its anti-pattern table, the context-mapping pattern table (shared kernel, customer-supplier, published language; only the idea of translating at the edge was kept), and its ASCII diagrams.
- xd4o's Handoff section naming architecture-reasoning, and the EXTREMELY_IMPORTANT and HARD-GATE wrapper text.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **xd4o/praxis**: The description and the Handoff section both route to a skill named architecture-reasoning, which is not in the bundle. It is written in mandatory language (EXTREMELY_IMPORTANT, MANDATORY, 'Do not skip steps. Do not combine steps. Do not summarize') and wraps its checklist in a custom <HARD-GATE> tag, which is not markup most hosts render. The report ends with a HIGH, MEDIUM or LOW confidence rating with a short definition of each but no stated basis; whether that is useful is unclear. Its core order of work (invariants before columns, ownership, forbidden states) is sound and compact.
- **elct9620/ai-coding-skills**: Examples are Ruby only. The 'Related Skills' section sends the reader to skills named schema, design-patterns and architecture, none of which are in the bundle. The description says to use it 'even for simple CRUD features that involve domain invariants', while the body's applicability rubric says thin, CRUD-like domains should keep plain objects; the two pull in different directions (unclear whether deliberate). In its Money example the error message says 'amount must be positive' but the check is 'amount < 0', which allows zero. At about 16.7 KB it repeats the building-block points in a comparison table and again in four pass/fail tables. It also prescribes a directory layout, which is a project convention, not a modeling rule.
- **xu91102/claude-everything-Workflow**: Mixes glossary work and structural modeling, and depends on docs/agent-workflow/project-context.md, a router and Spec Gate, none of which are in the bundle. Only its lifecycle and open-decisions output format was used here; the rest is in the domain-modeling skill.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **mattpocock/skills**: skills/engineering/domain-modeling/SKILL.md: glossary-and-ADR skill that the other copies derive from. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **rengwu/wayfinder-maps**: skills/domain-modeling/SKILL.md: byte-identical copy of the mattpocock file (same SHA-256). A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **leobbaroni/cockpit**: skills/domain-modeling/SKILL.md: byte-identical copy of the mattpocock file (same SHA-256). A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **the-inconvenience-store/skills**: skills/domain-modeling/SKILL.md: the mattpocock text with a different description line. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **Bossmann007/cursor-kit**: skills/domain-modeling/SKILL.md: the mattpocock text with dashes reworded. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **CapitalCantrip/quality-gates**: .claude/skills/domain-modeling/SKILL.md: the mattpocock text with CONTEXT.md renamed GLOSSARY.md and dashes reworded. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **helderberto/agent-skills**: skills/domain-modeling/SKILL.md: condensed glossary skill. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **dougborg/harness-kit**: claude-skills/domain-modeling/SKILL.md: rewritten glossary-and-ADR skill. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **mascah/skills**: skills/domain-modeling/SKILL.md: short glossary-and-ADR skill. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **marinvch/Cortex**: skills/domain-modeling/SKILL.md: expanded glossary-and-ADR skill adapted from mattpocock. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.
- **RollRollRoll/agent-toolkit**: skills/development/domain-modeling/SKILL.md: Chinese translation of the mattpocock glossary text. A different job (naming terms, glossary, ADRs); read, and used in the domain-modeling skill, not here.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- oribarilan/97: no license declared

## Same-named skills not read

Listed for this skill but never downloaded or read, so nothing was taken from them. Their license is not the reason.

- Camgineer/cstack: MIT; listed in the bundle's excluded list with no downloaded file (the bundle builder puts skills without a fetched file there), so nothing could be read or taken
