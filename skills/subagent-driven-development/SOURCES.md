# Sources: subagent-driven-development

**This skill is a rewrite, not a copy.** It keeps the process of the version the others copy (obra/superpowers): one fresh worker per task, a review after each task, a bounded fix loop and a progress ledger. It is rewritten as one self-contained file that does not need the source's prompt templates, helper scripts or sibling skills, and it takes safeguards from two variants. It stays distinct from dispatching-parallel-agents (concurrent independent problems) and requesting-code-review (how to brief a reviewer), and names them instead of repeating them.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/subagent-driven-development/SKILL.md) | `skills/subagent-driven-development/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/subagent-driven-development/SKILL.md) | `skills/subagent-driven-development/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [thepragmaticbear/bearpaws](https://github.com/thepragmaticbear/bearpaws/blob/9141dd043814d5e5c292d5d9c619adbdffdc4a05/skills/subagent-driven-development/SKILL.md) | `skills/subagent-driven-development/SKILL.md` | `9141dd0438` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: the controller and worker model; briefs instead of session history; the four worker statuses and how to handle each; a review after each task that must return both a requirements verdict and a quality verdict; the fix loop (findings sent verbatim to the same worker, a scoped re-review of the fix diff only, Minor findings deferred to the ledger, plan-conflict findings taken to the user); the breaker that stops the loop and requires a ruling on each open finding, with load-bearing ones stopping the run; the progress ledger that survives lost context; model choice by role; one fix worker for the final review's findings and no second fix wave; and the warnings against pre-judging the reviewer and fixing in the controller session. The Chinese translation and the shorter earlier versions in this bundle follow it.
- **lsy041015/orchestra**: keeping a one-file edit in the main session; a worker must not start workers; saying plainly when a review is the controller's own and not independent; reviewing staged, unstaged and untracked changes as one change set; supporting work outside version control by comparing file state before and after; no dummy commits; preserving the user's unrelated changes; stopping after two failed fixes for the same cause; not running destructive cleanup, merge, push or publish outside the user's authorization; and not deleting the workspace until the ledger is preserved or the user authorizes it.
- **thepragmaticbear/bearpaws**: classifying a task as risky when it touches authentication or authorization, secrets, money, data deletion or migration, untrusted input, concurrency or a public interface, and finishing the requirements review before the quality review for those; when the classification is arguable treat the task as risky; size does not lower risk.

## What was changed

- The description now says what the skill does, when it applies, the phrases that should trigger it, and what it is not for (concurrent independent problems, writing the plan, tightly coupled tasks, one small change). The upstream description is "Use when executing implementation plans with independent tasks in the current session".
- Rewritten as one self-contained file. Upstream depends on prompt files (implementer-prompt.md, task-reviewer-prompt.md, re-review-prompt.md), a reviewer template in another skill (requesting-code-review/code-reviewer.md), three helper scripts (sdd-workspace, task-brief, review-package) and three prefixed skills (using-git-worktrees, requesting-code-review, finishing-a-development-branch). The rewrite describes what a brief and a review package must contain in prose, makes the ledger a plain file, and names only skills that are in this repository.
- Replaced the two Graphviz diagrams with prose, a status table and a sample ledger.
- Fix-loop cap: upstream allows five rounds, resuming the original implementer for three and then using a fresh implementer on a more capable model. lsy041015/orchestra stops after two failed fixes for the same cause and forbids a fresh-worker rescue. The sources disagree and neither gives a basis for its number. The rewrite stops after two failed fixes for the same cause (as the repository's requesting-code-review and dispatching-parallel-agents skills do) and lists what must change before another attempt: the brief, a fresh worker, a more capable model, a smaller task, or the plan.
- Review independence: upstream dispatches a separate reviewer; orchestra has the main agent review the real diff and says not to call that independent. The rewrite requires a reviewer other than the implementer and, if the host has no workers, says to work inline and state that the review is the controller's own.
- End of run: upstream deletes the plan's workspace with rm -rf after the final review and hands off to a branch-finishing skill. The rewrite leaves the ledger and scratch files, does not merge, push or open a pull request unless the user asks, and has the controller run the full suite and apply verification-before-completion before reporting.
- Reconciled upstream's "do not ask a reviewer to rerun the implementer's tests" with verification-before-completion: the controller checks that the report's command, output and code state are real and runs the full suite when in doubt. That reconciliation is the rewrite's own.
- Kept upstream's "do not pause between tasks" but listed the stop conditions, including any action outside the plan (push, deploy, deletion, spending), which follows orchestra's limit on authorized scope.
- Kept model choice by role and dropped the numeric claim about turns. Replaced "your human partner" with "the user".

## What was dropped

- The three helper scripts and their path convention, the prompt template files, and the reviewer template that lives in another skill.
- Figures given without a basis: a dispatch of "42k chars of which 99% was pasted history", a final-review fix wave that "cost more than all its tasks combined", cheap models taking "2-3x the turns", and redone task sequences called "the single most expensive failure observed". The qualitative points behind them are kept without numbers.
- The one-short-line narration rule between tool calls, which is a style preference.
- The Integration lists of prefixed skills in the variants, the Advantages and Cost sections of gylove1994/superpowers-deepseek-v4, and all host-specific worker presets and tool calls from lsy041015/orchestra and mzored/superpowers-cc-to-codex.
- mzored's hard gate that forbids the controller from implementing anything, which depends on its own MCP tool.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: The longest English source in the bundle (28,077 bytes). Its description gives only a trigger. It points at prompt files (implementer-prompt.md, task-reviewer-prompt.md, re-review-prompt.md), a reviewer file in another skill, and three scripts (sdd-workspace, task-brief, review-package) that a lone copy of SKILL.md does not have, and it names three superpowers: skills. It contains two Graphviz digraphs. It states figures with no basis (42k characters, 99%, 2-3x turns, a fix wave costing more than all tasks). It ends with rm -rf of the plan's workspace without asking the user; the workspace is scratch the skill created, but it is still deletion without confirmation.
- **lsy041015/orchestra**: Uses the orchestra: prefix for sibling skills and an orchestrator, names specific models and host agents in its worker preset (including a Codex preset and a Claude Code agent), and names two host tools (followup_task and SendMessage) for the fix loop. It refers to the same three prompt files and three scripts as upstream without including them. It forbids rescuing a stuck task with a fresh or stronger worker, which disagrees with upstream's rounds four and five; unclear which is better.
- **thepragmaticbear/bearpaws**: Recasts upstream in XML tags with a dot diagram inside them. Names five bp: prefixed skills, three prompt files and a docs/bearpaws/plans/ path that a lone copy lacks. Its description is upstream's, a trigger only.
- **gylove1994/superpowers-deepseek-v4**: Opens the process by invoking a skill (confirming-worktree-before-edit) that is not in the file. Its Advantages section lists "Parallel-safe (subagents don't interfere)" while its Red Flags forbid dispatching multiple implementers in parallel because of conflicts; the two lines read as contradictory, and what "parallel-safe" refers to is unclear.
- **mzored/superpowers-cc-to-codex**: The whole skill depends on a codex_implement, codex_resume and codex_review tool set, and a hard gate forbids the controller from implementing anything. It sets disable-model-invocation, so it never triggers on its own. It names a spec-review-template.md and a writing-plans-codex skill that are not in the file. The second member of this repository in the bundle is a 72-byte test fixture whose body is only "Upstream fixture".

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **jnmetacode/superpowers-zh**: A Chinese translation of the current obra/superpowers text. I read its opening, its process and ledger sections, and its headings, and they match upstream's sections (setup, model choice, task loop, final review, finish, rationalizations, example), including the same helper scripts and prompt files. I did not read every line.
- **leodorareluctant259/superpowers-zh**: A Chinese translation of the earlier two-stage version (separate spec reviewer, then code-quality reviewer) that gylove1994/superpowers-deepseek-v4 also carries. I compared its headings and read its opening, model-selection, status-handling and template sections; I did not read the rest line by line.
- **gylove1994/superpowers-deepseek-v4**: The earlier, shorter two-stage version of upstream, with a worktree gate that invokes a skill not in the file and Advantages, Cost and Red Flags sections. Its red-flag list is covered by upstream; nothing else from it is used.
- **mzored/superpowers-cc-to-codex**: Two members: a Codex-backed port of the process (see the findings) that is tied to its own tool set, and a 72-byte test fixture with no content. Nothing is used from either.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Athyrr/aikit: no license declared
- Fintama/swisper-superpowers: no license declared
- Itzalive/resistance-ai: no license declared
- orkeren21/shipshape: no license declared
