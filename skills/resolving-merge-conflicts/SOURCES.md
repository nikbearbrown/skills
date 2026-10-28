# Sources: resolving-merge-conflicts

**This skill is a rewrite, not a copy.** The four sources are one 921-byte five-step text, two copies of it and a version extended for one project. This skill keeps the five steps, replaces the absolute 'never --abort' with a stop-and-ask rule, and adds a section of git mechanics written by the author. That section is not from any source; its commands were run in a scratch repository on git 2.50.1 (Apple Git-155). The skill itself has not been run against real conflicts.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/resolving-merge-conflicts/SKILL.md) | `skills/engineering/resolving-merge-conflicts/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [MokeyBytes/capstan](https://github.com/MokeyBytes/capstan/blob/77e71637a8eb0b66f83082d3678be540c463c289/skills/resolving-merge-conflicts/SKILL.md) | `skills/resolving-merge-conflicts/SKILL.md` | `77e71637a8` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: the five steps: see the state of the merge or rebase; find the primary sources for each conflict and the original intent; resolve each hunk, keeping both intents where possible, choosing the side that matches the merge's goal when they are incompatible, and not inventing behaviour; run the project's checks (type check, tests, format) and fix what the merge broke; finish the merge or continue the rebase to the end. The text of this file reappears byte for byte in one other source, with one character changed in a second, and as the base of a third, so it is treated as the origin; the direction of copying was not checked against commit dates.
- **MokeyBytes/capstan**: the exception for a conflict whose only resolution would be behaviour neither side has, or one that shows two lines of work were never independent: treat it as a problem to report, not a merge to force. Changed to 'stop with the conflict in place and ask', since the source's follow-up (abort) relies on its own setup. Its Capstan file paths were not taken.

## What was changed

- The description now says what the skill does, lists the phrases that should trigger it ("CONFLICT", "unmerged paths", "rebase in progress", "fix the merge conflicts") and has a not-for clause. The source description is one sentence: "Use when you need to resolve an in-progress git merge/rebase conflict."
- 'Always resolve; never --abort' was replaced. Abort restores the repository to its state before the operation, so it is the user's way out; it also discards every resolution made so far and can fail to restore uncommitted changes that were present at the start (the git-merge manual says so). The skill does not abort or start over on its own, stops with the conflict in place when the only resolution would invent behaviour, and runs an abort only when the user asks.
- 'Stage everything and commit' became staging the resolved files by name, checking git status, and concluding with git commit, git cherry-pick --continue or git rebase --continue. Pushing is left out; after a rebase it would need a force-push, which only happens on explicit request.
- Added by the author from general git knowledge, not from any source: showing the common ancestor with `git checkout --conflict=diff3`, listing unmerged paths with `git diff --name-only --diff-filter=U` and `git log --merge`, the reversal of 'ours' and 'theirs' in a rebase, regenerating generated and lock files instead of hand-merging them, treating delete/modify, rename and binary conflicts as decisions, and checking for leftover markers with `git diff --check`. The commands were run in a scratch repository on git 2.50.1 (Apple Git-155).
- Added a report section and a note that mid-rebase the tree is only partly replayed, so full checks run at the end.

## What was dropped

- Capstan's file paths (.capstan/effort/plan.md, spec.md, decisions.md) and its reference to a decision-record skill.
- The instruction to abort when slices were not independent, which depends on Capstan's model of one branch per builder.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: The description is a single sentence with no phrases a person would type and no not-for clause. 'Always resolve; never --abort' removes the user's way out, and it collides with 'Do not invent new behaviour' when the only resolution needs new behaviour; the file does not say what to do then. 'Stage everything and commit' can sweep in untracked files unrelated to the merge. It says nothing about conflicts that are not text hunks (delete/modify, binary, generated files), about leftover markers, about the ours/theirs reversal in a rebase, or about not pushing afterwards.
- **MokeyBytes/capstan**: Tied to the Capstan workflow: it reads .capstan/effort/plan.md and spec.md, writes to decisions.md in a document home, and refers to Builders and a decision-record skill, none in the file. Its abort exception relies on 'every Builder's work sits on its own branch, so an abort costs the merge and nothing else', which holds only in that setup.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **the-inconvenience-store/skills**: Byte-identical to mattpocock/skills: the SHA-256 values in the bundle match and diff reports no difference. Nothing separate to use.
- **Bossmann007/cursor-kit**: A near copy of mattpocock/skills: diff shows one changed character in step 4, an em dash replaced by a comma. Nothing separate to use.
