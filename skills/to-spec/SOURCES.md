# Sources: to-spec

**This skill is a rewrite, not a copy.** This family holds two kinds of skill that end in the same kind of document: a spec written from a conversation that has already settled the plan (mattpocock/skills and its variants), and PRD generators that interview the user from a rough idea (three independent sources). The rewrite keeps the synthesis approach of the first kind, with its test-seam step and template, and takes from the others the habits that make a requirements document usable: observable acceptance criteria, an explicit out-of-scope list, open questions with a default and a cost to reverse, and the rule not to invent numbers, metrics or technology choices. It saves a Markdown file by default and publishes to a tracker only when asked.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/to-spec/SKILL.md) | `skills/engineering/to-spec/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/.optional/to-spec/SKILL.md) | `skills/.optional/to-spec/SKILL.md` | `94a3be97d9` | MIT | Added ideas |
| [panda850819/pandastack](https://github.com/panda850819/pandastack/blob/a757507ec67b32626dd3397484c74cbfa42ad26c/skills/productivity/to-spec/SKILL.md) | `skills/productivity/to-spec/SKILL.md` | `a757507ec6` | MIT | Added ideas |
| [mascah/skills](https://github.com/mascah/skills/blob/3490744bd9065a67fbff94a731c7386dfd5057a2/skills/to-spec/SKILL.md) | `skills/to-spec/SKILL.md` | `3490744bd9` | MIT | Added ideas |
| [GangJaeYu/harness_loop_full_korean](https://github.com/GangJaeYu/harness_loop_full_korean/blob/72e5abd6c09e07702c74f970574cea1b4a68c08f/skills/prd-generator/SKILL.md) | `skills/prd-generator/SKILL.md` | `72e5abd6c0` | MIT | Added ideas |
| [jamesrochabrun/skills](https://github.com/jamesrochabrun/skills/blob/2482c176372299c92af01f8414a67172f324e8db/skills/prd-generator/SKILL.md) | `skills/prd-generator/SKILL.md` | `2482c17637` | MIT | Added ideas |
| [ognjengt/founder-skills](https://github.com/ognjengt/founder-skills/blob/a45931cad934dc6243a68f905485467935a4ad9a/skills/prd-generator/SKILL.md) | `skills/prd-generator/SKILL.md` | `a45931cad9` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: synthesising the conversation and codebase into a spec without a new interview, using the project's vocabulary and respecting its decision records, choosing the test seams (existing before new, highest practical, as few as possible) and checking them with the user, and the template sections: problem statement, solution, user stories, implementation decisions without file paths or code, testing decisions, out of scope, further notes. Also the exception for a prototype snippet that pins a decision down better than prose.
- **rengwu/wayfinder-maps**: defining a seam as a public interface where behaviour can be observed without reaching inside, proceeding silently when no glossary or decision records exist, reusing the existing folder for an effort that already has one, and telling the user the path.
- **panda850819/pandastack**: the ordered preference for test seams (existing end-to-end or behavioural contract, existing public boundary, focused unit, new harness only when needed), requiring every factual claim to trace to the conversation or inspected repository with unresolved facts listed separately, searching for an existing spec before creating one, showing the full draft and asking once before publishing, creating exactly one issue and reading it back to verify, and creating no child tickets.
- **mascah/skills**: asking only about a consequential gap that cannot be stated honestly as an open question, exposing unresolved meaning instead of inventing it, updating the existing canonical spec when scope changes, and the rule that saving a spec does not publish it, create tickets or apply readiness labels.
- **GangJaeYu/harness_loop_full_korean**: observable acceptance criteria with at least one failure path and numbers where numbers are needed, one check per line, the test for separating a constraint from a technology choice (would swapping it still keep the promise to the user), and open questions that each carry a default and the cost of reversing it. This source is in Korean; I read its opening, steps 1 to 4 and the headings, and did not read steps 5 to 8 in full.
- **jamesrochabrun/skills**: an explicit out-of-scope section to prevent scope creep, avoiding vague words, and the optional stakeholder-facing sections (personas, success measures, dependencies, risks, timeline) for a PRD aimed at product readers.
- **ognjengt/founder-skills**: asking only for what the input does not already answer, requiring testable acceptance criteria for every feature, preferring specific numbers to vague terms, and recording assumptions in the document.

## What was changed

- The description now lists the phrases a person would type ("write this up as a spec", "turn this into a PRD", "document what we agreed") and a not-for clause. The mattpocock/skills description says what the skill does but has no trigger phrases, and is set not to trigger on its own.
- The two kinds of source disagree on whether to interview. The rewrite synthesises first, asks only about a gap that would change the spec materially, otherwise lists it as an open question, and suggests grilling the plan if the idea is still open. This is a judgement, not a tested choice.
- Default output is a Markdown file in the project's specs or plans folder, or specs/<name>.md. The primary source publishes straight to an issue tracker and applies a readiness label; the rewrite publishes only when the user asks, after showing the draft and getting a clear yes.
- Removed the dependency on a setup command and a label vocabulary, plugin and tracker configuration, and a question tool, so the skill reads the same in any host.
- Replaced the instruction to write a long, extensive list of user stories with coverage by actor and material case, since a mandated length encourages padding.
- Replaced the <spec-template> and <user-story-example> pseudo-tags with plain headings and a worked example.
- Added open questions with an assumed default and the cost of reversing it, and the constraint-versus-choice distinction for technology decisions.

## What was dropped

- The PDF conversion step that runs an npm package and writes a prd_outputs folder (ognjengt/founder-skills). Export is only on request.
- Default technology and hosting choices and the mandatory "Implementation Notes for AI" section (ognjengt/founder-skills); the rewrite records the project's real stack or the user's decision.
- Fixed priority splits: 30 to 40 percent P0 (ognjengt/founder-skills), and more than half P0 as a warning sign (GangJaeYu/harness_loop_full_korean). The two differ and neither gives a basis, so priorities stay the user's call.
- Validation and generation scripts and reference templates (jamesrochabrun/skills, ognjengt/founder-skills) that are not in the downloaded files.
- Metrics frameworks, product-manager tips, scenario boilerplate and the repeated best-practice summaries of jamesrochabrun/skills.
- The layered pipeline machinery of GangJaeYu/harness_loop_full_korean: the idea and technical-requirements documents, the state file, traceability tables, the open-question resolution session and the partial-update modes.
- Tracker bindings, a configuration section naming the tracker, and the ownership sentence about not keeping a repository copy (panda850819/pandastack); these are one project's conventions.
- The triage label that marks a spec ready for an agent (mattpocock/skills).

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: Depends on a setup command and a triage-label vocabulary being supplied, and publishes to the tracker by default with a readiness label, without asking the user to confirm publishing. It tells the agent to write a long, extremely extensive list of user stories, which invites padding, and says the ideal number of test seams is one with no basis given. It wraps its template in pseudo-tags that not every host renders. It sets disable-model-invocation.
- **rengwu/wayfinder-maps**: A variant of the primary source (about 87 percent similar by text) that saves to a committed .plan/<slug>/spec.md instead of publishing, so it avoids the tracker dependency. It keeps the instruction for a long story list and the pseudo-tags.
- **panda850819/pandastack**: Needs a setup-verbs skill, a tracker setting in AGENTS.md or CLAUDE.md, and an authenticated gh. It adds good controls (search for an existing spec, one confirmation, read-back), but several of them are tied to that setup.
- **mascah/skills**: The skill's contract lives in references/discipline.md and references/specification.md, which are not in the downloaded file, so the file alone does not say what a spec contains.
- **GangJaeYu/harness_loop_full_korean**: Korean, about 39 KB (about 19,000 characters), written as one layer of a multi-document pipeline and refers to other skills, an idea document and a state file that a lone copy does not have. It says that more than half the requirements being P0 signals too wide a scope, a rule that conflicts with the 30 to 40 percent rule in ognjengt/founder-skills and has no basis stated.
- **jamesrochabrun/skills**: About 15 KB. Refers to scripts/validate_prd.sh, scripts/generate_prd.sh and three reference files that are not in the downloaded file. The same advice (be specific and measurable, scope tightly, keep it updated) appears in several sections, and much of the text is generic product-management guidance.
- **ognjengt/founder-skills**: Requires reading ./references/prd_template.md, which is not in the file, and a question tool, and runs npx md-to-pdf to produce a PDF, which fetches and runs an npm package. Its defaults pick a technology stack and hosting, its priority split (about 35, 40 and 25 percent) and the 30 to 40 percent P0 rule have no basis, and its sample PRD includes an unsupported figure of 5+ hours per week lost per engineer.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **RollRollRoll/agent-toolkit**: Chinese. A translation of the mattpocock/skills to-spec file: same steps and the same template sections, with the setup command swapped for a differently named one. I compared it section by section with the English text.
