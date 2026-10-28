# Sources: improve-codebase-architecture

**This skill is a rewrite, not a copy.** It is a distinct job from codebase-design: surveying an existing codebase for friction and producing ranked candidates, rather than designing one module. It follows mattpocock/skills' process (scope first, explore for friction, deletion test, candidates with a strength label, then a decision conversation) and makes it read-only, host-neutral and self-contained.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/improve-codebase-architecture/SKILL.md) | `skills/engineering/improve-codebase-architecture/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/improve-codebase-architecture/SKILL.md) | `skills/improve-codebase-architecture/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [mascah/skills](https://github.com/mascah/skills/blob/3490744bd9065a67fbff94a731c7386dfd5057a2/skills/improve-codebase-architecture/SKILL.md) | `skills/improve-codebase-architecture/SKILL.md` | `3490744bd9` | MIT | Added ideas |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/.optional/improve-codebase-architecture/SKILL.md) | `skills/.optional/improve-codebase-architecture/SKILL.md` | `94a3be97d9` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: scoping the scan to where change is landing, using commit history to find hot spots when the user named no direction; reading the glossary and ADRs first; the friction questions; the deletion test; the candidate fields (files, problem, solution, benefits, strength of Strong, Worth exploring or Speculative); a top recommendation; surfacing an ADR conflict only when the friction justifies reopening it; not proposing interfaces before the user picks; and the follow-up loop that keeps the glossary current and offers an ADR when a candidate is rejected for a load-bearing reason.
- **xu91102/claude-everything-Workflow**: framing the work as explicitly read-only; keeping speculative candidates apart from evidence-backed friction; classifying dependency types before recommending a seam; extra friction signs (repeated caller policy, pass-through layers, leaked ordering and error rules); a compact Markdown report by default; never opening a browser silently; and 'do not turn an architecture audit into an unapproved refactor'.
- **mascah/skills**: start from the user's pain point or evidence of repeated change; include keeping the current design as a candidate; an investigation may conclude that no refactor is justified; a request to review does not authorize implementation.
- **rengwu/wayfinder-maps**: host-neutral wording for the exploring worker (use one if the environment supports it, otherwise explore directly), 'if neither a glossary nor ADRs exist, proceed silently', and writing the one-question-at-a-time interview with a recommended answer into the skill instead of calling another skill.

## What was changed

- The description names the job, lists the phrases a person would type (improve the architecture, find refactoring opportunities, where is this too tangled) and has a not-for clause. The upstream description is 'Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick', and the upstream frontmatter sets disable-model-invocation, so it never triggers on its own.
- Made the investigation read-only and the stopping point explicit: it ends with a chosen, designed candidate and does not refactor.
- The report is a compact Markdown list by default. The upstream mandates a Tailwind-and-Mermaid HTML page loaded from CDNs, written to the temp folder and opened with xdg-open, open or start without asking. Now a visual page is optional, written outside the repository, with the absolute path given, and no browser or server is started unless the user asks.
- Replaced the calls to /codebase-design, /grilling and /domain-modeling with a short terms reminder and the interview rules written in place, so the skill stands alone. The HTML-REPORT.md companion is gone.
- Added 'leave it as it is' as a possible candidate and an explicit label for observed cost versus speculation.
- Subagent use is optional rather than required.

## What was dropped

- The HTML report scaffold, the Tailwind and Mermaid CDN instructions, the shell commands for opening a file on each OS, and the badge and before/after card styling.
- Cortex's wiki links, /cortex-install and the 'When the floor is not met' section.
- xu91102's central-router, visual-companion and spec references.
- mascah's optional shaping helper and references/discipline.md.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: Calls three other skills by name (/codebase-design, /grilling, /domain-modeling) and links to HTML-REPORT.md, which is not in the bundle. Sets disable-model-invocation, so it never self-triggers. Tells the agent to write an HTML page that loads Tailwind and Mermaid from CDNs and to open it with an OS command, with no consent step; that is one host's convention and fetches third-party scripts when the page opens. Asks the agent to 'spawn a sub-agent', which not every host has. It says 'Do NOT propose interfaces yet' while each candidate card requires a solution description and a before/after diagram of the deepening; whether that tension is intended is unclear. The scope-first step was added upstream on 2026-07-13 (commit title seen in GitHub history).
- **xu91102/claude-everything-Workflow**: Read-only and consent-aware, but refers to skills/codebase-design, skills/visual-companion, skills/grilling, skills/domain-modeling and a central router, plus skills/codebase-design/references/design-it-twice.md; none are in the bundle.
- **mascah/skills**: Evidence-first and the most cautious about authorizing change. Refers to references/discipline.md and a shaping helper (declared optional); neither is in the bundle.
- **rengwu/wayfinder-maps**: Lives under skills/.optional/. The scope-first YAGNI paragraph is absent, which the upstream added on 2026-07-13, a day after this repository was created; so the file is either an older copy or the paragraph was removed on purpose (unclear). It still links to HTML-REPORT.md, not in the bundle.
- **CapitalCantrip/quality-gates**: Same text as the pinned mattpocock file with GLOSSARY.md, dashes reworded, and 'Call the Skill tool with ...' wording, which is one host's tool name.
- **marinvch/Cortex**: The mattpocock text with [[codebase-design]] wiki links, a references/codebase-design.md path, a capability frontmatter field and a closing section that sends users to /cortex-install. That section also says a weaker setup 'returns generic advice' without giving a basis.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **the-inconvenience-store/skills**: skills/improve-codebase-architecture/SKILL.md has the same SHA-256 as the pinned mattpocock file: a byte-identical copy.
- **CapitalCantrip/quality-gates**: .claude/skills/improve-codebase-architecture/SKILL.md is the pinned mattpocock text with GLOSSARY.md, reworded dashes and 'Call the Skill tool with' wording (verified by diff). Nothing taken beyond what the mattpocock file already gave.
- **marinvch/Cortex**: skills/improve-codebase-architecture/SKILL.md is the mattpocock text with wiki links and an added closing section (see findings). Nothing taken beyond what the mattpocock file already gave.
- **RollRollRoll/agent-toolkit**: skills/development/improve-codebase-architecture/SKILL.md is a Chinese translation of the mattpocock text, checked section by section; its wording tells the agent to call the Skill tool by name, and it points to references/html-report.md, not in the bundle.
- **mattpocock/skills**: skills/engineering/codebase-design/SKILL.md: the pinned codebase-design file; a different job (module design). Used in the codebase-design skill.
- **rengwu/wayfinder-maps**: skills/.optional/codebase-design/SKILL.md: a pseudocode variant of codebase-design; a different job (module design). Used in the codebase-design skill.
- **helderberto/agent-skills**: skills/codebase-design/SKILL.md: a condensed codebase-design; a different job (module design). Read there; not used.
- **xu91102/claude-everything-Workflow**: skills/codebase-design/SKILL.md: a condensed codebase-design; a different job (module design). Used in the codebase-design skill.
- **panda850819/pandastack**: skills/engineering/codebase-design/SKILL.md: a condensed codebase-design; a different job (module design). Read there; not used.
- **MokeyBytes/capstan**: skills/codebase-design/SKILL.md: a near copy of codebase-design; a different job (module design). Read there; not used.
- **CapitalCantrip/quality-gates**: .claude/skills/codebase-design/SKILL.md: a near copy of codebase-design; a different job (module design). Read there; not used.
- **the-inconvenience-store/skills**: skills/codebase-design/SKILL.md: a byte-identical copy of codebase-design; a different job (module design). Read there; not used.
- **mascah/skills**: skills/codebase-design/SKILL.md: a short codebase-design; a different job (module design). Used in the codebase-design skill.
- **dougborg/harness-kit**: claude-skills/codebase-design/SKILL.md: a rewritten codebase-design; a different job (module design). Used in the codebase-design skill.
- **RollRollRoll/agent-toolkit**: skills/development/codebase-design/SKILL.md: a Chinese translation of codebase-design; a different job (module design). Read there; not used.
