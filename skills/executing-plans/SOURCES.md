# Sources: executing-plans

**This skill is a rewrite, not a copy.** It keeps the short, strict skeleton of the version most others copy (obra/superpowers: review the plan critically, follow it, verify, stop when blocked) and adds what the variants found missing: a triage for failing checks, a safe handling of the user's uncommitted work, a rule for risky steps, and a closing report.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [yimwoo/hotl-plugin](https://github.com/yimwoo/hotl-plugin/blob/d86bf87181adcef822c091f544c0a313ddbb40a7/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `d86bf87181` | MIT | Added ideas |
| [brunob54/superpowers-orchestrator](https://github.com/brunob54/superpowers-orchestrator/blob/90017a876a4d044934c9adcc7844a8cf1e34044d/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `90017a876a` | MIT | Added ideas |
| [jnmetacode/superpowers-zh](https://github.com/jnmetacode/superpowers-zh/blob/441d024cd648426ac432d805190c48df1876bb10/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `441d024cd6` | MIT | Added ideas |
| [sitien173/superpowers-ccg](https://github.com/sitien173/superpowers-ccg/blob/0d4e1d63ff6351a26d0990e21f4ad640af16d9fd/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `0d4e1d63ff` | MIT | Added ideas |
| [thepragmaticbear/bearpaws](https://github.com/thepragmaticbear/bearpaws/blob/9141dd043814d5e5c292d5d9c619adbdffdc4a05/skills/executing-plans/SKILL.md) | `skills/executing-plans/SKILL.md` | `9141dd0438` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: load the plan and review it critically, raising concerns with the user before starting; follow the steps as written and run the stated verifications; stop and ask instead of guessing when blocked, when an instruction is unclear, or when verification keeps failing; return to review when the plan changes; never start on the main or master branch without the user's consent; finish by letting the user choose how to integrate the work.
- **lsy041015/orchestra**: do not stop between tasks to ask whether to continue, but do stop for irreversible, security-sensitive or externally visible operations; inspect your own diff against the task after each task; when the plan is wrong, record a short ruling instead of silently rewriting requirements; preserve the user's unrelated edits; report the real commands and output, including limits and unresolved findings.
- **yimwoo/hotl-plugin**: check the working tree before starting and never stash or discard silently ("hidden state mutation weakens governance"); pause at checkpoints only as the user or plan asks; a sensitive step needs approval at the time it runs, and an interrupted effect is inspected and reconciled instead of replayed; never skip a failed step silently; a final review before declaring completion. Its runtime, scripts and branch-naming machinery were left out.
- **brunob54/superpowers-orchestrator**: stop after two failed attempts at the same step and reassess rather than forcing a third; keep edits scoped to the current task; do not skip plan steps without the user's approval of the deviation; do not claim completion without fresh command output.
- **jnmetacode/superpowers-zh**: read in Chinese. The file marks these as its own additions to the translated upstream: review checks on the plan (steps out of dependency order, verification that is too vague to run, unstated environment assumptions), a triage for a failing check (implementation bug, wrong test, or wrong plan, each with its own action), and an execution report that lists deviations from the plan.
- **sitien173/superpowers-ccg**: reconcile the recorded progress with the real state of the repository before resuming, and never reconcile conflicting state by resetting files. Its OpenMCP phases, handover file and job routing were left out.
- **thepragmaticbear/bearpaws**: if the approved plan exists only in the session, save it to a file before the first change.

## What was changed

- The description now says what the skill does, lists the phrases that should trigger it, and says what it is not for. The upstream description says "in a separate session with review checkpoints", which the upstream body does not match (see findings).
- Rewritten as one self-contained file: no references to a using-git-worktrees skill, a finishing skill, a subagent skill, a platform-references folder or a task-list tool. Workspace safety and the closing choices are written out inline.
- Dropped the product note telling the agent to inform the user that the toolkit works much better with subagents; no source gives evidence for it.
- Checkpoint cadence is left to the user or plan. Upstream's body has none, one variant pauses every 3 tasks, another does not stop between tasks; none states a basis for a number. The two-failed-attempts cap is kept as a stated default, not a measured limit.
- Added the failing-check triage (fix the implementation, fix the test and say so, or stop and correct the plan), a rule for risky steps, a report shape, and an example of how to raise concerns about a plan.
- Made it explicit that the agent never merges, pushes or discards on its own and keeps the plan file until the handoff is finished.

## What was dropped

- Runtime state files, owner tokens, heartbeats, action receipts and budget checks from yimwoo/hotl-plugin.
- Ledger scripts and worker presets from lsy041015/orchestra.
- Mandatory Session: and Stage: commit trailers from brunob54/superpowers-orchestrator, which impose a commit format the user did not ask for.
- The frontend-design hand-off for UI tasks in brunob54/superpowers-orchestrator, because it names a skill that is not in this repository.
- OpenMCP gates, phase directories and handover schema from sitien173/superpowers-ccg.
- A pause after every third task (hotl-plugin and one Chinese variant), because no source gives a basis for the number.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: The description promises "review checkpoints" and "a separate session", but the body has no checkpoints (it executes every task and stops only on blockers), and writing-plans in the same repository offers this skill as the inline option in the current session. It names three namespaced skills (worktrees, subagent-driven development, finishing a branch), points at a per-platform references folder that a lone copy lacks, and tells the agent to advertise that the toolkit works better with subagents.
- **yimwoo/hotl-plugin**: Not self-contained: it needs the hotl-rt runtime, several shell scripts, workflow file conventions and a Branch/Worktree preflight tied to a helper script, and it pauses after every 3 tasks with no stated basis. Its no-auto-stash rule and its handling of uncertain effects are careful.
- **gylove1994/superpowers-deepseek-v4**: Upstream's text with a worktree-consent skill and a list of required companion skills added; it keeps the claim that quality is significantly higher with subagents, with no basis stated.
- **thepragmaticbear/bearpaws**: Upstream recast in XML-style tags, with namespaced integration skills. It repeats the "quality is significantly higher" claim for subagents without a stated basis.
- **brunob54/superpowers-orchestrator**: Uses a Graphviz block, requires commit trailers on every commit, routes UI work to a skill it does not include, and names a worktree skill and a finishing skill that are not in the bundle.
- **lsy041015/orchestra**: Calls scripts (sdd-workspace, task-start, task-done) that belong to another skill and a ledger convention that a lone copy lacks, plus namespaced skills throughout. Its rule not to stop between tasks differs from the pause after every 3 tasks in yimwoo/hotl-plugin; this reads as a design choice, not a flaw.
- **jnmetacode/superpowers-zh**: Declares inside the file which sections are additions to upstream. Uses a task-list tool and namespaced skills, and the sample report uses emoji check marks.
- **sitien173/superpowers-ccg**: Runs only for a folder-layout plan with a PLAN.md and a .handover.md, loads another skill first and needs OpenMCP; it cannot be used without that tooling.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **gylove1994/superpowers-deepseek-v4**: Upstream's text with a worktree-consent step and a list of required companion skills added; no ideas that are not already in the sources used.
- **leodorareluctant259/superpowers-zh**: A Chinese variant of the same translation, with its own additions: a checkpoint after every 3 tasks and a handling-failures step. Same job as the jnmetacode copy; the checkpoint figure has no stated basis, so it was not used.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Fintama/swisper-superpowers: no license declared
- FlameMida/spec-dev: no license declared
- Athyrr/aikit: no license declared
- Itzalive/resistance-ai: no license declared
