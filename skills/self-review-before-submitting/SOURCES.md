# Sources: self-review-before-submitting

**This skill is a rewrite, not a copy.** The bundle holds several distinct jobs under one name. This skill is the author-side one: the completeness pass an author runs on their own change before submitting it. It is based on tedeuxx/tadeumendonca-skills, which is written for one project's workflow; the project-specific parts are removed and the reasoning kept. It is deliberately not an independent review and says so. Performing a review of someone else's change is a separate skill, performing-code-review.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [tedeuxx/tadeumendonca-skills](https://github.com/tedeuxx/tadeumendonca-skills/blob/12e359720ab5b070c804ec346380f9327eb4d98c/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `12e359720a` | MIT | Primary basis |
| [rolling-codes/dev-workflow-pack](https://github.com/rolling-codes/dev-workflow-pack/blob/d3deb317e7e642ed4451ecb38fd6d49f333c215f/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `d3deb317e7` | MIT | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [tapway/tapway-superpowers](https://github.com/tapway/tapway-superpowers/blob/775a7b0ebe5e6433ef67d90270ee00b1a3cb2988/skills/code-review/SKILL.md) | `skills/code-review/SKILL.md` | `775a7b0ebe` | MIT | Added ideas |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill/blob/f02bab420312cde013f02602007654b9d381fe8d/.claude/skills/code-review/SKILL.md) | `.claude/skills/code-review/SKILL.md` | `f02bab4203` | MIT | Added ideas |

## What was taken

- **tedeuxx/tadeumendonca-skills**: the requirement ledger (each requirement met or unmet, with evidence, and unfinished work is not a note); the rule that every new assertion must be able to fail, checked by breaking the source and counting reds; the three common reasons a test cannot fail (short-circuiting guard, the same literal on both sides, a double that cannot tell inputs apart); the "what did this change make false" sweep (search the old claim's words, disposition every hit, a search finds restatements and not omissions); alternative spellings of anything parsed; failing open versus closed; an early return as an allow path; naming the axes checked instead of "no impact"; checking the artifact that ships; clean tree, foreign changes and the branch base; the repo's own conventions; gates with real output; submitting evidence rather than claims; the one-line test; the independent gate wins over the author's pass.
- **rolling-codes/dev-workflow-pack**: the five questions about the whole diff (does it do what it says, worst-case input, silent wrong path, anything changed outside scope, how soon would I know), and the leftover-hygiene list (debug output, commented-out code, TODOs with no ticket).
- **xu91102/claude-everything-Workflow**: size the pass to the risk: self-review for local, reversible, verifiable work and independent review as risk grows; no ceremony or low-value tests; self-review never replaces required review.
- **tapway/tapway-superpowers**: every changed line should trace to the stated goal, and out-of-scope changes are flagged even when they look like improvements.
- **kajisho5/ffmpeg-skill**: report a red check as its own statement, confirm green after the run finishes rather than predicting it, and report an unrun check as unrun.

## What was changed

- tedeuxx/tadeumendonca-skills is written for one project's workflow (personas, a definition-of-done list, decision records, end-to-end journeys, a no-squash merge rule). This version is host- and project-neutral and keeps only the reasoning that applies to any change.
- Removed the incident counts, PR numbers and "Measured" claims, because the file includes no data for them.
- The description gains trigger phrases ("self-review", "before I open the PR", "am I done") and a not-for clause naming skills that exist in this repository; the source's not-for clause pointed at a skill that is not here.
- Added a safe way to run the break-the-source check: a small manual edit, note exactly what changed, undo that edit, and never restore by resetting or discarding the working tree. The source says only to restore.
- Added the rule for unrecognized changes in the working tree: do not commit them and do not discard them; tell the user.
- Added a proportionality section (from xu91102/claude-everything-Workflow) and the statement that self-review is not independent review.
- Reordered into a numbered pass with a submission note and the one-line test.

## What was dropped

- The closing essay on whether a rule belongs in a hook or a skill, including the owner's rule about shell scripts, and the decision and trade-off section. They argue for a design choice in one repository.
- Repository conventions: conventional commit subjects, real merge commits and never squash, body files for multi-line text, git -C instead of cd, one command per call.
- The story-level completeness checklist beyond one bullet about the last piece of a larger goal, the content-truth lens that a gate dispatches, and the instruction to use a separate worktree while a gate reviews.
- The incident counts and PR numbers.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **tedeuxx/tadeumendonca-skills**: Written for one project's workflow: personas (developer, quality-assurance), a definition-of-done list, decision records, end-to-end journeys, a no-squash merge rule and a rule about shell scripts. There is no name field in the frontmatter. It states counts from its own repository (eight commits across two slices, six corrective, seven assertions that could not fail, PR numbers) and says "Measured" without including the data. The mutation step says to restore after each break but not how to do so without touching uncommitted work. The not-for clause points at a quality-gates skill that is not in the bundle.
- **rolling-codes/dev-workflow-pack**: The description has good trigger phrases and a not-for clause, but the not-for clause points at skills that are not in the bundle (code-review-routing, architecture-review, bug-triage). The delegated mode depends on a plugin-shipped code-reviewer agent and on graph-tool reference files. It gives an unexplained threshold (about 400 lines or 8 files), shell commands that pipe test output through tail, and an emoji-marked output template.
- **xu91102/claude-everything-Workflow**: States that it is adapted from mattpocock/skills at commit 2ab9580. It points to two prompt files under references/ that are not in the bundle, depends on --mode flags and on a caller that supplies base, scope and risk, and is written in dense compressed paragraphs.
- **tapway/tapway-superpowers**: A checklist tied to one stack (Zod, Pydantic, SQLAlchemy) with emoji markers and fixed thresholds (functions under 50 lines, files under 300 lines) that have no stated basis. It bundles "requesting" and "receiving" modes that sibling skills already cover, and points to a db-reviewer subagent and a PR template file that are not in the bundle.
- **kajisho5/ffmpeg-skill**: Repo-local. The frontmatter name is reviewing-ffmpeg-skill-changes while the folder is code-review. It points to three files under references/ that are not in the bundle, to other repo-local skills, and to repo-specific tests, a CI matrix and a byte budget for SKILL.md. It carries dated incident history. The transferable ideas sit in its first sections.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **mattpocock/skills**: Read. Covers performing a review of a change (two axes: Standards and Spec); used in performing-code-review. Nothing taken here.
- **rengwu/wayfinder-maps**: Read. A variant of mattpocock/skills (about 81% similar); used in performing-code-review. Nothing taken here.
- **rubakas/agent-notes**: Read. A near copy of mattpocock/skills (about 98% similar). Nothing taken here.
- **CapitalCantrip/quality-gates**: Read. A near copy of mattpocock/skills (about 98% similar), published as review-against-spec. Nothing taken here.
- **the-inconvenience-store/skills**: Read. An almost exact copy of mattpocock/skills (about 99.8% similar). Nothing taken here.
- **Bossmann007/cursor-kit**: Read. A near copy of mattpocock/skills (about 97% similar). Nothing taken here.
- **RollRollRoll/agent-toolkit**: Read. A Chinese translation of mattpocock/skills, read in full. Nothing taken here.
- **oprogramadorreal/optimus-claude**: Read. A plugin-bound review of local changes or a PR by parallel agents; used in performing-code-review. Nothing taken here.
- **igmarin/rails-agent-skills**: Read. A Rails-specific PR review; used in performing-code-review. Nothing taken here.
- **yimwoo/hotl-plugin**: Read. A review against a plan and project contracts, run by a dispatched reviewer; used in performing-code-review. Nothing taken here.
- **szarkans/multi**: Read. A multi-model review plugin; used in performing-code-review. Nothing taken here.
- **helderberto/agent-skills**: Read. A review of a GitHub pull request; used in performing-code-review. Nothing taken here.
- **yowcow/dude**: Read. A review, fix and verify loop built on a plugin's worker skills; used in performing-code-review. Nothing taken here.
- **teamniteo/hakuto**: Read. Read the header, scope step, check-category list, output format and severity rules, not every check in detail. A one-project audit; nothing taken.
- **ioncache/ioncache-ai-tools**: Read. A read-only reviewer; used in performing-code-review. Nothing taken here.
- **cheng6563/litepowers**: Read. A short Chinese-language review of a working diff, read in the original; used in performing-code-review. Nothing taken here.
- **mascah/skills**: Read. A short review skill that defers to files not in the bundle; used in performing-code-review. Nothing taken here.
- **arbor-ai-inc/cadence**: Read. A plugin-bound adversarial review loop; used in performing-code-review. Nothing taken here.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- im47cn/awesome-rules: license could not be determined by the audit (lookup error), so treated as not permissive
- nilswidal/loobster: no license declared
- redfoxvn/agent-context-management: license could not be determined by the audit (lookup error), so treated as not permissive

## Same-named skills not read

Listed for this skill but never downloaded or read, so nothing was taken from them. Their license is not the reason.

- andrian-syh/roblox-optimum: listed in the bundle's excluded set although its license field reads MIT; nothing was taken from it
