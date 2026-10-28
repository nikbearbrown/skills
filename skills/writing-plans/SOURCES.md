# Sources: writing-plans

**This skill is a rewrite, not a copy.** It keeps the structure of the version most others copy (obra/superpowers) and takes from the variants a different view on how much code a plan should hold, a review-focus step, and a proportion check. The sources disagree on code in plans, and nothing in the files measures which is better; the rewrite says so.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/writing-plans/SKILL.md) | `skills/writing-plans/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [VictorStochero/fluxo-orca](https://github.com/VictorStochero/fluxo-orca/blob/5d75005e3bf1c104b0124f0e218f0ccb8ecaf70b/skills/writing-plans/SKILL.md) | `skills/writing-plans/SKILL.md` | `5d75005e3b` | MIT | Structure and wording |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/writing-plans/SKILL.md) | `skills/writing-plans/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [gylove1994/superpowers-deepseek-v4](https://github.com/gylove1994/superpowers-deepseek-v4/blob/ccdc4eb230ff00a0759bc7ef6bd9ef484c40db7c/skills/writing-plans/SKILL.md) | `skills/writing-plans/SKILL.md` | `ccdc4eb230` | MIT | Added ideas |
| [mingchao-king/superprogramming](https://github.com/mingchao-king/superprogramming/blob/5dff17fcb476b85ca8102c3ab7dc92a22d0b771e/skills/writing-plans/SKILL.md) | `skills/writing-plans/SKILL.md` | `5dff17fcb4` | MIT | Added ideas |
| [thepragmaticbear/bearpaws](https://github.com/thepragmaticbear/bearpaws/blob/9141dd043814d5e5c292d5d9c619adbdffdc4a05/skills/writing-plans/SKILL.md) | `skills/writing-plans/SKILL.md` | `9141dd0438` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: write for an implementer with no context; map the files before the tasks; scope check (one plan per independent subsystem); task right-sizing (smallest unit with its own test cycle, fold scaffolding into the task that needs it); the plan header with goal, architecture, technologies and global constraints copied from the spec; per-task Files and Consumes/Produces blocks; the list of placeholder patterns that count as plan failures; the self-review (coverage, placeholders, type consistency); the execution hand-off.
- **VictorStochero/fluxo-orca**: a step is done when the implementer can write exactly one reasonable thing from it (unambiguous, not complete); what each kind of step contains (test name and assertions, signature and pinned values, command and passing output); the Review Focus section for inputs the spec implies but no test covers; the proportion check; the spec path in the header; "one action with a checkable result" in place of a time per step.
- **lsy041015/orchestra**: the same decisions-not-code principle stated independently; skip a ceremonial plan for an obvious small change; check repository instructions, branch and the user's uncommitted changes before planning; state non-goals; keep the plan current as the recovery record when execution changes it.
- **gylove1994/superpowers-deepseek-v4**: acceptance criteria on every task written as Given/When/Then scenarios, kept separate from the process steps.
- **mingchao-king/superprogramming**: search the codebase for existing code before planning a new unit, so the plan reuses or extends instead of duplicating, and never schedule testing as a separate final phase. Its Java-specific grep checklist, roadmap file and per-step RED/GREEN/REFACTOR commit messages were left out.
- **thepragmaticbear/bearpaws**: when the host has its own plan-approval step, that approval is the go-ahead and the user is not asked again.

## What was changed

- The description now says what the skill produces, lists the phrases that should trigger it, and says when to skip it and what it is not for. The upstream description was only "Use when you have a spec or requirements for a multi-step task, before touching code".
- Rewritten as one self-contained file: no namespaced sub-skill requirements in the header, no companion reviewer prompt, no named execution skills of the source plugins.
- Replaced "include the complete code in every step" with the standard that a step lets the implementer write exactly one reasonable thing. This follows fluxo-orca and orchestra, which hold that a plan longer than its code has written the code. Upstream holds the opposite. Neither side gives evidence, so the file states it as a choice and tells the planner when to add full bodies.
- Dropped the 2 to 5 minute figure per step; kept "one action with a checkable result".
- Commit steps are included only when the user's workflow commits per task, rather than "frequent commits" as a default, and the plan itself is not committed unless asked.
- Removed the announce-at-start line and the hard-coded plan path under a plugin namespace; the default location is a generic docs/plans path the user can change.
- Added a safety check to the self-review: no step deletes, resets, force-pushes, deploys or overwrites the user's uncommitted work unless the user asked for it.

## What was dropped

- The Codex drafting tool, the multi-reviewer loop, sample plan libraries, plan-progress files, worktree-consent steps and resume skills (each depends on a plugin's own skills, tools or files).
- OpenMCP phases, task-guide inputs, handover files and job registration from sitien173/superpowers-ccg.
- The Java and Spring anti-duplication grep list, the roadmap section index and the L2/L3 reuse annotation from mingchao-king/superprogramming.
- Execution-method recommendations tied to named workers, models and presets (orchestra, fluxo-orca).

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: The description gives only a trigger. The header it prescribes requires a namespaced sub-skill (a skill that a lone copy lacks), and the hand-off names two namespaced execution skills. It tells the agent to give every step 2 to 5 minutes of work, with no stated basis, and to put complete code in every step, which can turn the plan into a copy of the program. The Context line expects a worktree skill.
- **VictorStochero/fluxo-orca**: Rewrites upstream to ask for decisions rather than code and adds a Review Focus section and a proportion check, but depends on a Portuguese-named delegacao skill and on escritor and revisor worker roles that are not in the bundle. Whether its approach gives better results is unclear; the file offers no measurement.
- **lsy041015/orchestra**: Compressed into dense paragraphs. It sets a convention for Korean task titles, ties execution to named worker presets and models, and refers to a review-package script and namespaced skills, none of which are in the bundle.
- **gylove1994/superpowers-deepseek-v4**: Heavily dependent on companion skills (resume-planning, confirming-worktree-before-edit, multi-reviewer) and a samples index and progress-file template. It commits the plan and a progress file with git on approval or abandonment.
- **mingchao-king/superprogramming**: Java and Spring specific, requires a plugin knowledge-base file to exist, and mandates a three-commit RED/GREEN/REFACTOR cycle per function. It contains timings with no basis ("5 min", "20 min", "2 min") and a numeric rule of thumb (80 percent field overlap) with no stated source.
- **thepragmaticbear/bearpaws**: Upstream recast in XML-style tags, with namespaced execution skills and a reviewer-prompt file that is not in the bundle. Its native-plan-mode gate is the one new idea.
- **sitien173/superpowers-ccg**: Requires loading another skill first (coordinating-multi-model-work), imposes a plan folder layout with a .handover.md file, and assumes OpenMCP jobs. It cannot be used without that tooling.
- **mzored/superpowers-cc-to-codex**: The writing-plans-codex file makes a call to a codex_plan MCP tool mandatory, so the agent may not write the plan itself. The second file under tests/fixtures is a 58-byte placeholder whose description reads "Upstream fixture".

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **jnmetacode/superpowers-zh**: A Chinese translation of upstream's writing-plans skill: the headings, header block, task template and placeholder list correspond. It has no Global Constraints or Consumes/Produces blocks, so it appears to translate an earlier revision than the pinned English text. Nothing taken.
- **mingchao-king/superprogramming**: The zh/ copy is a Chinese version of the same skill: its headings correspond to the English file one for one. Nothing taken beyond the English file.
- **mzored/superpowers-cc-to-codex**: Two files read: the Codex-drafter port (upstream's self-review and placeholder list with a mandatory codex_plan call) and a 58-byte placeholder. Nothing taken.
- **sitien173/superpowers-ccg**: Phase-based plan template (goal, files, tasks, acceptance criteria, reviewer checklist, verification commands, one commit message) tied to OpenMCP. The per-phase acceptance and verification content is covered by the task format already taken from upstream.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- orkeren21/shipshape: no license declared
