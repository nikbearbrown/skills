# Sources: prototype

**This skill is a rewrite, not a copy.** It keeps the shape of the version most others copy (mattpocock/skills): write the question, build the cheapest artifact that answers it, keep the answer and let the code go. It adds a third kind of probe for library, API and approach questions, a limits-and-honesty rule, and a safer finish.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/prototype/SKILL.md) | `skills/engineering/prototype/SKILL.md` | `84fdeffd12` | MIT | Primary basis |
| [nyelonong/galdr](https://github.com/nyelonong/galdr/blob/5a1361fa0980ad991a8938382051b69f78a998de/skills/prototype/SKILL.md) | `skills/prototype/SKILL.md` | `5a1361fa09` | MIT | Added ideas |
| [maajix/Plumbline](https://github.com/maajix/Plumbline/blob/7eee82bfe126a679a93c458b5639808d9824098a/skills/prototype/SKILL.md) | `skills/prototype/SKILL.md` | `7eee82bfe1` | MIT | Added ideas |
| [mascah/skills](https://github.com/mascah/skills/blob/3490744bd9065a67fbff94a731c7386dfd5057a2/skills/prototype/SKILL.md) | `skills/prototype/SKILL.md` | `3490744bd9` | MIT | Added ideas |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/prototype/SKILL.md) | `skills/prototype/SKILL.md` | `94a3be97d9` | MIT | Added ideas |

## What was taken

- **mattpocock/skills**: the framing (a prototype is throwaway code that answers a question and the question decides the shape), the two branches (a logic or state-model probe and a set of UI variants) with their one-line designs, the rules for every prototype (throwaway and clearly marked, one command to run, no persistence by default, skip the polish, surface the state), the default-by-surrounding-code rule when the question is ambiguous, and the idea of keeping the answer and a throwaway branch while main keeps only the decision. The LOGIC.md and UI.md files it points to were not in the audited bundle, so the logic and UI designs were written from its one-line descriptions.
- **nyelonong/galdr**: writing the question down before any code and refusing to prototype without one, the split between a pure core and a throwaway shell, putting every variant of a comparison behind one switch so they run under identical conditions, restarting when the question changes shape, and handing over validated behaviours as the test list rather than the prototype's code.
- **maajix/Plumbline**: the question stated as what is being decided and which answer would change the plan, running the scenarios yourself first and treating the answer as what the state did, putting a product-level surprise to the user as one concrete situation instead of "does this look right", leaving the prototype branch unmerged, not pushing it without being asked, and staging files by path.
- **mascah/skills**: settling question, limits and observable evidence before building, staying inside authorized bounds (no production routes, credentials or data writes), running representative cases including failure conditions, stating the mocks and what they cannot establish, preserving failure evidence that changes the conclusion, the report shape (question, how to run, observation, verdict, limits), not promoting a promising prototype automatically, and abandoning a failed premise with the evidence.
- **rengwu/wayfinder-maps**: the point that the answer is the only part worth keeping, leaving a placeholder for the verdict when the user is not around, the allowance that a logic probe can be a small terminal program, and run-command examples beyond the JavaScript ones.

## What was changed

- The description now lists the three kinds of question, the phrases that should trigger it ("prototype this", "spike it", "mock it up", "try both approaches") and a "not for" clause. The primary's description is two sentences and mentions only logic and UI.
- Rewritten as one self-contained file. The logic and UI designs the primary delegates to LOGIC.md and UI.md are now short sections; since those files were not available, they were written fresh from the one-line descriptions in the sources.
- Added a third kind, the feasibility probe (does a library, API or approach behave as needed; is X or Y better), from galdr and mascah. The primary covers only logic and UI.
- The finish no longer tells the agent to commit the prototype to a branch and leave a pointer on "the implementation issue", which assumes a git host and an issue tracker. It now says to record the answer where the next reader will look, offers the branch as an option to the user, and deletes only files the agent created, only after the answer is recorded and the user agrees.
- Run-command examples are generic (a task runner, python, make, cargo) instead of pnpm and bun.
- Added a worked example and a short list of signs that a prototype is drifting into production code.

## What was dropped

- galdr's ties to its own plan, tdd, shape and continue skills, its memory-progress.md decision-line format, its "Iron Law exemption" section, the Go build-tag and Rust feature-flag specifics, and its disable-model-invocation setting.
- Plumbline's effort, shape, write-spec and cut-slices flow, its worktree command sequence, its ticket-lifecycle.md commit convention, and its rule that UI prototypes never run inside an effort.
- pandastack's host-specific frontmatter keys and its converge mode, which lives in a file that was not fetched.
- mascah's pointer to references/discipline.md and its discovery, spec and ADR targets.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: Sends the reader to LOGIC.md and UI.md, which are not part of the SKILL.md, so a lone copy has dangling references to the two branches that hold the actual designs. The description names logic and UI questions only and has no "not for" clause. The last rule tells the agent to commit the prototype to a branch and leave a pointer on the implementation issue without asking the user, and assumes an issue tracker exists.
- **rengwu/wayfinder-maps**: Still links LOGIC.md and UI.md, which are not in the folder. Ends by telling the agent to delete the prototype or fold it into the real code, without saying to delete only what it created or to confirm first (unclear whether that was intended).
- **nyelonong/galdr**: Written for its own toolchain: it names plan, tdd, shape and continue skills, a memory-progress.md file and a project "Iron Law", none of which a lone copy has, and it sets disable-model-invocation so it never triggers on its own. It lists three conditions for its exemption and then says "if either stops being true". It allows a prototypes/ graveyard directory in the working tree while also saying the prototype must not stay in the tree as active code (unclear how those fit together).
- **maajix/Plumbline**: Depends on its own flow (shape, write-spec, effort, cut-slices, hold-the-line, cold-read), on a ${CLAUDE_PLUGIN_ROOT} file path, and on LOGIC.md and UI.md, so it cannot be used alone. The file credits Matt Pocock's skill as its origin. Its git guidance (stage by path, ask before pushing) is sound.
- **mascah/skills**: Points to references/discipline.md, which is not in the folder, and to discovery, spec and ADR documents that only exist in its own project. The description has no trigger phrases and no "not for" clause.
- **panda850819/pandastack**: The description opens with a sentence about overriding a production-build reflex before saying what the skill does, which is hard to match against a request. Its frontmatter uses host-specific keys (reads, writes, domain, classification). It refers to the skills grill, ui and wayfinder and to LOGIC.md and UI.md, none of which are present.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **the-inconvenience-store/skills**: Byte-identical to mattpocock/skills (same SHA-256).
- **Bossmann007/cursor-kit**: The mattpocock/skills text with punctuation changed (em dashes replaced by commas, colons and brackets); the diff shows no change of content.
- **panda850819/pandastack**: Same structure and five of the same rules as mattpocock/skills, with the logic branch described as a terminal program. It adds a "converge" mode of repeated UI rounds, which is defined in UI.md, a file that was not fetched, so nothing distinct was taken.
- **RollRollRoll/agent-toolkit**: A Chinese translation of the mattpocock/skills text: the same two branches and the same six rules, with links pointing to references/logic.md and references/ui.md.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- lukekeith/builder: no license declared
