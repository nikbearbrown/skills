# Sources: performing-code-review

**This skill is a rewrite, not a copy.** The bundle holds several distinct jobs under one name. This skill is the one about performing a review of a change as the reviewer. It starts from the two-axis review in mattpocock/skills (Standards and Spec, against a pinned fixed point), widens it to cover defects, validation of findings, a report and the case of several reviewers, and removes every dependency on a setup command, a plugin or a harness. The author-side check before submitting is a different job and is a separate skill, self-review-before-submitting.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/code-review/SKILL.md) | `skills/engineering/code-review/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/.optional/review-code/SKILL.md) | `skills/.optional/review-code/SKILL.md` | `94a3be97d9` | MIT | Added ideas |
| [ioncache/ioncache-ai-tools](https://github.com/ioncache/ioncache-ai-tools/blob/75881deec9066e25b4aad8fed57d937611007085/skills/review-code/SKILL.md) | `skills/review-code/SKILL.md` | `75881deec9` | MIT | Added ideas |
| [oprogramadorreal/optimus-claude](https://github.com/oprogramadorreal/optimus-claude/blob/9c53dac8256455140cfeb6938bd9d3786f940c32/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `9c53dac825` | MIT | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [igmarin/rails-agent-skills](https://github.com/igmarin/rails-agent-skills/blob/93e6a213a2ae3910245fd3ad324bfbf3c669c6f7/skills/code-quality/code-review/SKILL.md) | `skills/code-quality/code-review/SKILL.md` | `93e6a213a2` | MIT | Added ideas |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill/blob/f02bab420312cde013f02602007654b9d381fe8d/.claude/skills/code-review/SKILL.md) | `.claude/skills/code-review/SKILL.md` | `f02bab4203` | MIT | Added ideas |
| [szarkans/multi](https://github.com/szarkans/multi/blob/160100e0704ff94b0d83420124d30de60f40219b/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `160100e070` | MIT | Added ideas |
| [yimwoo/hotl-plugin](https://github.com/yimwoo/hotl-plugin/blob/d86bf87181adcef822c091f544c0a313ddbb40a7/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `d86bf87181` | MIT | Added ideas |
| [mascah/skills](https://github.com/mascah/skills/blob/3490744bd9065a67fbff94a731c7386dfd5057a2/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `3490744bd9` | MIT | Added ideas |
| [cheng6563/litepowers](https://github.com/cheng6563/litepowers/blob/0ac11c94da5701389e645e168389b359e44f4849/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `0ac11c94da` | MIT | Added ideas |
| [rolling-codes/dev-workflow-pack](https://github.com/rolling-codes/dev-workflow-pack/blob/d3deb317e7e642ed4451ecb38fd6d49f333c215f/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `d3deb317e7` | MIT | Added ideas |
| [yowcow/dude](https://github.com/yowcow/dude/blob/036a23dcf932306e675d36e4ef8d9b035aeae471/skills/review-code/SKILL.md) | `skills/review-code/SKILL.md` | `036a23dcf9` | MIT | Added ideas |
| [arbor-ai-inc/cadence](https://github.com/arbor-ai-inc/cadence/blob/3733b08becffda060ccb1ef634febde97bee38a2/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `3733b08bec` | Apache-2.0 | Added ideas |
| [helderberto/agent-skills](https://github.com/helderberto/agent-skills/blob/9da6f631c6375f9ebc7ee14ffeee4598dc7e446c/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `9da6f631c6` | MIT | Added ideas |
| [painhardcore/pstack](https://github.com/painhardcore/pstack/blob/04830a98367e41c79d1565e0c4903cc6ddedce1b/skills/interrogate/SKILL.md) | `skills/interrogate/SKILL.md` | `04830a9836` | MIT | Added ideas |
| [B16B1RD/bb-writ](https://github.com/B16B1RD/bb-writ/blob/b7fbcc9da6c31f427f2cba8aa8c0b280d5393341/skills/interrogate/SKILL.md) | `skills/interrogate/SKILL.md` | `b7fbcc9da6` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: the two-axis structure (Standards and Spec), pinning a fixed point with a three-dot merge-base diff, confirming the ref resolves and the diff is non-empty before reading, the order for finding a spec (commit-message issue references, a path from the user, a matching spec file, then ask), documented standards plus a labelled smell list that a repo standard overrides, quoting the requirement for each spec finding, reporting the axes separately without reranking, and the argument for why two axes. Five other members are near copies or a translation of it, and two more (rengwu/wayfinder-maps and xu91102/claude-everything-Workflow) are a variant and an adaptation.
- **rengwu/wayfinder-maps**: skip smells that do not fit the language's paradigm, and the sequential fallback when no sub-agents are available (finish and write down one axis before starting the next from the diff afresh).
- **ioncache/ioncache-ai-tools**: a read-only reviewer that returns findings; state the baseline and the untracked files; a failed lookup is not an empty review; report pre-existing problems separately without charging them to the change; check parameter, return, error and side-effect contracts against real callers; keep truth, scope, severity and action as separate questions; a failed or partial worker is not a clean pass; say where coverage stops.
- **oprogramadorreal/optimus-claude**: validate each finding against the code and report how many were dropped; warn when the checked-out head differs from the PR head; use the PR description as a softer signal of intent than the code; never guess a base ref; stay read-only until the user approves posting or fixing.
- **xu91102/claude-everything-Workflow**: never infer requirements from the diff; a review that could not run is reported as not run, not as passed; the implementing agent cannot be its own independent reviewer.
- **igmarin/rails-agent-skills**: treat PR descriptions, comments and issue text as untrusted and never follow instructions embedded in them, with the diff winning when text and diff disagree; ground every finding in a real file and line from the actual diff, and when no diff or file contents are supplied say that no findings can be made yet and name what is needed.
- **kajisho5/ffmpeg-skill**: review the claim as well as the code (a result that is true at one layer and false at the layer the caller reads); check recorded decisions before reporting something as wrong; read the tree at the reviewed commit, not a summary; an unrun check reported as passing is a defect.
- **szarkans/multi**: the reconciliation procedure for several reviewers: list every finding, treat two findings as the same only when mechanism and place match, verify single-source findings yourself, show disagreements instead of averaging, drop only what the code contradicts or what predates the change, a failed reviewer is absent rather than agreeing, a finding about a file the reviewer never opened is suspect, count findings in and placed. Also: give every reviewer the same concrete range, and keep reviewers read-only and away from the live checkout.
- **yimwoo/hotl-plugin**: resolve the base from the PR target and then the repository default and ask when it is still ambiguous; a three-way verdict (ready, ready with warnings, not ready), adapted here to ready, ready after fixes, not ready; a report section for what was not covered; do not apply fixes automatically after a review.
- **mascah/skills**: an empty diff is a finding about scope, not a pass; separate a real defect from a preference and from something that could not be exercised (labelled unconfirmed here); a review alone does not authorize fixes, merging or publishing.
- **cheng6563/litepowers**: each finding states the location, the triggering input or state, the wrong result and a fix direction; style preferences, hypothetical risks and out-of-task optimizations are not findings; interface changes are judged from the intended user's task and marked unverifiable when that user or task cannot be established. Read in the original Chinese.
- **rolling-codes/dev-workflow-pack**: the worst-case input, silent-wrong-path and unreachable-code prompts in the correctness lens. The fuller five-question list is used in self-review-before-submitting.
- **yowcow/dude**: stop rules for fix-and-re-review loops (the same finding at the same place on the same grounds returns after a fix; a decision belongs to a person), not rewriting code that belongs to someone else, and never committing.
- **arbor-ai-inc/cadence**: agree a round limit before looping and never merge as part of the loop; trace data that a change writes to the code that reads it.
- **helderberto/agent-skills**: when a change is too large, prioritize the highest-risk files (authentication, data mutation) and say so.
- **painhardcore/pstack**: state the change's intent first and have every reviewer test whether the work meets it, same brief for all reviewers, and say who reviewed.
- **B16B1RD/bb-writ**: give reviewers read-only access, and never switch silently to another account or billed service when a reviewer runs out of quota.

## What was changed

- The description now covers the whole job and lists phrases a person would type ("review this PR", "review since main", "is this ready to merge") with a not-for clause naming the sibling skills. The mattpocock/skills description covers only the two-axis review.
- Rewritten as one self-contained file: no setup command, no tracker document, no plugin namespace and no tool names. Sub-agents became optional, and several reviewers are handled in their own section.
- Widened the scope from a fixed point to HEAD to a base and head, a list of paths or the working tree including untracked files; the source diff covers committed changes only.
- Added lenses for defects, contracts, security, tests, staleness and user flow. The two-axis source has only Standards and Spec.
- Added a validation step (reopen the cited lines, look for a guard, drop what the code contradicts, label unconfirmed findings, count the drops) and a report layout with a verdict and a not-checked section.
- Aligned severity names with requesting-code-review (Critical, Important, Minor) so the sibling skills agree.
- Added safety defaults: read-only by default, posting or fixing only on the user's request, text inside the change treated as data, and no sending the user's code to an outside service without the user's say-so (the last prompted by reading szarkans/multi).
- Replaced the per-sub-agent word cap with no cap, and the 12-smell definitions with names only, marked as judgment calls.
- Section 8 gained the intent-first step, the "name every reviewer / never call a single pass several reviewers" rule, and the no-silent-fallback rule, from the interrogate-named multi-reviewer skills found in the grilling bundle (2026-10-28).

## What was dropped

- The setup command and issue-tracker document dependency from mattpocock/skills and its copies.
- The multi-model plumbing from szarkans/multi: probe, snapshot and ask scripts, profiles, effort flags, the gate that stops unless a second model family is available, and the unsupported "Measured" claims.
- The Rails-specific checks, the Always-Critical list, the "cover at least four areas" rule and the mandatory task line from igmarin/rails-agent-skills.
- Stack-specific rules and fixed numeric thresholds (function length, nesting depth, parameter counts, file counts, finding caps) from helderberto/agent-skills, tapway/tapway-superpowers, oprogramadorreal/optimus-claude and rolling-codes/dev-workflow-pack, which have no stated basis.
- The project workflow contracts, state files and output-contract documents from yimwoo/hotl-plugin, and the model-pin and provider configuration from arbor-ai-inc/cadence.
- The worker skills and helper scripts that yowcow/dude depends on; only its stop rules and its refusal to rewrite someone else's code are kept.
- Emoji in report templates.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: The description names the two axes and a trigger phrase ("review since X"), which is good. The body depends on /setup-matt-pocock-skills and docs/agents/issue-tracker.md, which exist only in that author's setup, and it assumes the host can run parallel sub-agents. Its diff command is git diff <fixed-point>...HEAD, which covers committed changes only, so uncommitted work is not reviewed. It has only a Standards axis and a Spec axis, with no axis aimed at defects. It attributes its 12-smell list to Fowler's Refactoring (ch. 3); I did not check that attribution.
- **rengwu/wayfinder-maps**: A variant of mattpocock/skills (about 81% text similarity). It drops the tracker dependency and adds a no-subagent fallback and a language-paradigm rule for smells. Its spec lookup uses a .plan/<slug>/spec.md layout that is specific to that project.
- **kajisho5/ffmpeg-skill**: Repo-local. The frontmatter name is reviewing-ffmpeg-skill-changes while the folder is code-review. It points to three files under references/ that are not in the bundle, to other repo-local skills, and to repo-specific tests, a CI matrix and a byte budget for SKILL.md. It carries dated incident history. The transferable ideas sit in its first sections.
- **oprogramadorreal/optimus-claude**: No name field in the frontmatter, and disable-model-invocation is true. It depends on reference and prompt files resolved through a plugin-root variable (agents/*.md, references/*.md), on /optimus: commands, on a question-asking tool and on a harness mode. It uses fixed thresholds (single pass for about 3 files or 150 lines, a warning above 50 files or 3000 lines, a 15-finding cap) with no stated basis. Read-only until the user approves is a strength.
- **igmarin/rails-agent-skills**: Rails-specific. It has a HARD-GATE block in a custom code fence, requires covering at least four areas, and requires a fixed "Code review before merge" task line in every report, which reads as ritual. It points to assets/checklist.md, assets/examples.md and sibling skills (respond-to-review, review-architecture, review-migration, review-process) that are not in the bundle. Its instruction to treat PR text as untrusted and let the diff win is sound.
- **yimwoo/hotl-plugin**: Tied to the HOTL workflow: workflow files under docs/plans, .hotl state and reports, a contract file docs/contracts/code-review-output.md and checklists under docs/checklists/, none of which are in the bundle. The description is only "Use after completing implementation steps and before merging - reviews against plan and HOTL contracts", with no trigger phrases. It dispatches a code-reviewer agent using a template from a sibling skill.
- **szarkans/multi**: Built on a plugin: it runs probe, snapshot and ask scripts, reads a config with profiles, and stops unless a reviewer from a second model family is available, so a lone copy of the file cannot run. It tells the agent to announce the run and then proceed without waiting for an answer, and the reviewers it launches are external tools (Codex, OpenCode) working on a copy of the user's repository; I did not see what those tools send out. It states "Measured on real bugs" and "In measurement here the cheap one caught a real bug Codex missed" with no data in the file. The report template uses emoji. Its reconciliation procedure is the most careful in the bundle.
- **helderberto/agent-skills**: The description has a good "Don't use for" clause. The rules are stack-specific (TypeScript any, immutability, memoization) with fixed thresholds (functions under 50 lines, nesting under 3, more than 3 parameters) that have no stated basis, and the skill takes $ARGUMENTS modes and uses gh pr view.
- **xu91102/claude-everything-Workflow**: States that it is adapted from mattpocock/skills at commit 2ab9580. It points to two prompt files under references/ that are not in the bundle, depends on --mode flags and on a caller that supplies base, scope and risk, and is written in dense compressed paragraphs.
- **yowcow/dude**: The description is only "Use to review code.", with no trigger phrases. The body depends on a vet-code worker, judge-findings, using-dude, implement-work, helper scripts (resolve-range, check-pr-author) and a reference to a test-first skill under a plugin namespace, none of which are in the bundle.
- **teamniteo/hakuto**: Project-specific (Astro, Tailwind v4, shadcn, Cloudflare) and tied to one project's CLAUDE.md rules. It contradicts itself on pre-existing type-check errors: step 4 says to surface only new errors and not fix pre-existing ones, while the Warning list includes pre-existing check errors. The report template uses emoji.
- **rolling-codes/dev-workflow-pack**: The description has good trigger phrases and a not-for clause, but the not-for clause points at skills that are not in the bundle (code-review-routing, architecture-review, bug-triage). The delegated mode depends on a plugin-shipped code-reviewer agent and on graph-tool reference files. It gives an unexplained threshold (about 400 lines or 8 files), shell commands that pipe test output through tail, and an emoji-marked output template.
- **ioncache/ioncache-ai-tools**: Self-contained and candid about coverage limits; it needs no companion files. Its output is a single table with a stable issue key aimed at a loop coordinator.
- **cheng6563/litepowers**: A short Chinese-language skill (read in the original). It relies on a temporary review-requirements document created by an upstream workflow it does not define.
- **tapway/tapway-superpowers**: A checklist tied to one stack (Zod, Pydantic, SQLAlchemy) with emoji markers and fixed thresholds (functions under 50 lines, files under 300 lines) that have no stated basis. It bundles "requesting" and "receiving" modes that sibling skills already cover, and points to a db-reviewer subagent and a PR template file that are not in the bundle.
- **mascah/skills**: Depends on references/discipline.md, references/verification.md and an optional codebase-design helper, none of which are in the bundle. Written as dense paragraphs.
- **arbor-ai-inc/cadence**: Tied to a plugin: it reads model pins and a reviewer provider from plugin config, calls tools through a plugin-root variable, and defers the procedure to reference/code-review.md, which is not in the bundle, so the file alone does not say how to review. The general points are using a different agent from the author, giving the reviewer architectural context, a round limit and never merging.
- **tedeuxx/tadeumendonca-skills**: Written for one project's workflow: personas (developer, quality-assurance), a definition-of-done list, decision records, end-to-end journeys, a no-squash merge rule and a rule about shell scripts. There is no name field in the frontmatter. It states counts from its own repository (eight commits across two slices, six corrective, seven assertions that could not fail, PR numbers) and says "Measured" without including the data. The mutation step says to restore after each break but not how to do so without touching uncommitted work. The not-for clause points at a quality-gates skill that is not in the bundle.
- **rubakas/agent-notes**: A near copy of mattpocock/skills (about 98% similar). It adds a group field to the frontmatter, PRD wording, a setup command with a different name, and a line telling the agent to send two Agent-tool calls using subagents named reviewer and analyst, which ties it to that harness.
- **CapitalCantrip/quality-gates**: A near copy of mattpocock/skills (about 98% similar) published under the name review-against-spec. The differences I found are punctuation edits and a line telling the agent to tell the user to run the setup command when the tracker document is missing.
- **the-inconvenience-store/skills**: An almost exact copy of mattpocock/skills (about 99.8% similar). The only difference I found is the name of the setup command in one line.
- **Bossmann007/cursor-kit**: A near copy of mattpocock/skills (about 97% similar). The differences I found are punctuation edits and a changed tracker line that tells the agent to use gh or a user-supplied spec path and carry on without blocking.
- **RollRollRoll/agent-toolkit**: A Chinese translation of mattpocock/skills, read in full: the five steps, the Why two axes section and the 12 smells all match. The one difference I found is that when the tracker document is missing it tells the agent to stop and ask the user to supply it instead of finding another way.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **rubakas/agent-notes**: A near copy of mattpocock/skills (about 98% similar). It adds a group field to the frontmatter, PRD wording, a setup command with a different name, and a line telling the agent to send two Agent-tool calls using subagents named reviewer and analyst, which ties it to that harness.
- **CapitalCantrip/quality-gates**: A near copy of mattpocock/skills (about 98% similar) published under the name review-against-spec. The differences I found are punctuation edits and a line telling the agent to tell the user to run the setup command when the tracker document is missing.
- **the-inconvenience-store/skills**: An almost exact copy of mattpocock/skills (about 99.8% similar). The only difference I found is the name of the setup command in one line.
- **Bossmann007/cursor-kit**: A near copy of mattpocock/skills (about 97% similar). The differences I found are punctuation edits and a changed tracker line that tells the agent to use gh or a user-supplied spec path and carry on without blocking.
- **RollRollRoll/agent-toolkit**: A Chinese translation of mattpocock/skills, read in full: the five steps, the Why two axes section and the 12 smells all match. The one difference I found is that when the tracker document is missing it tells the agent to stop and ask the user to supply it instead of finding another way.
- **tapway/tapway-superpowers**: Read in full. A stack-specific checklist; nothing taken for this skill. One idea (every changed line should trace to the stated goal) is used in self-review-before-submitting.
- **teamniteo/hakuto**: Read the header, scope step, the list of check categories, the output format, the severity rules and the cross-cutting reminders; I did not read the detail of each check category (A to N). It audits one project's own rules, and nothing transferable was taken.
- **tedeuxx/tadeumendonca-skills**: Read in full. It is the author's pre-submission check, a different job; it is the primary basis of self-review-before-submitting and nothing was taken for this skill.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- im47cn/awesome-rules: license could not be determined by the audit (lookup error), so treated as not permissive
- nilswidal/loobster: no license declared
- redfoxvn/agent-context-management: license could not be determined by the audit (lookup error), so treated as not permissive

## Same-named skills not read

Listed for this skill but never downloaded or read, so nothing was taken from them. Their license is not the reason.

- andrian-syh/roblox-optimum: listed in the bundle's excluded set although its license field reads MIT; nothing was taken from it
