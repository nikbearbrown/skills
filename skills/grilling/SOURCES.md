# Sources: grilling

**This skill is a rewrite, not a copy.** Almost every skill in this family descends from one short instruction (interview the user relentlessly, walk the decision tree, recommend an answer for each question, look facts up instead of asking). Later copies add rounds of questions, a glossary variant, and wrappers that only call other skills. This rewrite keeps the method, reconciles the one-at-a-time and whole-round versions, and adds the checks the fuller variants found useful: a necessity test for each question, source tags for facts, a mid-interview challenge to the plan, a danger rule, and clear stopping rules. The interrogate skills in this bundle are a different job (multi-reviewer code review) and are covered in a proposal instead.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [the-inconvenience-store/skills](https://github.com/the-inconvenience-store/skills/blob/310e3928711c468b824831a8933a8cdc080db6a1/skills/grilling/SKILL.md) | `skills/grilling/SKILL.md` | `310e392871` | MIT | Primary basis |
| [dougborg/harness-kit](https://github.com/dougborg/harness-kit/blob/58d9239805b2c2c290c55a180cd3f539c928d802/claude-skills/grilling/SKILL.md) | `claude-skills/grilling/SKILL.md` | `58d9239805` | Apache-2.0 | Structure and wording |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/grill-me/SKILL.md) | `skills/grill-me/SKILL.md` | `94a3be97d9` | MIT | Added ideas |
| [rengwu/wayfinder-maps](https://github.com/rengwu/wayfinder-maps/blob/94a3be97d937db06574c15515ad8c0cd23854ffd/skills/.optional/grill-with-docs/SKILL.md) | `skills/.optional/grill-with-docs/SKILL.md` | `94a3be97d9` | MIT | Added ideas |
| [leobbaroni/cockpit](https://github.com/leobbaroni/cockpit/blob/67ad0773258f64a5e4a1bdbc0c3e7d757fc4fa84/skills/grilling/SKILL.md) | `skills/grilling/SKILL.md` | `67ad077325` | MIT | Added ideas |
| [max4c/skills](https://github.com/max4c/skills/blob/825b94d5c28b81d5cf1c66ce2f474dc2d3c87048/skills/grill-me/SKILL.md) | `skills/grill-me/SKILL.md` | `825b94d5c2` | MIT | Added ideas |
| [max4c/skills](https://github.com/max4c/skills/blob/825b94d5c28b81d5cf1c66ce2f474dc2d3c87048/skills/grill-with-docs/SKILL.md) | `skills/grill-with-docs/SKILL.md` | `825b94d5c2` | MIT | Added ideas |
| [xu91102/claude-everything-Workflow](https://github.com/xu91102/claude-everything-Workflow/blob/f1709d1bbbef306b6b73e4f0e9e1b40498015c6d/skills/grilling/SKILL.md) | `skills/grilling/SKILL.md` | `f1709d1bbb` | MIT | Added ideas |
| [Ezra144israel/governed-agent-skills](https://github.com/Ezra144israel/governed-agent-skills/blob/42ebf83a86e2afa2864849afc4bff2aee6d41c22/skills/grilling/SKILL.md) | `skills/grilling/SKILL.md` | `42ebf83a86` | MIT | Added ideas |
| [kostachernyshov/skills](https://github.com/kostachernyshov/skills/blob/c1441756bd57a99d6972524bebe3e0e9fe6f0b06/skills/core/grilling/SKILL.md) | `skills/core/grilling/SKILL.md` | `c1441756bd` | MIT | Added ideas |
| [jjilli/fable-flow](https://github.com/jjilli/fable-flow/blob/4bcb8de23f4e418a31f773b1bbd5b534a56421ff/skills/grilling/SKILL.md) | `skills/grilling/SKILL.md` | `4bcb8de23f` | MIT | Added ideas |
| [Krtiiik/skills](https://github.com/Krtiiik/skills/blob/b886d60df44ffdab9167ea25c4b4c08c8cab6a2f/skills/grilling/SKILL.md) | `skills/grilling/SKILL.md` | `b886d60df4` | MIT | Added ideas |

## What was taken

- **the-inconvenience-store/skills**: the design-tree method: map decisions as a tree, ask only the questions whose prerequisites are settled, let answers push the frontier outward, treat finding facts as the agent's job and decisions as the user's, run lookups without blocking the rest of the questions, finish when every branch is visited and nothing is silently assumed, and do not act until the user confirms the shared understanding.
- **dougborg/harness-kit**: the shape of the description ("grill me", stress-testing, requirements still fuzzy), the recommended answer given for every question, a round that is complete when each question is answered or explicitly deferred, the done condition that every assumption relied on has been stated and confirmed or corrected, and summarising decisions before acting. Its Claude Code question-tool section was left out so the skill reads the same in any host.
- **rengwu/wayfinder-maps**: waiting for the answer to each question before continuing because asking many at once is bewildering, the facts-versus-decisions wording, and not enacting the plan until the user confirms.
- **rengwu/wayfinder-maps**: challenging the user's terms against a glossary, sharpening fuzzy language into canonical terms, stress-testing relationships with edge-case scenarios, and updating the glossary and decision records as terms and decisions settle, creating those files only when needed.
- **leobbaroni/cockpit**: the necessity test (name the two plans an answer chooses between, otherwise default and record), a recommended answer with a stated basis so that "yes" is complete, tagging facts as stated by the user, verified from a named source, or assumed with the consequence if wrong, quantifying vague words, one question to invite the user to falsify the riskiest assumption once scope and shape settle, following a confirmed landmine all the way down the plan, the list of places plans break, the danger rule for irreversible steps, and stopping when the next question costs more to ask than to fix.
- **max4c/skills**: the five dimensions to probe (goals, acceptance, boundaries, alternatives, assumptions), the test that a plan should be executable by an agent with no context, and listing the weak spots even when the user ends the session early. The numeric scores and thresholds were dropped.
- **max4c/skills**: checking the user's statements against the code and surfacing contradictions, the glossary holding terms and no implementation detail, and offering a decision record only when the choice is hard to reverse, surprising without context and a real trade-off.
- **xu91102/claude-everything-Workflow**: treating "you decide" as delegation and recording the default as delegated, accepting a rejected recommendation without repeated persuasion, showing the smallest conflict when an answer contradicts an earlier one, and stopping at once and listing the unresolved decisions when the user ends the session.
- **Ezra144israel/governed-agent-skills**: scoping the confirm-before-acting rule to the design being agreed so that it is not permission for irreversible acts, and the idea that a question which could have been asked in the previous round is a dribble.
- **kostachernyshov/skills**: checking for contradictions between goal, data, method, time and money in each round, marking which decisions were the person's and which the agent's, searching for existing public work before asking, and continuing a grilling already running instead of restarting.
- **jjilli/fable-flow**: starting only when the user asks for it, because it is heavier than normal clarification.
- **Krtiiik/skills**: closing by recording each settled decision as one line (decision, answer, the user's reason) followed by the list of assumptions.

## What was changed

- The description now carries the phrases a person would type ("grill me", "stress-test this plan", "poke holes", "what am I missing") and a not-for clause. The one-line descriptions in most sources ("A relentless interview to sharpen a plan or design") give nothing to match on.
- Rewritten as one self-contained file. Wrapper skills that only say to run another skill, Claude Code question-tool instructions, plan-mode steps and emoji question markers were replaced by plain text that works in any host.
- The sources disagree on pacing: some ask exactly one question per turn, others ask the whole currently askable set in a numbered round, one caps a round at six. The rewrite gives a default (one question when decisions are weighty or tangled, a few together when independent and small) and says the two are both defensible. This is a judgement, not a tested choice.
- The sources disagree on when grilling starts (only on explicit request, versus whenever a plan is being finalised). The rewrite starts on request and offers it once when a request is plainly too vague.
- The glossary and decision-record variant is folded in as one section instead of a second skill, since its source files are one-line wrappers that call grilling plus a separate domain skill. Where those files hold content, it is kept.
- The confirmation gate is stated as covering the design only, so that agreeing a plan is never read as permission for an irreversible step.

## What was dropped

- The numeric ambiguity scores, means and thresholds (0.2, 0.3, 0.4) in max4c/skills grill-me. No basis is given for the values, and the file tells the model not to do arithmetic and then asks it to take a mean.
- The six caller skills and the report write-back commands in max4c/skills grill-me, and the references to CONTEXT-FORMAT.md and ADR-FORMAT.md in its grill-with-docs, which are not in the downloaded files.
- The track files, plan-format files, per-turn counters and plan skeleton of leobbaroni/cockpit grilling. It depends on TRACKS.md and PLAN-FORMAT.md which are not in the file, and the whole-plan rehearsal belongs to planning rather than to grilling.
- Plan-mode and approval steps (Krtiiik/skills), routing and hand-back formats tied to one workflow (xu91102/claude-everything-Workflow), and governance references (Ezra144israel/governed-agent-skills).
- The bioinformatics run log, solution-model block and decision-line format of kostachernyshov/skills, and the startup founder brief of dlmastery/startup-skills. Both are domain-specific jobs.
- A fixed per-turn header and the requirement that every statement be tagged, from leobbaroni/cockpit. The tags are kept as a light rule about saying where a fact came from.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **mattpocock/skills**: The grill-with-docs file is a single line telling the agent to run a grilling session using a domain-modeling skill. A lone copy has no content and depends on two other skills. It sets disable-model-invocation, so it never triggers on its own.
- **the-inconvenience-store/skills**: The grilling file is the shortest complete statement of the frontier-round method. Its grill-me file is a one-line wrapper, and its grill-with-docs file is byte-identical (same SHA-256) to the one in mattpocock/skills. The question format uses emoji markers that not every host renders well.
- **CapitalCantrip/quality-gates**: The grill-with-docs file is a wrapper that tells the agent to call the Skill tool twice, a tool name only some hosts have.
- **dougborg/harness-kit**: The grill-me and grill-with-docs files are wrappers that call the Skill tool. The grilling file has a description with explicit trigger phrases, but one section is specific to Claude Code's question tool, with a plain-text fallback for other hosts.
- **serejaris/ris-claude-code**: Short text that asks one question at a time and has no rule on stopping or confirming the result; description includes "mentions grill me" as a trigger.
- **gyuch-an02/claude-omakase**: The same short text as serejaris/ris-claude-code with a triggers list added to the front matter.
- **miroo93/dev-workflows**: The same short text with a rule that every question must go through one specific question tool and never be inline text, so it does not work where that tool is absent.
- **Rabuno/planship**: The same text as rengwu/wayfinder-maps grill-me under the name grilling, with a trigger-phrase description and the words "or project files" dropped from the lookup rule.
- **max4c/skills**: The grill-me description names six caller skills in other plugins, and the body tells the model to write the report back with a command from one of them. The numeric thresholds have no stated basis. The text says not to do arithmetic and then defines the aggregate as the mean of five scores. The grill-with-docs file links to CONTEXT-FORMAT.md and ADR-FORMAT.md, which are not in the downloaded file.
- **leobbaroni/cockpit**: The grilling file is 19 KB and depends on TRACKS.md and PLAN-FORMAT.md, which are not in it. Its rules are explicit and usable but written for building a complete plan, and it requires one question per turn with a fixed header. The grill-with-docs file depends on the same files and on a separate domain-modeling skill.
- **xu91102/claude-everything-Workflow**: Built around that project's router and Spec Gate, with a hand-back format and a reference to skills/using-superpowers/SKILL.md that is not in the file. The interview loop in the middle is self-contained.
- **Ezra144israel/governed-agent-skills**: Contains scouting notes with dates and commit ids inside the skill text and boundary sections that refer to its own governance skills (reasoning-doctrine, governed-operator), which a lone copy does not have.
- **kostachernyshov/skills**: The grilling file is specific to a bioinformatics project: it reads and writes CLAUDE.md, LOG.md and run.yaml, links TOPICS.md, which is not in the file, and uses a fixed decision-log entry. Its grill-me file calls the grilling skill and refers to a /grill-with-plan command.
- **jjilli/fable-flow**: Tied to a /fable-flow:plan step and a task file in that project. It credits an upstream grilling skill in mattpocock/skills.
- **Krtiiik/skills**: Requires plan mode, a clickable question tool and an exit-plan approval step, all host-specific.
- **marinvch/Cortex**: The grilling file follows the frontier method of the-inconvenience-store/skills closely and says it is adapted from mattpocock/skills. It adds a section about that project's own rituals, an employer-firewall rule, and a fallback for weaker models: run the interview as a written file, three questions at a time.
- **Bossmann007/cursor-kit**: The grilling file is the-inconvenience-store/skills text with em dashes replaced by colons and semicolons and a two-question format example.
- **dlmastery/startup-skills**: A grill for startup ideas that writes BRIEF.md and ASSUMPTIONS.md under a runs/ folder, takes a venture-partner persona, covers nine question domains from a question bank file not in the download, and says "2-4 rounds is typical" with no basis given.
- **RollRollRoll/agent-toolkit**: Chinese. The grill-with-docs file is a translation of the one-line wrapper (call the Skill tool twice, for grilling and domain-modeling); I read the whole file and it has no other content.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **mattpocock/skills**: skills/engineering/grill-with-docs/SKILL.md. A one-line wrapper (run a grilling session using domain-modeling). Nothing to take beyond the idea that the glossary variant is grilling plus domain modeling.
- **serejaris/ris-claude-code**: The short original text of grill-me: interview relentlessly, walk the design tree, recommend an answer, one question at a time, look in the codebase before asking. Its content is contained in the rewrite.
- **painhardcore/pstack**: skills/interrogate/SKILL.md. A different job: several reviewers on different model families review a code change adversarially and a lead triages findings. Not a user interview. Covered in proposals/interrogate.md.
- **gyuch-an02/claude-omakase**: The short grill-me text with a trigger-phrase list in the front matter; the phrases informed the description.
- **lucasheriques/pstack**: skills/interrogate/SKILL.md. A fork of painhardcore/pstack's interrogate with a pull-request mode, a fixed reviewer list in another plugin's file, and an optional code-health tool. Same different job; see proposals/interrogate.md.
- **CapitalCantrip/quality-gates**: A wrapper that calls the grilling and domain-modeling skills by name.
- **dlmastery/startup-skills**: A different, domain-specific job: grilling a founder's startup idea into a brief. See the findings.
- **leobbaroni/cockpit**: skills/grill-with-docs/SKILL.md. A wrapper that loads grilling and a domain-modeling skill and persists SPEC.md and PLAN.md; the glossary and decision-record behaviour it describes is drawn from the domain-modeling skill, which is not in this bundle.
- **marinvch/Cortex**: Near copy of the frontier method with project-specific additions; see the findings. The written-interview fallback for weaker models was read and not used.
- **the-inconvenience-store/skills**: skills/grill-me/SKILL.md (a one-line wrapper) and skills/grill-with-docs/SKILL.md (identical to the mattpocock/skills file). Nothing to take.
- **kostachernyshov/skills**: skills/core/grill-me/SKILL.md. A wrapper that calls the grilling skill and states when it is done. Nothing to take.
- **Bossmann007/cursor-kit**: A near copy of the-inconvenience-store/skills grilling; nothing to add.
- **B16B1RD/bb-writ**: skills/interrogate/SKILL.md, in Japanese. A panel of two reviewers (one fresh context of the same model family, one from a different family through a launcher script) reviews a change adversarially and a lead triages. It is the same job as painhardcore/pstack's interrogate, with its own structure and launcher; I did not find it to be a translation of that file. See proposals/interrogate.md.
- **dougborg/harness-kit**: claude-skills/grill-me/SKILL.md and claude-skills/grill-with-docs/SKILL.md. Wrappers that call the Skill tool for grilling and domain-modeling. Nothing to take.
- **RollRollRoll/agent-toolkit**: A Chinese translation of the one-line grill-with-docs wrapper. Nothing to take.
- **miroo93/dev-workflows**: The short grill-me text with a mandate to use one question tool; the idea of putting the recommended answer first and describing the trade-off of each option is already in the primary basis.
- **Rabuno/planship**: A shorter copy of rengwu/wayfinder-maps grill-me renamed grilling; nothing to add.

## Same-named skills not read

Listed for this skill but never downloaded or read, so nothing was taken from them. Their license is not the reason.

- Camgineer/cstack: listed in the bundle's excluded[] with license MIT and no downloaded file; the bundle records no reason, so nothing was read or taken (four skills: grill-me, grill-with-docs, grilling, interrogate)
