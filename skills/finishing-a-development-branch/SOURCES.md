# Sources: finishing-a-development-branch

**This skill is a rewrite, not a copy.** It keeps the shape of the version the others copy (obra/superpowers: verify, detect the environment, confirm the base, present a fixed set of choices, execute only the chosen one, clean up from outside the worktree) and tightens it so that merging, pushing, deleting and removing a worktree each need the user's say-so, with discard only on an explicit request. The git behaviours it states were checked in a scratch repository on git 2.50.1 (Apple Git-155); the skill itself has not been run against real tasks.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/finishing-a-development-branch/SKILL.md) | `skills/finishing-a-development-branch/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/finishing-a-development-branch/SKILL.md) | `skills/finishing-a-development-branch/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [RollRollRoll/agent-toolkit](https://github.com/RollRollRoll/agent-toolkit/blob/9aa82c5141075ac0091d0c128a945af59532728b/skills/development/finish-branch/SKILL.md) | `skills/development/finish-branch/SKILL.md` | `9aa82c5141` | Apache-2.0 | Added ideas |
| [rizukirr/vibekit](https://github.com/rizukirr/vibekit/blob/16133c64655841fe37e933c28c0c421b710e31ed/skills/finish-branch/SKILL.md) | `skills/finish-branch/SKILL.md` | `16133c6465` | MIT | Added ideas |
| [yimwoo/hotl-plugin](https://github.com/yimwoo/hotl-plugin/blob/d86bf87181adcef822c091f544c0a313ddbb40a7/skills/finishing-a-development-branch/SKILL.md) | `skills/finishing-a-development-branch/SKILL.md` | `d86bf87181` | MIT | Added ideas |
| [brunob54/superpowers-orchestrator](https://github.com/brunob54/superpowers-orchestrator/blob/90017a876a4d044934c9adcc7844a8cf1e34044d/skills/finishing-a-development-branch/SKILL.md) | `skills/finishing-a-development-branch/SKILL.md` | `90017a876a` | MIT | Added ideas |
| [jason-chen-coder/dev-skills](https://github.com/jason-chen-coder/dev-skills/blob/b1c5794a60c20544108c09bbfdd4c2b5a3827cff/skills/dev-finish/SKILL.md) | `skills/dev-finish/SKILL.md` | `b1c5794a60` | MIT | Added ideas |
| [toruai/toru-claude-agents](https://github.com/toruai/toru-claude-agents/blob/884d919540decc4c9ebf5ab4922688b5bb3dec6c/skills/dev-finish/SKILL.md) | `skills/dev-finish/SKILL.md` | `884d919540` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: the sequence verify then detect then confirm the base then present the choices; a menu of three options (two on a detached head) with discard held back for an explicit request; the typed 'discard' confirmation; merge before removing anything; keeping the worktree after a pull request; capturing the worktree path before changing directory and removing from outside it; cleaning only worktrees the skill made; and the rationalizations table, cut to seven rows. Most other English sources here read as older shapes, ports or condensed rewrites of it.
- **lsy041015/orchestra**: check for uncommitted work before the menu; `git pull --ff-only`; stop at the first failed step so a merge never lands on the wrong branch; list ignored files before a worktree is removed because removal deletes them silently; never `--force` on the agent's own initiative and ask what to do with the files when removal is refused; no `git worktree prune` as part of cleanup; directory names do not prove ownership.
- **RollRollRoll/agent-toolkit**: a read-only state check first; stop and ask if changes that are not the agent's are present; remove only the agent's own debugging leftovers and do it before the final test run; no automatic stash, git clean or silent discard; and each of commit, merge, push, pull request, branch deletion and worktree removal needs its own confirmation, because choosing merge does not authorize removing the worktree. Read in Chinese.
- **rizukirr/vibekit**: a choice authorizes only that action; merging locally neither pushes nor deletes the branch; never force-push, delete a remote branch, merge with a dirty working tree or skip hooks without being asked; on a merge conflict stop and leave it for the user.
- **yimwoo/hotl-plugin**: guardrails: do not merge just because the tests passed, do not create a pull request unless that was the choice, do not delete without explicit confirmation, and leave the checkout intact on a merge conflict.
- **brunob54/superpowers-orchestrator**: the contents of a good pull request description: what changed, why, how a reviewer can verify it, and the non-obvious decisions.
- **jason-chen-coder/dev-skills**: ask what to do with uncommitted changes before a merge or pull request, leave branches, stashes and worktrees nobody confirmed alone, and ask when the owner of a workspace cannot be determined. The body mixes Chinese and English and was read as such.
- **toruai/toru-claude-agents**: when there are no tests or checks, say so explicitly instead of reporting a pass. The rest of that skill is a different job (session close-out) and was not used.

## What was changed

- The description now names the choices, lists the phrases that should trigger it ("finish this branch", "merge this", "open a PR", "clean up the worktree") and says merges, pushes, deletions and worktree removal each need the user's say-so. The upstream description is only "Use when implementation is complete, all tests pass, and you need to decide how to integrate the work".
- Merging locally no longer deletes the branch and removes the worktree as part of the same choice. Upstream does both once the merge is green without a separate question. The menu line says nothing is pushed or deleted, and cleanup is asked about afterwards. Two sources (RollRollRoll, vibekit) make a similar separation.
- `git pull` became `git pull --ff-only`, and a failed checkout or pull stops the merge.
- The base branch's commit is noted before merging, and the failure path says undoing a local merge means moving the base branch back, which is a reset and waits for the user. Upstream says only that the merge is 'local and recoverable'.
- Added an uncommitted-changes check, removal of the agent's own debugging leftovers before the final test run, pre-existing failures reported by name, and a statement for the no-tests case.
- Cleanup rules now include listing ignored files before removal and not using `git worktree prune`. Removal ordering (worktree, then branch) is kept from upstream and confirmed: git refused to delete a branch that a worktree still had checked out in a scratch repository on git 2.50.1 (Apple Git-155).
- The discard confirmation lists uncommitted files as well as commits, and notes that after the worktree and branch are gone the commits may sit in no reflog but the object can be restored by hash until git garbage-collects it. No time window is promised.
- Added an explicit never-without-being-asked list (force-push, reset --hard, merge with a failing suite or dirty tree, --no-verify, deleting branches, worktrees or remote branches, stashing or cleaning changes that are not the agent's).
- Removed 'Announce at start' and 'your human partner', and wrote the pull request step for any forge: its own command-line tool if there is one, otherwise the creation link.

## What was dropped

- Product-specific machinery: hotl-rt, HOTL_OWNER_TOKEN and scripts/hotl-finish-execution.sh (hotl-plugin); the orchestra ownership marker file and .orchestra archive step; vibekit's review-pack and verify-gate chain and vibe/<slug> branch names; the Codex branch-analysis gate (mzored); toruai's named reviewer personas, memory tool and session files.
- Discard as a menu option. It is available only when the user asks for it.
- `git worktree prune` after removal, and the hard-coded `gh pr create` with a fixed body template.
- vibekit's statement that abandoned commits stay reachable for about 90 days through the reflog, which did not hold in the scratch test, and its 'Nothing else' output compression policy.
- toruai's instruction to add no Co-Authored-By lines or AI attribution to commits. That is a repository or user policy, which this skill leaves to the user.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: Choosing 'merge locally' also deletes the branch (`git branch -d`) and removes the worktree after a green run, and the menu text does not say so. `git pull` is plain, which can create a merge commit or conflict in the base. Cleanup runs `git worktree remove` then `git worktree prune`; removal deletes ignored files in the worktree (such as a .env) without a warning, and removing a worktree that held an ignored .env succeeded silently in a scratch repository on git 2.50.1 (Apple Git-155). Ownership is decided by whether the path is under .worktrees/ or worktrees/, which does not show who created it. A failing merged result is called 'local and recoverable' without saying how. It uses 'your human partner' and 'Announce at start'.
- **lsy041015/orchestra**: The strongest on cleanup safety: lists ignored files before removal, refuses `--force`, asks what to do with files that exist nowhere else, and avoids `git worktree prune`. It is tied to an orchestra-owned-worktree marker file, a .orchestra/ records directory, an orchestra:verification-before-completion reference, Codex workers and one host's ExitWorktree tool, and its Step 6 shell block is long.
- **RollRollRoll/agent-toolkit**: Strong on authorization (each state change needs its own confirmation) and on ordering cleanup before the final test. It gives no commands for the merge or the removal, lists discard among its options, and describes itself as a unit of 'agent-toolkit' with a calling contract for other skills. Chinese throughout.
- **rizukirr/vibekit**: Tied to its own pipeline: it runs only after a review-pack 'yes' and a verify-gate 'ready', and uses vibe/<slug> branches and spec and plan paths. Its abandon option is in the menu. It says commits stay 'reachable for ~90 days via reflog' after the branch is deleted; after removing the worktree and force-deleting the branch in a scratch repository on git 2.50.1 (Apple Git-155), no reflog listed the commit, though the object still existed and `git branch <name> <hash>` restored it. Its rule 'never reset --hard on main / master / the base branch' leaves other branches unaddressed (unclear whether that is a choice).
- **yimwoo/hotl-plugin**: Depends on a run runtime (hotl-rt summary, action begin and complete, owner tokens) and a helper script that are not in the file, so a lone copy cannot execute. The guardrails section is portable.
- **brunob54/superpowers-orchestrator**: The description opens 'MUST USE' and says it is routed by using-superpowers or executing-plans, neither in the file. Its triggers include 'squash and merge' but there is no squash option. Option 1 lists 'Delete merged branch' before 'Remove worktree', an order git refuses while the worktree still has the branch checked out (verified in a scratch repository on git 2.50.1 (Apple Git-155)). The pull request step reads a session-log.md the skill does not define. It deletes and removes after a merge without a further question.
- **jason-chen-coder/dev-skills**: Refers to references/dev-baseline.md, a dev-verify and a dev-code-review skill and ../../docs/multi-agent-policy.md, none in the file. Mixes Chinese and English. Determines the base with `git merge-base HEAD main`, which prints a commit id and not a branch name. It lists no commands for the merge itself or for cleanup.
- **toruai/toru-claude-agents**: A different job: closing a work session. It delegates review to named personas (Bob, Garry, Arlo), saves learnings through a memory tool, and keeps state under ~/.claude/dev-cycles/. It tells the agent to add no Co-Authored-By lines or AI attribution to commits, which is a repository policy stated as an absolute. It deletes the review diff files it made and hard-codes `main` in `git diff main...HEAD`.
- **mzored/superpowers-cc-to-codex**: A HARD-GATE requires an MCP tool call (codex_branch_analysis) before any option is shown, so the skill cannot run without that tool. It removes the worktree after a pull request is opened (Options 1, 2 and 4), though the user needs it for review feedback. Its discard path runs `git checkout <base>` then `git branch -D` before removing the worktree; from a linked worktree the checkout is refused when the base is checked out in the main checkout, and the branch delete is refused while the worktree exists (both verified in a scratch repository on git 2.50.1 (Apple Git-155)).
- **thepragmaticbear/bearpaws**: Condensed and wrapped in custom XML-like tags with bp: namespaced references. Discard runs 'checkout base, force-delete the branch, remove the worktree', an order git refuses while the worktree holds the branch (verified in a scratch repository on git 2.50.1 (Apple Git-155)). It removes the worktree after a pull request is opened.
- **gylove1994/superpowers-deepseek-v4**: Puts 'Discard this work' in the menu as a fourth option, hard-codes `gh pr create` with a body template, and runs `git worktree prune` after removal. Otherwise it follows the upstream text closely.
- **leodorareluctant259/superpowers-zh**: Contradicts itself on cleanup: Step 5 removes the worktree for Options 1, 2 and 4, while its quick-reference table, Common Mistakes and Red Flags say to clean up only for Options 1 and 4 and keep the worktree for a pull request.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **jnmetacode/superpowers-zh**: A Chinese translation of the current obra/superpowers text: the three-option menu, the environment table, the cleanup rules and the rationalizations table match as far as they were compared. Adds version and hermes tag metadata. Nothing used beyond upstream.
- **leodorareluctant259/superpowers-zh**: A Chinese translation of an older shape of the upstream text: four options including discard, a plain `git pull`, and a Common Mistakes section. Nothing used.
- **gylove1994/superpowers-deepseek-v4**: A variant of upstream with a four-option menu that includes discard, and a Common Mistakes and Red Flags section in place of the rationalizations table. Nothing used beyond upstream.
- **mzored/superpowers-cc-to-codex**: A port that gates the finish on a Codex-backed analysis tool, for explicit invocation only (it sets disable-model-invocation). The finish steps themselves are the older upstream shape. Nothing used.
- **thepragmaticbear/bearpaws**: A condensed XML-tagged rewrite of the older upstream shape with four options. Nothing used.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Fintama/swisper-superpowers: no license declared
- Athyrr/aikit: no license declared
- Itzalive/resistance-ai: no license declared
