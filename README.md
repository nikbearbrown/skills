# skills

Claude skills, audited and rewritten.

Most skills in the wild are copies of copies: someone finds one, clones it into their repo, and the next person clones that. The same skill turns up dozens of times, usually with a few edits, a different name, a missing companion file, or a number nobody measured. This repository holds one canonical version of each useful skill, built from the best of the versions that exist, with every source cited.

**Skills here are original implementations or rewrites, not copies.** Open `skills/<name>/SOURCES.md` to see the provenance and references. Rewrites cite source repository commits, what was retained, and what changed.

Browse them, with search and the full text of each, at **https://www.bearbrown.co/skills**.

## Skills

<!-- skills:start -->
| Skill | What it does |
|---|---|
| [`brainstorming`](skills/brainstorming/SKILL.md) | Turn an idea into a design the user has agreed to before any code is written - read the project, ask one question at a time, compare two or three approaches, present the design in sections, try to break it, and record it for sign-off |
| [`codebase-design`](skills/codebase-design/SKILL.md) | Design deep modules - a lot of behaviour behind a small interface, placed at a clean seam and tested through that interface |
| [`dispatching-parallel-agents`](skills/dispatching-parallel-agents/SKILL.md) | Split two or more truly independent problems across parallel agents or workers, one focused brief each, then integrate and verify the combined result |
| [`domain-model-design`](skills/domain-model-design/SKILL.md) | Design the entities, relationships and rules of a system so the model itself forbids invalid states - name things in the domain's own words, state each entity's invariant, decide what owns what, separate entities from value objects, draw aggregate boundaries around what must change together, and make forbidden states unrepresentable or flag them as runtime-guarded |
| [`domain-modeling`](skills/domain-modeling/SKILL.md) | Build and sharpen a project's shared domain language while a design is being made - challenge vague or overloaded terms, break them with edge-case scenarios, check them against the code, and write resolved terms into a glossary and hard-to-reverse decisions into ADRs as they settle |
| [`executing-plans`](skills/executing-plans/SKILL.md) | Carry out a written implementation plan in the current session - question the plan before touching anything, work through the tasks in order, check each one against real command output, stop and ask when blocked or when the plan itself is wrong, and finish with a report of what was done and where it deviated |
| [`finishing-a-development-branch`](skills/finishing-a-development-branch/SKILL.md) | Wrap up finished work on a git branch - verify the tests, check for uncommitted changes, confirm the base branch, then present the integration choices (merge locally, push and open a pull request, keep as is) and carry out only the one the user picks |
| [`grilling`](skills/grilling/SKILL.md) | Interview the user relentlessly about a plan, design, decision or idea until every branch of the decision tree is resolved and nothing is silently assumed, before anything is built |
| [`handoff`](skills/handoff/SKILL.md) | Write a handoff so a fresh session, another agent or a person can continue unfinished work without re-deriving it: the goal, what is done and what is not, decisions and why, what was tried and failed, what was checked versus assumed, and one exact next step |
| [`improve-codebase-architecture`](skills/improve-codebase-architecture/SKILL.md) | Survey an existing codebase for architectural friction and turn it into a short, ranked list of deepening candidates (shallow modules, pass-through layers, scattered knowledge, leaked ordering or error rules, code that is hard to test through its interface), then work through the one the user picks |
| [`performing-code-review`](skills/performing-code-review/SKILL.md) | Review a diff, branch, pull request or set of files as the reviewer - pin the exact change and its base, check it against the spec and the repo's own standards, find real defects that have a reachable trigger, verify every finding against the code, and report severity-ordered findings plus what was not checked |
| [`prototype`](skills/prototype/SKILL.md) | Build a throwaway prototype that answers one design question before the real build - whether a state model or piece of logic holds up on awkward cases, what a screen could look like, or whether a library, API or approach behaves the way you need |
| [`qualtrics`](skills/qualtrics/SKILL.md) | Audit or design a survey, explain the changes, and generate an Advanced TXT questionnaire that Northeastern Qualtrics can import as an unpublished draft |
| [`receiving-code-review`](skills/receiving-code-review/SKILL.md) | Handle review feedback with technical rigor - verify each comment against the code before acting on it, ask about anything unclear, and push back with evidence when it is wrong |
| [`requesting-code-review`](skills/requesting-code-review/SKILL.md) | Get a change independently reviewed against its requirements before it moves on |
| [`research`](skills/research/SKILL.md) | Investigate a bounded question against primary sources (official docs, source code, specifications, original papers, first-party data) and report findings in which each consequential claim is cited, dated or versioned, and marked as stated by a source, inferred, or unconfirmed |
| [`resolving-merge-conflicts`](skills/resolving-merge-conflicts/SKILL.md) | Resolve an in-progress git merge, rebase or cherry-pick conflict - find out what each side was trying to do, resolve each hunk without inventing behaviour, run the project's checks, then finish the operation |
| [`self-review-before-submitting`](skills/self-review-before-submitting/SKILL.md) | Run the author's own completeness pass on a change before opening a pull request or asking for review - list every requirement as met or unmet with evidence, check that each new test can actually fail, find what the change made false, try unusual spellings of anything parsed, check failure direction and early exits, and run the project's checks with real output |
| [`subagent-driven-development`](skills/subagent-driven-development/SKILL.md) | Execute an approved written plan one task at a time in the current session |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Find the root cause of a bug before changing any code |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Drive a feature, bug fix, refactor or behavior change with strict red-green-refactor - write one failing test, watch it fail for the right reason, write the least code that passes, then clean up while green |
| [`to-spec`](skills/to-spec/SKILL.md) | Turn what has already been discussed into a written spec or product requirements document (PRD) that a person or an agent can build from: problem, solution, user stories, implementation and testing decisions, out of scope, open questions |
| [`using-git-worktrees`](skills/using-git-worktrees/SKILL.md) | Set up an isolated git worktree for a task - detect whether you are already in one, use the host's own worktree feature if it has one, otherwise run git worktree add into an ignored location, install dependencies and confirm a clean test baseline before any change |
| [`verification-before-completion`](skills/verification-before-completion/SKILL.md) | Gate every claim that work is done, fixed, passing or ready on fresh evidence - run the check that proves the claim, read its output and exit code, and report only what it shows |
| [`writing-plans`](skills/writing-plans/SKILL.md) | Turn an agreed design or spec into an implementation plan that an engineer or agent with none of your context can follow without guessing - exact files, signatures, tests with expected results, verification commands, and the decisions only you can make |
| [`writing-skills`](skills/writing-skills/SKILL.md) | Write, edit or review an agent skill (a SKILL.md file) so it triggers when it should and changes what the agent does |
<!-- skills:end -->

## Use a skill

**Claude Code:** copy a folder into `~/.claude/skills/`.

```bash
git clone https://github.com/nikbearbrown/skills
cp -R skills/skills/test-driven-development ~/.claude/skills/
```

**Claude.ai:** zip the skill's folder and upload it under Settings, then Skills.

**Anywhere else:** `SKILL.md` is plain Markdown. Paste it as the system prompt or the first message.

## How they are made

See [REFACTOR.md](REFACTOR.md). In short: skills come from the auditor's ledger of public repositories, grouped into families of near-duplicates; only permissively licensed sources are used; each source is read and audited; one canonical skill is written; and the citation is generated from the audit record, never typed by hand.

`python3 tools/build.py` validates every skill and rebuilds `index.json` and `NOTICE.md`.

## License

MIT. The sources these skills were refactored from carry their own notices, reproduced in [NOTICE.md](NOTICE.md).
