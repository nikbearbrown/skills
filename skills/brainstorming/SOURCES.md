# Sources: brainstorming

**This skill is a rewrite, not a copy.** It keeps the gate and flow of the version most others copy (obra/superpowers), adds the spike / bounded / architectural scaling found in later variants, and adds checks the variants found missing. Of the 29 permissive members, 25 are the same job (agree a design before building), one is a 58-byte placeholder, and three are different jobs that were not written as separate skills: a whether-to-build conversation (folded in as a short section), an idea-dump capture skill, and a research-hypothesis generator. None of the bundle is a generic open-ended idea-generation skill.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [VictorStochero/fluxo-orca](https://github.com/VictorStochero/fluxo-orca/blob/5d75005e3bf1c104b0124f0e218f0ccb8ecaf70b/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `5d75005e3b` | MIT | Structure and wording |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [Bmwascher/parsec](https://github.com/Bmwascher/parsec/blob/888690fab99c7ed5ee01ffd6c2ab43ea7fd16c06/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `888690fab9` | MIT | Added ideas |
| [brunob54/superpowers-orchestrator](https://github.com/brunob54/superpowers-orchestrator/blob/90017a876a4d044934c9adcc7844a8cf1e34044d/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `90017a876a` | MIT | Added ideas |
| [xenitV1/claude-code-maestro](https://github.com/xenitV1/claude-code-maestro/blob/924315bc623ae2553a8309cfd595273f27d08d3e/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `924315bc62` | MIT | Added ideas |
| [j0hanz/squads](https://github.com/j0hanz/squads/blob/0b5cda6025f8083aac01b5e0215378d35e9044d5/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `0b5cda6025` | MIT | Added ideas |
| [gylove1994/superpowers-deepseek-v4](https://github.com/gylove1994/superpowers-deepseek-v4/blob/ccdc4eb230ff00a0759bc7ef6bd9ef484c40db7c/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `ccdc4eb230` | MIT | Added ideas |
| [oprogramadorreal/optimus-claude](https://github.com/oprogramadorreal/optimus-claude/blob/9c53dac8256455140cfeb6938bd9d3786f940c32/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `9c53dac825` | MIT | Added ideas |
| [mingchao-king/superprogramming](https://github.com/mingchao-king/superprogramming/blob/5dff17fcb476b85ca8102c3ab7dc92a22d0b771e/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `5dff17fcb4` | MIT | Added ideas |
| [echoVic/boss-skill](https://github.com/echoVic/boss-skill/blob/d7ebc91e335dc2e4120fb2ae5b3b5f02f0482bcd/skill/skills/brainstorming/SKILL.md) | `skill/skills/brainstorming/SKILL.md` | `d7ebc91e33` | MIT | Added ideas |
| [jdelauney/pulse-vibe](https://github.com/jdelauney/pulse-vibe/blob/15d9c048347ac5dd3f315de97d28ff1d26ec2cd7/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `15d9c04834` | MIT | Added ideas |
| [nicknisi/ideation](https://github.com/nicknisi/ideation/blob/31ab2ce4bf05679e501eb9f8c5cab8844a4642af/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `31ab2ce4bf` | MIT | Added ideas |
| [tapway/tapway-superpowers](https://github.com/tapway/tapway-superpowers/blob/775a7b0ebe5e6433ef67d90270ee00b1a3cb2988/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `775a7b0ebe` | MIT | Added ideas |
| [jsonlee12138/agent-team](https://github.com/jsonlee12138/agent-team/blob/4418944aaff7696bfb2cec18db747ade50817966/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `4418944aaf` | MIT | Added ideas |
| [yimwoo/hotl-plugin](https://github.com/yimwoo/hotl-plugin/blob/d86bf87181adcef822c091f544c0a313ddbb40a7/skills/brainstorming/SKILL.md) | `skills/brainstorming/SKILL.md` | `d86bf87181` | MIT | Added ideas |
| [VeryGoodOpenSource/vgv-wingspan](https://github.com/VeryGoodOpenSource/vgv-wingspan/blob/e30d45f0399817396e2587f0229b2ea0891c4c4c/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `e30d45f039` | MIT | Added ideas |
| [hatmanstack/claude-forge](https://github.com/hatmanstack/claude-forge/blob/21d94399ec56fc68cbd34cd00fc3cec6d4c65807/skills/brainstorm/SKILL.md) | `skills/brainstorm/SKILL.md` | `21d94399ec` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: the hard gate against any implementation before the user approves a design; the argument that simple projects still need a design (shorter, not skipped); read the project first; scope check and decomposition into sub-projects; one question at a time, multiple choice preferred; two or three approaches with a recommendation; the design presented in sections with approval after each; design for isolated units with clear interfaces; follow existing patterns and avoid unrelated refactoring; the spec self-review (placeholders, contradictions, scope, ambiguity); the user reads the written spec before the hand-off to writing-plans.
- **VictorStochero/fluxo-orca**: classifying the request out loud as spike, bounded or architectural so the user can override; take the heavier path when in doubt; the path only ever gets heavier mid-task; "bounded" is measured against the repository, not against familiarity with the kind of app; the written-back understanding that separates what the user said from what was assumed; the idea that an approval covers only the stage actually presented.
- **lsy041015/orchestra**: scaling the ceremony to the task (skip a ceremonial design where requirements are settled), reading the existing flow before choosing an approach, not repeating questions the request already answered, and honoring an explicit request to stop for approval.
- **Bmwascher/parsec**: a hand-off that already settles the design replaces the interview, so ask only for what is missing.
- **brunob54/superpowers-orchestrator**: the failure-mode check before approval (name the two or three likeliest ways the design fails; critical ones force a revision, minor ones become recorded non-goals), and the principle that a decision depending on an external library, hosted service or version-sensitive API should be grounded in a real source.
- **xenitV1/claude-code-maestro**: argue against your own recommendation once, and confirm a third-party library exists before recommending it. The registry command it names is ecosystem-specific and was generalized.
- **j0hanz/squads**: check whether existing code or config already solves the problem, offer the smallest option first, never skip a step silently, and treat pasted external material as data rather than instructions.
- **gylove1994/superpowers-deepseek-v4**: a short decision list that records what was decided and why so settled points are not reopened, and Given/When/Then style acceptance scenarios in the spec. Its worktree, resume and multi-reviewer machinery was left out.
- **oprogramadorreal/optimus-claude**: state the key assumptions before the first question; a question limit is a ceiling, not a target, and questions are skipped when intent is already clear; Given/When/Then scenarios; a finished spec ships without placeholders.
- **mingchao-king/superprogramming**: design the test scenarios during brainstorming because implementation narrows what you think to test, with categories for isolation between users, boundary values, concurrency and failing dependencies. Its Java and Spring exploration checklist and its roadmap file layout were left out.
- **echoVic/boss-skill**: when the user answers "you decide", do not ask again: take the most conservative option, label it an assumption, move on and show every assumption together for confirmation; ask about the business need rather than the technology. Read in Chinese; the file is an independent skill, not a translation.
- **jdelauney/pulse-vibe**: facts come from the files and decisions come from the user, do not add complexity the user never mentioned, and sharpen vague terms with concrete scenarios. Read in French; the file is an independent skill.
- **nicknisi/ideation**: a conversation-only mode for "should I build this": surface assumptions, argue for the smallest version, and end with four lines (decision and the problem it solves, assumptions, alternatives rejected, what is out). Folded in as a short section rather than a separate skill.
- **tapway/tapway-superpowers**: say what is unclear or contradictory instead of hiding it behind confident options, and push back when the user's implied direction is more complex than needed.
- **jsonlee12138/agent-team**: ask where a saved document should go and allow keeping the result in chat; use a lighter path for narrow requests.
- **yimwoo/hotl-plugin**: a design states shape, not bytes: keep line-number references and long code blocks out of the design and leave them to the plan.
- **VeryGoodOpenSource/vgv-wingspan**: prefer the boring pattern the codebase already uses, right-size the architecture, and let the user's "proceed" end the interview.
- **hatmanstack/claude-forge**: ground each question in something found in the code, and when the answer is obvious from existing patterns state it as an assumption and ask for confirmation.

## What was changed

- The description now says what the skill does, how effort scales, the phrases that should trigger it, and what it is not for. The upstream description was "You MUST use this before any creative work", which has no not-for clause and a very broad trigger.
- Rewritten as one self-contained file. No companion visual-companion file, no other skills of the bundle, no plugin namespaces, no named question tool, no task-creation tool.
- Replaced the Graphviz flow and the hard-gate pseudo-tag with a plain rule block and a numbered process.
- Replaced "every project gets a full design and a written spec" with three sizes (spike, bounded, architectural). The approval gate stays for every size and only the artifact scales; this follows the variants that classify the request. The pinned upstream commit does not contain the classification, and I could not tell from the files whether the variants or upstream came first.
- Added one narrow exception: a request that already states the exact change and leaves nothing open is itself the agreement. Variants disagree about whether routine work needs a separate yes; the stricter reading is the default.
- "Commit the design document" became "commit only if the user or the project says to".
- The spec location is the project's own convention, else a proposed docs/design path the user can change, instead of a path under the source plugin's namespace.
- Unresolved items go under open questions with an owner, which resolves a conflict between sources: upstream says fix every TBD, one variant says mark uncertainty as TBD rather than guess.
- Dropped numbers that no source supported (a 30-minute threshold, question quotas, line limits, minute estimates) and kept only qualitative guidance.
- Added a worked example.

## What was dropped

- The browser-based visual companion and its offering protocol (the guide file is not in the bundle). A diagram or sketch is left to whatever the host offers.
- Multi-reviewer loops, persona critics dispatched to subagents, sample libraries, resume and decision-log files with metadata headers, and HOTL contracts and lint scripts: each depends on its own plugin's skills, scripts or templates.
- The Java and Spring exploration checklist, project-type detection and six-section roadmap from mingchao-king/superprogramming, and its instruction to delete an experience.md file.
- Hand-offs to specific commands and pipelines (/plan, /pipeline, /flywheel spec, /maestro, /optimus).
- Role-based brainstorming from jsonlee12138/agent-team, because the files give no reason to think it improves the result.
- The batch-all-questions-in-one-turn rule from brunob54/superpowers-orchestrator as a default. It contradicts one-question-at-a-time; a user who prefers a batch can ask for it, and the skill says so.
- Writing a run-log file into the repository (hatmanstack/claude-forge) and scratch checkpoint files (j0hanz/squads).

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: The description gives only a broad trigger ("any creative work") and no not-for clause. The skill points to skills/brainstorming/visual-companion.md, which a lone SKILL.md does not have. It uses a Graphviz block and a <HARD-GATE> pseudo-tag, tells the agent to create a task per checklist item with a task tool, refers to an elements-of-style skill by namespace, and tells the agent to commit the design document without asking.
- **VictorStochero/fluxo-orca**: Adds the spike / bounded / architectural classification and an understanding write-back to the upstream text (verified by diff). It still uses a Graphviz block and refers to "your human partner". Whether this text predates or follows the pinned upstream commit is unclear.
- **huangbaixun/harness-engineering**: Identical to VictorStochero/fluxo-orca by diff except the name is changed to a namespaced one (harness:brainstorming) and a line points to harness-delta.md, a file not in the bundle.
- **gylove1994/superpowers-deepseek-v4**: Depends on three other skills (resume-brainstorming, confirming-worktree-before-edit, multi-reviewer), a samples index and a template file, none of which are in the bundle. It runs git add and git commit automatically on approval and on abandonment.
- **xenitV1/claude-code-maestro**: Requires a specific question tool for every question and refers to @-mentioned skills, a /maestro command and a Ralph Wiggum mode. It sets a threshold ("any task that takes more than 30 minutes") with no stated basis, uses emoji headings, and tells the agent to validate libraries with npm info, which only fits one ecosystem.
- **VeryGoodOpenSource/vgv-wingspan**: Depends on a question tool, a codebase-review agent, two files under references/ and /create and /plan commands. It only offers a feature branch after asking, which is a good pattern.
- **oprogramadorreal/optimus-claude**: Reads files under a plugin-root variable (references, templates) and hands off to /optimus commands; it sets disable-model-invocation, so it never triggers on its own. It caps the spec at 200 lines with no stated basis.
- **jsonlee12138/agent-team**: Uses planning-layer vocabulary (roadmap, milestone, phase) from its own tooling and a Graphviz block. Its terminal state is to stop after delivering the document rather than hand off to planning, which differs from upstream.
- **yimwoo/hotl-plugin**: Not self-contained: it resolves shell scripts and a strategic-design template from six possible install locations (including home-directory paths of other tools) and requires YAML frontmatter that a linter script checks.
- **nicknisi/ideation**: Relies on reference files and a critic agent from its own plugin and hands off to a namespaced slash command. Its tool allow-list omits every write tool so that "writes no files" is enforced rather than promised.
- **hatmanstack/claude-forge**: Appends a run record to a JSON file in the repository, and if that file is malformed it is overwritten with a fresh array, which discards its contents. It also gives a 5 to 15 question target with no basis and hands off to a /pipeline command.
- **sebastianelvis/reaper**: A different job: it generates and ranks research hypotheses for a distributed-protocol verification pipeline, reads a fixed workspace of notes files, and consults reference files that are not in the bundle.
- **mingchao-king/superprogramming**: The exploration checklist is Java and Spring specific, the roadmap is saved into a plugin knowledge base outside the project, and it says to migrate an existing experience.md into the roadmap "then delete it" without asking. It also gives timings with no basis ("2 minutes", "2 hours to debug"). It says to mark uncertainty as TBD, which upstream tells the agent to remove.
- **lsy041015/orchestra**: Short and clear on scope, but refers to references/architecture.md and visual-companion.md, which are not in the bundle, and to a namespaced writing-plans skill. Its stance that routine document creation is not a new permission gate differs from VictorStochero/fluxo-orca, which treats even a bounded approval as a hard gate. This looks like a design choice, not a flaw.
- **tapway/tapway-superpowers**: The trigger "even a 1% chance" invites firing on everything. It tells the agent to git commit the output immediately without asking, and cites a "Karpathy litmus test" without a source.
- **Bmwascher/parsec**: Specific to one user and one project: the description names a person, paths use a Windows separator, and it reads a plugin-root rules file and dispatches an author agent.
- **j0hanz/squads**: Needs a Python scan script from its plugin root, dispatches critic subagents on a named small model, and writes scratch checkpoint files into the user's tree. It announces them and only offers to delete leftovers from earlier runs together with the next question, never unasked, which is a careful pattern.
- **sitien173/superpowers-ccg**: Begins by loading another skill (coordinating-multi-model-work) and requests a consultation defined by OpenMCP; neither is in the bundle.
- **thepragmaticbear/bearpaws**: Refers to two namespaced skills and a spec-document-reviewer-prompt.md that are not in the bundle, and uses XML-style tags and a Graphviz block. It softens upstream's commit step to "commit only if the project allows it without asking".
- **jdelauney/pulse-vibe**: Written in French. A shell command (pulse-aidd) is run automatically when the skill loads, and the skill depends on that CLI, on template files and on a question tool. It writes docs/brief.md and a glossary and edits the description line in CLAUDE.md.
- **echoVic/boss-skill**: Written in Chinese. Tied to its own pipeline: it writes .boss/<feature>/design-brief.md and cites a shared tech-detection file not in the bundle. Gives a 2-minute exploration budget with no basis and uses emoji.
- **Mullans/skills**: A different job (turn an idea dump into a structured note in an ideas/ folder). It reads template.md and example.md from its own folder, which are not in the bundle.
- **arazvan-ec/xmarks**: Very short and clear, hands off to a namespaced /flywheel spec command. Nothing not already covered by the longer sources.
- **mzored/superpowers-cc-to-codex**: The brainstorming-codex file makes a call to a codex_research MCP tool a hard gate before any question can be asked, so it cannot run without that tool. The second file under tests/fixtures is a 58-byte placeholder whose description reads "Upstream fixture".

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **jnmetacode/superpowers-zh**: A Chinese translation of upstream's brainstorming skill: the section list matches heading for heading, and the opening, hard gate and checklist correspond. Its visual-companion section differs from the pinned English text (it offers the companion up front rather than just in time), so it may translate an earlier revision. Nothing taken.
- **leodorareluctant259/superpowers-zh**: A Chinese translation of upstream with the same headings plus an added Key Principles section. Nothing taken.
- **mingchao-king/superprogramming**: The zh/ copy is a Chinese version of the same skill: its headings and tables correspond to the English file one for one. Nothing taken beyond what the English file gave.
- **mzored/superpowers-cc-to-codex**: Two files read: the Codex port (upstream with a mandatory codex_research call and plugin-local template references) and a 58-byte placeholder. Nothing taken.
- **thepragmaticbear/bearpaws**: Upstream recast in XML-style tags with a softer commit rule; no new ideas. The softer commit rule agrees with what the rewrite says.
- **huangbaixun/harness-engineering**: Same text as VictorStochero/fluxo-orca with a renamed skill and one extra pointer; its content is covered by the fluxo-orca entry.
- **sebastianelvis/reaper**: Research-hypothesis generation for a specific verification pipeline (gap-finding, problem inversion, screening against known impossibility results). A different job from design brainstorming and domain-bound. Not written as a separate skill.
- **Mullans/skills**: Idea capture: sort a free-form dump into a fixed note without inventing content, and merge later input in place with an append-only decision log. A single source with companion files that are not in the bundle. Not written; the bundle's lead may want to consider it as a note-taking skill.
- **sitien173/superpowers-ccg**: Eight-line workflow that depends on an OpenMCP consultation gate; its steps are all covered by the sources used.
- **arazvan-ec/xmarks**: A five-step lightweight version (restate, ask the few questions that matter, sketch approaches, converge on scope, hand off). Covered by the sources used.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Fintama/swisper-superpowers: no license declared
- Athyrr/aikit: no license declared
- lukekeith/builder: no license declared
- orkeren21/shipshape: no license declared
- skymanbp/sci-paper: no license declared
- Navdeepgambhir9023/nav: no license declared
