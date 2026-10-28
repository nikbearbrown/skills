# Sources: handoff

**This skill is a rewrite, not a copy.** Most skills in this family are short copies or adaptations of one four-paragraph instruction (write a handoff document for a fresh agent, reference artifacts instead of copying them, redact secrets, tailor to the next focus). This rewrite keeps that core and adds what the stronger variants found missing: checking the real state before writing, one concrete next step, saved versus unsaved work, what was tried and failed, verified versus assumed, and a resume procedure that compares the handoff with live state.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [the-inconvenience-store/skills](https://github.com/the-inconvenience-store/skills/blob/310e3928711c468b824831a8933a8cdc080db6a1/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `310e392871` | MIT | Primary basis |
| [max4c/skills](https://github.com/max4c/skills/blob/825b94d5c28b81d5cf1c66ce2f474dc2d3c87048/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `825b94d5c2` | MIT | Structure and wording |
| [blauwtje/exo](https://github.com/blauwtje/exo/blob/3ad0382faf50758cd4256b21efcc09217936e0e6/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `3ad0382faf` | MIT | Added ideas |
| [kopfwelt/skills](https://github.com/kopfwelt/skills/blob/87b92c0b427f64b3d7bcb7f9a1e5cf74ba10bab0/skills/workflow/handoff/SKILL.md) | `skills/workflow/handoff/SKILL.md` | `87b92c0b42` | MIT | Added ideas |
| [ziazon/zizi-skills](https://github.com/ziazon/zizi-skills/blob/424355fde697caaccd070148fb4ca2ab70c7068f/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `424355fde6` | MIT | Added ideas |
| [joesys/joesys-skills](https://github.com/joesys/joesys-skills/blob/99ea8fe198d5d2da0ec16055a0463d634e6c5a87/codex-skills/handoff/SKILL.md) | `codex-skills/handoff/SKILL.md` | `99ea8fe198` | MIT | Added ideas |
| [jcottam/agent-resources](https://github.com/jcottam/agent-resources/blob/3bf13854aab5a42aa061d5f06950bcd07d6657e1/skills/productivity/handoff/SKILL.md) | `skills/productivity/handoff/SKILL.md` | `3bf13854aa` | MIT | Added ideas |
| [oprogramadorreal/optimus-claude](https://github.com/oprogramadorreal/optimus-claude/blob/9c53dac8256455140cfeb6938bd9d3786f940c32/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `9c53dac825` | MIT | Added ideas |
| [marinvch/Cortex](https://github.com/marinvch/Cortex/blob/7287e5f9c4b569641a8950ecf3056864d58fdfd5/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `7287e5f9c4` | MIT | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [agentwolf27/claude-skills](https://github.com/agentwolf27/claude-skills/blob/d4cc0090f60fab79f9c216fef4defbf2f4e67faa/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `d4cc0090f6` | MIT | Added ideas |
| [borkweb/skills](https://github.com/borkweb/skills/blob/dbd3c369390f19aecfc11f7fb1b16143ce8bf0c9/skills/core/handoff/SKILL.md) | `skills/core/handoff/SKILL.md` | `dbd3c36939` | MIT | Added ideas |
| [sabilmakbar/claude-session-kit](https://github.com/sabilmakbar/claude-session-kit/blob/d08c19a58679ebd2b7106d2714dd4c0282d525dc/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `d08c19a586` | MIT | Added ideas |
| [iuripereira/deltaspec](https://github.com/iuripereira/deltaspec/blob/0d212d3cec337b137ddc591584f7c8c0f4829f68/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `0d212d3cec` | MIT | Added ideas |
| [SukbeomH/HExoskeleton](https://github.com/SukbeomH/HExoskeleton/blob/7fdcad7138b88d1d7d4049187d636eda0afcf3a6/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `7fdcad7138` | MIT | Added ideas |
| [jiahao-shao1/sjh-skills](https://github.com/jiahao-shao1/sjh-skills/blob/80142e9840721c1d641e254b6baf2865c9cef40d/skills/handoff/SKILL.md) | `skills/handoff/SKILL.md` | `80142e9840` | MIT | Added ideas |
| [ananthanandanan/skills](https://github.com/ananthanandanan/skills/blob/6e158023308d83110270dc3319487099930c3df6/skills/engineering/handoff/SKILL.md) | `skills/engineering/handoff/SKILL.md` | `6e15802330` | MIT | Added ideas |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/.optional/handoff/SKILL.md) | `skills/.optional/handoff/SKILL.md` | `94a3be97d9` | MIT | Added ideas |

## What was taken

- **the-inconvenience-store/skills**: the core rules shared by the shortest copies: write a document a fresh agent can continue from, keep it out of the workspace, include suggested skills, reference specs, plans, decision records, issues, commits and diffs by path or URL instead of copying them, redact secrets and personal data, and tailor it to the focus the user gives for the next session.
- **max4c/skills**: the trigger phrases for the description ("handoff", "hand this off", running low on context, starting a fresh session), the framing of the reader as an agent with zero memory, the task, state, decisions, gotchas and next-steps skeleton, the split between verified, assumed and untested, and the launchpad-not-transcript test.
- **blauwtje/exo**: pointers instead of pasted content; separating saved from unsaved work by reading the repository status and listing every uncommitted path; exactly one next step; a proven-claims line that names the command and its result; marking a decision as the user's or the session's; and the point that a handoff pasting the transcript back wastes the context a clear just freed.
- **kopfwelt/skills**: demoting unchecked claims to assumptions, writing down failed approaches, redacting and then re-reading the finished text for secrets, asking what the next session is for, the distinction between a handoff and compacting, and the argument that temporary directories get cleaned out.
- **ziazon/zizi-skills**: re-checking git and pull request state before writing because chat memory runs behind the disk; labelling claims inherited from an earlier handoff and re-measuring the load-bearing ones; stating the verification method rather than only the result; dating environment claims and giving the command that re-checks them; recording how a working system breaks; an inventory of processes the session started (changed from stopping them to listing them); never overwriting a handoff that has not been read; converting relative dates to absolute ones.
- **joesys/joesys-skills**: the resume flow that compares the handoff with live repository state and stops on drift instead of reconciling it; the rule that a handoff cannot grant new permission to push, delete or publish; treating only commands actually run as evidence; distinguishing unknown from not decided; never overwriting an existing handoff; never committing or sharing it automatically.
- **jcottam/agent-resources**: skipping a handoff when nothing is left to continue, a do-not-redo list of failed approaches, a verified-facts versus assumptions split, the resume step of restating the goal and first step and then acting, and warning when the repository has moved since the handoff was written.
- **oprogramadorreal/optimus-claude**: sorting artifacts by whether they exist on the remote and inlining only the unpushed or untracked fragments that carry a decision; trusting repository state over chat memory when they conflict; the classes of secret to redact (keys, tokens, passwords, connection strings, secret files by variable name only); re-reading the written file for secrets; never committing the handoff itself.
- **marinvch/Cortex**: saying what was redacted and where so the next agent knows a value exists, the rule that a handoff is not a substitute for committing, and naming the branch and working-tree state.
- **xu91102/claude-everything-Workflow**: writing only on the user's explicit request, using a private file and never overwriting an existing path, marking uncertainty instead of inventing facts, reporting the path together with anything omitted or redacted, and not continuing the old work after returning the handoff.
- **agentwolf27/claude-skills**: treating what was tried and did not work as the most valuable paragraph, accepting half-finished as an honest state, naming the blocker, and saying what was not checked.
- **borkweb/skills**: writing "None." under an empty section instead of padding or inventing, leading with next steps, and a fixed section order.
- **sabilmakbar/claude-session-kit**: recording decisions that were reversed, and why, so the next session does not relitigate them, and stating open work as its exact current state.
- **iuripereira/deltaspec**: writing a record only for a session with real progress (a one-off question gets no file), keeping intent and progress rather than what the next session can read from the code, and ending with a one-line prompt to start the next session.
- **SukbeomH/HExoskeleton**: the rule that a failing test at handoff time is recorded with its output and passed on, not fixed as part of wrapping up. This source is in Korean; I read it in full.
- **jiahao-shao1/sjh-skills**: printing the handoff in the conversation for the user to paste into the next session, and asking the user to fill gaps when the context is not enough.
- **ananthanandanan/skills**: the rule never to invent paths, line numbers, commits or counts, and to omit them when unsure.
- **rengwu/wayfinder-maps**: marking suggested skills as applying only if the next agent has them, and the fallback of the temporary directory when there is no repository.

## What was changed

- The description now lists the phrases a person would type ("hand off", "wrap up", "save state", "I'm running out of context", "we'll continue later") and a not-for clause. Most sources describe the skill in one line with no phrases.
- Rewritten as one self-contained file with no references to companion scripts, templates, other skills, plugin namespaces or a particular agent harness.
- The sources disagree on where to write the file (the OS temporary directory, a committed .plan folder, docs/, .handoffs/, .claude/handoffs/, a path under the git directory, the conversation). The rewrite defaults to a file in the temporary directory so the user's working tree is not changed unasked, says that temporary files get cleaned, asks where to put it when the work will outlive that, and allows printing it in the conversation. This is a judgement, not a tested choice.
- The sources also disagree on whether to check the repository before writing (ziazon, optimus, exo say yes; ananthanandanan says do not re-read anything when context is nearly full). The rewrite checks with read-only commands and lets the real state win over memory.
- Added a resume section that compares the handoff with live state and asks before continuing on drift. Only a few sources cover resuming at all.
- Anything that acts on the user's repository (committing, pushing, pruning, killing processes, archiving a session) was removed or made conditional on the user asking.
- Dropped numeric limits on length. Where a source gave one it gave no basis. The rewrite says a page or two usually does it and to cut if it reads like a meeting recap.

## What was dropped

- The launch of a background agent through one command-line tool (mattpocock/skills claude-handoff). The rewrite only mentions that any text used as an agent's prompt needs the same redaction.
- Committing and pushing as mandatory steps (SukbeomH/HExoskeleton), force-killing processes by port, pruning merged branches and worktrees, and archiving the session as the final action (ziazon/zizi-skills). None asks the user first.
- Cross-machine session bundling, session splitting and the hook that surfaces pending handoffs (sabilmakbar/claude-session-kit); they depend on shell scripts that are not in the skill file.
- Front matter with a YAML schema, a workspace-id script and a latest-copy convention (jcottam/agent-resources); they depend on a script that is not in the file and a fixed folder in the home directory.
- Obsidian vault refreshes, resume chips, per-skill learnings sweeps, model recommendation lines and a skills review (ziazon/zizi-skills); specific to that author's setup.
- The multi-repo detection, plugin commit command and interactive enhance-or-overwrite prompt (oprogramadorreal/optimus-claude); they depend on that plugin and a question tool.
- Codex-specific instructions about agent liveness and run ledgers (borkweb/skills).
- The instruction for the fresh session to delete the handoff and its directory after use (xu91102/claude-everything-Workflow). The rewrite leaves removal to the user.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: The claude-handoff variant launches a background agent with a specific command-line tool and passes the summary as the agent's prompt, so it only works in that host, and the summary becomes a prompt, which makes its redaction line load-bearing. Its content rules are four short paragraphs.
- **the-inconvenience-store/skills**: The handoff file is four short paragraphs. Its description is one line with no trigger phrases. It tells the agent to save to the OS temporary directory, which other sources argue gets cleaned out. Its claude-handoff file has the same bytes (same SHA-256) as the one in mattpocock/skills.
- **CapitalCantrip/quality-gates**: Byte-identical (same SHA-256) to Bossmann007/cursor-kit. It tells the agent to name which skills the next agent should "call the Skill tool for", a tool name that only some hosts have.
- **rengwu/wayfinder-maps**: Same four paragraphs, but it saves into a committed .plan/handoffs folder and, if there is no repository, the temporary directory, so the family disagrees on where a handoff goes.
- **max4c/skills**: No defects found beyond OS-specific path hints ($TMPDIR on macOS, /tmp as fallback). Its description has explicit trigger phrases, unlike the shorter copies.
- **blauwtje/exo**: Replaces any handoff already at the target path without asking (it says the old state is what the clear discards; unclear whether that is intended as a choice). Refers to a planning skill and a /clear command that are not in the file, and fixes a path under the git directory.
- **kopfwelt/skills**: Depends on scripts/new-handoff.sh, references/document-template.md and a companion wip skill, none of which are in the downloaded file.
- **ziazon/zizi-skills**: About 33 KB, much of it tied to one author's setup: a LOCAL.md file beside the skill, git-sync, done and status-update skills, resume chips, a vault note and an archive-session call. It instructs force-killing processes by port, pruning merged branches and worktrees, and pushing a learnings file immediately, with no confirmation step. It states a "60-90s per-tool latency" for two tools it rejected, with no method given. The advice on checking real state, inherited claims and stale environment claims is concrete and is where most of its value lies.
- **joesys/joesys-skills**: Depends on helpers/handoff_state.py, two reference files and a ../shared/report-style.md that are not in the downloaded file, and uses Codex-style $handoff invocation. The drift classification (exact, advanced, drifted, unverifiable) is computed by the missing helper.
- **jcottam/agent-resources**: Refers to scripts/workspace-id.sh, which is not in the file, writes under a fixed ~/.agents/handoffs/ folder, mentions Cursor project folders and a cursor-chat source, and states a budget of 120 lines (about 2,500 words) with no basis.
- **oprogramadorreal/optimus-claude**: Uses a question tool, a $CLAUDE_PLUGIN_ROOT reference file and a /optimus: command, so a lone copy has dangling references.
- **marinvch/Cortex**: Adds rituals specific to that project (/dream, /catch-me-up), a vault, and an employer-firewall rule. It credits mattpocock/skills as the upstream of the instruction body.
- **xu91102/claude-everything-Workflow**: Points the fresh session at skills/using-superpowers/SKILL.md, which is not in the file, and tells it to delete the handoff and its directory. It credits mattpocock/skills at a pinned revision as its origin.
- **agentwolf27/claude-skills**: Depends on a local Pulse plan tool, PLAN.md, PROGRESS.md and TASKS.md, and a house-files skill for templates, and uses inline shell-command syntax in the skill text.
- **borkweb/skills**: Fixes exactly eight headings, which is a choice; unclear whether it suits human readers as well as agents. Includes a paragraph specific to Codex runs and agent ids.
- **iuripereira/deltaspec**: The body is in Portuguese although the bundle labels it English. It is built around that project's own records (debts registry, ADR numbers, python scripts via a plugin root), so it is not usable on its own.
- **SukbeomH/HExoskeleton**: Korean. Its iron laws include "no session end without a git push" and a commit step, and it calls scripts and a commit skill from its own repository. Pushing without asking the user is unsafe as a default.
- **sabilmakbar/claude-session-kit**: Two modes (bundle for another machine, split a session) that rely on shell scripts under a home folder and a hook. If the scripts are missing, the skill says to report that and not work around it.
- **jiahao-shao1/sjh-skills**: 698 bytes and prints a seven-heading summary. It says nothing about redacting secrets.
- **ananthanandanan/skills**: Writes into docs/ inside the workspace by default, which contradicts the temporary-directory sources, and tells the agent not to re-read files or run a self-check because context is nearly exhausted. Unclear whether that is a flaw or a deliberate trade-off. Refers to skills with an ank: prefix and lists allowed tools in its front matter.
- **thewinci/local-rag**: Its steps call three tools that belong to that project's own server, so it cannot run elsewhere.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **mattpocock/skills**: skills/in-progress/claude-handoff/SKILL.md. The variant that starts a background agent with the summary as its prompt. Read in full; nothing taken beyond what the primary basis already holds.
- **the-inconvenience-store/skills**: in-progress/claude-handoff/SKILL.md. Same bytes as the mattpocock/skills claude-handoff file; read once.
- **CapitalCantrip/quality-gates**: The short family text, saving to the temporary directory. Same SHA-256 as Bossmann007/cursor-kit.
- **Bossmann007/cursor-kit**: The short family text, byte-identical to CapitalCantrip/quality-gates.
- **qoderai/better-harness**: A test fixture: a description and one sentence (record evidence without copying private content). Nothing to take.
- **thewinci/local-rag**: A three-step wrap-up that calls that project's own annotate and checkpoint tools; useful only inside that tool.
- **heliohq/ship**: Named handoff, but the job is shipping finished work: verify, commit, push, open a pull request, watch checks and fix until merge-ready. I read the front matter, the opening and the headings. A different job from a session handoff; it overlaps the finishing-a-development-branch bundle.
- **statsclaw/statsclaw**: Named handoff, but it is a protocol for passing artifacts between teammate agents through a leader in that project's two-pipeline design. I read the opening and the headings. Project-specific.
- **panda850819/pandastack**: Named handover, but the job is giving one bounded, file-scoped build unit to a fresh worker while the source agent keeps review and git. It is tied to a terminal multiplexer and to scripts in its own repository, and overlaps delegation rather than session handoff.
- **dadwadw233/team-collab-skills**: A thin wrapper that hands everything to a separate team-collab-protocol skill and stops if it is missing. Nothing to take.
- **vadimchernets/pocketcall**: Named handover, but it is about writing short answers for someone reading on a phone and where finished work goes. A different job.
- **leobbaroni/cockpit**: Named handoff, but it is end-of-phase packaging: a project log, a how-to-run guide, a user manual and a delivery cleanup. Its cleanup rule (list candidate junk first and get confirmation before deleting anything you did not create) is sound. A different job, specific to its project files.
- **SeokRae/sr-obsidian**: Korean. Builds a narrative handover note for an incident, feature or service from records in an Obsidian vault. I read its description, headings, note format and rules. Tied to that vault layout and a collector subagent. Its rule that every statement needs a source, and that an unrecorded reason is written as unrecorded rather than invented, agrees with the no-invented-facts rule used here.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Kalabint/llm-tooling: AGPL-3.0
- nandyalu/claude-session-kit: no license declared
- Mohammed-Abdelhady/hyperflow: no license declared
