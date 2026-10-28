# Sources: using-git-worktrees

**This skill is a rewrite, not a copy.** It keeps the order of work of the version the others copy (obra/superpowers: detect existing isolation, prefer the host's own tool, fall back to git, check the ignore rule, set up, check a clean baseline, report) and changes the steps that edited or committed to the user's repository without asking. The git behaviours it states were checked in a scratch repository on git 2.50.1 (Apple Git-155); the skill itself has not been run against real tasks.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/using-git-worktrees/SKILL.md) | `skills/using-git-worktrees/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/using-git-worktrees/SKILL.md) | `skills/using-git-worktrees/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [cheng6563/litepowers](https://github.com/cheng6563/litepowers/blob/0ac11c94da5701389e645e168389b359e44f4849/skills/git-worktrees/SKILL.md) | `skills/git-worktrees/SKILL.md` | `0ac11c94da` | MIT | Added ideas |
| [jamesrochabrun/skills](https://github.com/jamesrochabrun/skills/blob/2482c176372299c92af01f8414a67172f324e8db/skills/git-worktrees/SKILL.md) | `skills/git-worktrees/SKILL.md` | `2482c17637` | MIT | Added ideas |
| [tapway/tapway-superpowers](https://github.com/tapway/tapway-superpowers/blob/775a7b0ebe5e6433ef67d90270ee00b1a3cb2988/skills/git-worktrees/SKILL.md) | `skills/git-worktrees/SKILL.md` | `775a7b0ebe` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: the order of work (detect existing isolation, then the host's native tool, then the git fallback), the git-dir versus git-common-dir comparison with a submodule check and the branch versus detached-head report, the ignore check before creating a project-local directory, per-ecosystem setup, the clean-baseline test run, the report format and the sandbox-blocked case. The rationalizations table became a short mistakes table. Most other English sources in this family read as copies, ports or condensed rewrites of it; litepowers, tapway and jamesrochabrun are independent.
- **lsy041015/orchestra**: a small safe edit does not need a worktree; probing the ignore rule with a trailing slash so a directory-only pattern matches before the directory exists; resolving the location from the repository root; stopping when the branch or path already exists instead of reusing it; not creating a safety-only commit; installing Python requirements only into an active virtual environment; and the warning that a host tool may start from the remote's default branch, kept as 'check the starting commit' because it is one source's claim about one host.
- **cheng6563/litepowers**: for a repository nested inside an outer one: find the root of the repository that owns the code first, compare the new worktree's git-common-dir with that repository's afterwards, and never delete a worktree made in the wrong repository before its changes are known. Also the use of the repository's local exclude file instead of editing tracked files. The body is in Chinese and was read as such.
- **jamesrochabrun/skills**: one worktree and one branch per parallel agent, and a sibling directory as an alternative location.
- **tapway/tapway-superpowers**: the gotchas: each worktree needs its own dependencies and env files, a branch can be checked out in only one worktree, and a worktree directory beside the repository avoids the ignore question.

## What was changed

- The description now says what the skill does, lists the phrases that should trigger it ("use a worktree", "isolate this work", "don't touch my branch") and has a not-for clause. The upstream description is only "Use when starting feature work that needs isolation from current workspace or before executing implementation plans" plus a short note on the mechanism.
- Rewritten as one self-contained file with no named host tools, no companion files, no plugin namespace and no persona. The one pointer to another skill is finishing-a-development-branch, written in the same refactor.
- When the chosen directory is not ignored, upstream says to add it to .gitignore and commit. Here the default is the repository's local exclude file, which changes nothing tracked; .gitignore or a commit happen only with the user's say-so.
- Consent: upstream asks before creating a worktree unless a preference is declared; one source (orchestra) says an already-authorized task needs no routine consent round. The skill asks once, only when neither the user nor the project's instructions say anything, and says a small edit may stay in place.
- Sandbox-blocked creation: upstream continues in the current directory after telling the user. Here the agent tells the user and continues in place only if they agree.
- The ignore probe uses a trailing slash (from orchestra). Without it, a directory-only rule such as .worktrees/ reported 'not ignored' while the directory did not exist yet, in a scratch repository on git 2.50.1 (Apple Git-155).
- The report gains a 'created by me in this session' line, so a later cleanup step can tell which worktrees it may touch. Upstream and its copies infer ownership from the directory name.
- Added 'no tests exist' as a separate baseline outcome, a rule not to copy .env files or credentials into the new worktree without being asked, and an explicit list of what the skill does not do by itself (remove, prune, force, reset, commit). These are the author's additions, not taken from a source.
- Removed 'Announce at start' and 'your human partner'.

## What was dropped

- The four wrapper scripts and three reference files that jamesrochabrun/skills points at, its /init advice and its Claude Code session instructions.
- jamesrochabrun's merge-to-main-and-push patterns, its git reset --hard troubleshooting entry, and its numbers (3-5 worktrees 'for best performance', weekly cleanup, daily sync), none of which comes with a basis.
- The Windows PowerShell blocks and the Ralph Wiggum integration from xenitV1/claude-code-maestro.
- The global ~/.config/<vendor>/worktrees location found in several copies, which is tied to one vendor's directory name. A sibling directory covers the same need.
- orchestra's ownership marker file and its long path-resolution shell function; litepowers' realpath and cygpath code and its examples drawn from the author's own Windows paths.
- tapway's references to its own slash commands (/simplify, /review, /pr, /cleanup) and a tdd skill.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: If the directory is not ignored it says to add it to .gitignore and commit, which changes the user's repository without asking. The ignore check `git check-ignore -q .worktrees` has no trailing slash: with a directory-only rule and no such directory yet it reported 'not ignored' in a scratch repository on git 2.50.1 (Apple Git-155), so the default path would trigger an unneeded edit and commit. It says GIT_DIR differs from GIT_COMMON inside a submodule; in a plain one-submodule test on the same git version they were equal, so the stated reason for the superproject check did not reproduce (the check itself is harmless). It runs `pip install -r requirements.txt` with no check of which interpreter is active, names host tools (EnterWorktree, WorktreeCreate), and uses 'your human partner'. Its sandbox fallback works in the user's current checkout without asking.
- **lsy041015/orchestra**: The closest to a safe version of upstream: it probes the ignore rule correctly, refuses to reuse an existing branch or path, and avoids a safety-only commit. It still ties ownership to an orchestra-owned-worktree marker file and names a Claude Code tool and its worktree.baseRef setting; the claim that the tool branches from origin's default branch was not verified here. The path-resolution shell function is long for the job.
- **cheng6563/litepowers**: A distinct skill for repositories nested inside an outer one, not a copy of upstream. It uses `realpath -m`, which the realpath on macOS rejects ('illegal option -- m' on the machine used for this audit). Its examples contain the author's own local Windows paths and project names. The body is Chinese with an English sentence appended to the description.
- **jamesrochabrun/skills**: The downloaded SKILL.md refers to scripts/create_worktree.sh, list_worktrees.sh, cleanup_worktrees.sh and sync_worktree.sh and to three files under references/, none of which is in the file. Its troubleshooting suggests `git reset --hard origin/main` to throw away a worktree's changes, and its patterns run `git checkout main`, `git merge` and `git push origin main` with no confirmation. It gives '3-5 worktrees max for best performance' and fixed cleanup and sync cadences with no basis. It says a branch name such as feature/my_feature causes 'fatal: invalid reference'; `git worktree add -b feature/my_feature` succeeded in a scratch repository on git 2.50.1 (Apple Git-155). It uses emoji and box-drawing output and the Claude Code /init command.
- **xenitV1/claude-code-maestro**: Offers `git worktree remove --force` for uncommitted changes in its cleanup section with no confirmation step. Wraps the text in custom XML-like section tags, uses emoji, refers to @-skills that are not in the file, and has a Ralph Wiggum section that depends on another tool.
- **gylove1994/superpowers-deepseek-v4**: Adds an Integration paragraph that depends on a skill and a session record (confirming-worktree-before-edit, 'worktree consent') that are not part of this file. The step headings go Step 0, Step 1, Step 3, Step 4: there is no Step 2, though the text says 'Skip to Step 3'.
- **mzored/superpowers-cc-to-codex**: A header comment says it ships under the superpowers: namespace and that the upstream skill should be disabled when this one is active. It tells the agent to add the directory to .gitignore and commit ('Fix broken things immediately'), and its Integration section names skills that are not in the file.
- **thepragmaticbear/bearpaws**: A condensed rewrite wrapped in custom XML-like tags, with bp: namespaced skill references and a bearpaws-specific global directory. It adds to .gitignore and commits 'immediately'.
- **tapway/tapway-superpowers**: Short and accurate as far as it goes, but its workflow ends in the template author's own slash commands and tells the agent never to push manually, a policy of that template. It has no baseline-test step and no check for an existing worktree.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **jnmetacode/superpowers-zh**: A Chinese translation of the same text as obra/superpowers: the step structure, commands, quick-reference table and rationalizations table match as far as they were compared. Adds version and hermes tag metadata. Nothing used beyond what upstream gave.
- **leodorareluctant259/superpowers-zh**: A Chinese translation of an older shape of the upstream text: directory priority is existing directory, then CLAUDE.md, then ask; it has a global ~/.config/superpowers option and a worked example, and no Step 0 detection or native-tool step. It cites 'Jesse's rule' for committing the .gitignore change. Nothing used.
- **gylove1994/superpowers-deepseek-v4**: A variant of upstream: adds a consent-record paragraph tied to another skill, a legacy global directory check, and a Common Mistakes and Red Flags section in place of the rationalizations table. Nothing used beyond upstream.
- **mzored/superpowers-cc-to-codex**: A port of the older-shaped upstream text (no Step 0 detection) with a provenance comment. Directory priority is existing directory, CLAUDE.md, then ask. Nothing used.
- **thepragmaticbear/bearpaws**: A condensed XML-tagged rewrite of the older-shaped upstream text. Nothing used.
- **xenitV1/claude-code-maestro**: An expansion of the older-shaped upstream text with Windows PowerShell equivalents, a cleanup section and extra integration notes. Nothing used.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Fintama/swisper-superpowers: no license declared
- FlameMida/spec-dev: no license declared
- orkeren21/shipshape: no license declared
- Itzalive/resistance-ai: no license declared
