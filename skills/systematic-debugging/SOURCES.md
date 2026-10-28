# Sources: systematic-debugging

**This skill is a rewrite, not a copy.** It keeps the four-phase process of the version most others derive from (obra/superpowers), makes it stand alone, removes claims no source backs up, and was extended on 2026-10-28 with the reproduction, ranking, regression-seam and safety material from a second lineage (mattpocock/skills and its copies).

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/systematic-debugging/SKILL.md) | `skills/systematic-debugging/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [phmatray/ai-migration-kit](https://github.com/phmatray/ai-migration-kit/blob/d84cb9774909e885529047fd82821fa16740a0f0/skills/systematic-debugging/SKILL.md) | `skills/systematic-debugging/SKILL.md` | `d84cb97749` | MIT | Structure and wording |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/systematic-debugging/SKILL.md) | `skills/systematic-debugging/SKILL.md` | `d23927aa31` | MIT | Added idea |
| [mattpocock/skills](https://github.com/mattpocock/skills/blob/84fdeffd12f2ee307994d1eb6feb48173b6e0502/skills/engineering/diagnosing-bugs/SKILL.md) | `skills/engineering/diagnosing-bugs/SKILL.md` | `84fdeffd12` | MIT | Added ideas |
| [dougborg/harness-kit](https://github.com/dougborg/harness-kit/blob/58d9239805b2c2c290c55a180cd3f539c928d802/claude-skills/diagnosing-bugs/SKILL.md) | `claude-skills/diagnosing-bugs/SKILL.md` | `58d9239805` | Apache-2.0 | Added ideas |
| [haru3613/harness-ship](https://github.com/haru3613/harness-ship/blob/84b3e43fcf4e29b722bc63d8a716e1ec2036e187/skills/diagnose/SKILL.md) | `skills/diagnose/SKILL.md` | `84b3e43fcf` | MIT | Added ideas |
| [markusleben/ha-nova](https://github.com/markusleben/ha-nova/blob/3d26b72a3f51e6ab0c6ce420efbfa6799dd9787f/skills/diagnose/SKILL.md) | `skills/diagnose/SKILL.md` | `3d26b72a3f` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: the rule (no fix without a root cause), the four phases, instrumenting component boundaries, the three-failed-fixes-means-question-the-design rule, the red-flags list, the excuses table and the quick reference.
- **phmatray/ai-migration-kit**: the framing that a symptom fix hides the cause, the sharper trigger description with an explicit "not for" clause, the point that "I don't understand yet" is the correct starting state, the "no single cause is a legitimate result, but check you did not stop early" section, and the list of companion techniques (tracing, defense in depth, condition-based waiting, bisecting for a polluting test).
- **lsy041015/orchestra**: when you were handed the work, report blocked with the evidence instead of making a fourth attempt.
- **mattpocock/skills**: building a repeatable reproduction that fails for the reported symptom, shrinking it, raising the reproduction rate of a flaky bug, ranking several candidate causes by what each predicts, instrumentation hygiene (debugger first, targeted logs, one unique prefix), measuring a performance bug before fixing it, a regression test at a correct seam, finishing cleanly, and the rule against showing or logging secrets.
- **dougborg/harness-kit**: listing every caller of the defective code before fixing so sibling callers are not left broken, and the procedure for a script a person runs and pastes back.
- **haru3613/harness-ship**: honest endings (inconclusive, and blocked when the only reproduction would be unsafe), never forcing an unsafe or production-only reproduction, re-checking a recurrence against the earlier diagnosis, and the diagnose-only mode.
- **markusleben/ha-nova**: record the original value of anything changed temporarily and restore exactly that, and line up timestamps before blaming a log line.

## What was changed

- The description says what the skill does and what it is not for, with the symptoms that should trigger it. Upstream's was only "Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes".
- The four companion techniques (tracing a value backward, defense in depth, waiting on a condition, bisecting a test that pollutes state) were separate files in the sources. They are now short sections in the skill so a lone copy is complete. These were written fresh from the one-line descriptions the sources give; the companion files themselves were not fetched or read.
- Dropped every statistic. Upstream says "95% of no-root-cause cases are incomplete investigation", and older clones add a "Real-World Impact" table of timings and success rates. No source gives a basis for any of those numbers. The qualitative point is kept.
- Fixed upstream's dangling pointer "see Phase 4.5" (the section is Phase 4, step 5), and removed the "superpowers:" namespace on the skills it names.
- Replaced "your human partner" with "the user" or "a person", and the section of user catch-phrases with the same signals in neutral wording.
- Removed the macOS code-signing example for boundary logging in favor of a description that works for any chain of components.
- Phase 1 now has a real reproduction step (done criteria, shrinking, flaky bugs, stop-and-ask when none can be built) where the first version had one line, and a performance branch.
- Phase 3 now ranks candidate causes by what each predicts before testing one at a time; phase 4 adds the correct-seam rule, caller enumeration, and a cleanup step.
- Added a rule against printing or logging secrets, because boundary logging in the first version could expose configuration values. One variant of the second lineage (leobbaroni/cockpit) had removed the equivalent rule from its source; this skill keeps it.
- Shortened the excuses table out of the skill, since the red-flags list already says the same things.

## What was dropped

- The "Real-World Impact" timings and success rates found in older clones (see findings).
- The worktree hard-gate added by gylove1994/superpowers-deepseek-v4, which depends on a skill that is not here.
- The Codex-delegation machinery of mzored/superpowers-cc-to-codex, which is tied to those tools.
- Numeric thresholds in mattpocock/skills (100 repetitions, 1,000 random inputs, "50% flaky is debuggable, 1% is not", a 30-second versus 2-second loop) and its "the bug is 90% fixed" line: no basis is given for any of them.
- The scripts/hitl-loop.template.sh file and the walkthrough skill that copies of mattpocock/skills point to; they were not in the download and are dangling there. The idea is kept as the host-neutral "script a person runs".
- The .sixth-sense/learnings.jsonl ledger from dariovr1/sixth-sense, which writes a new file into the user's project without asking, and its Java, Spring and Gradle specifics.
- The three unrelated diagnose skills in the same bundle (Windows plugin hooks, Home Assistant, a receipts-based workflow) apart from the two ideas credited above.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: The description gives only the trigger. The skill points to three companion files and to skills by a "superpowers:" namespace, so a lone copy has dangling references. It cites "Phase 4.5", which does not exist (the section is Phase 4, step 5). It states "95% of no-root-cause cases are incomplete investigation" with no basis given.
- **jsonlee12138/agent-team**: Adds a "Real-World Impact" section: 15 to 30 minutes versus 2 to 3 hours, and a 95% versus 40% first-time fix rate. No source or measurement is given. The same table appears in gylove1994/superpowers-deepseek-v4.
- **gylove1994/superpowers-deepseek-v4**: Adds an instruction to invoke confirming-worktree-before-edit before any edit, a skill that is not part of this one. Cannot be satisfied without it.
- **phmatray/ai-migration-kit**: Names companion files (root-cause-tracing.md, defense-in-depth.md, condition-based-waiting.md, find-polluter.sh) and says they are in the same directory, but only SKILL.md was audited, so a lone copy points at files that are not there.
- **mattpocock/skills**: States "the bug is 90% fixed" and gives numeric thresholds as if they were rules, with no basis. Points to a hitl script, CONTEXT.md and the /improve-codebase-architecture skill that a lone copy lacks. Its Redact section is a strength.
- **leobbaroni/cockpit**: In its diagnosing-bugs, the Redact section of the original is removed while the step telling the agent to paste commands and outputs remains, which is a safety regression from the original.
- **dariovr1/sixth-sense**: Reads and appends .sixth-sense/learnings.jsonl, creating the file if absent, so it writes into the user's repository without asking.
- **lilmgenius/win-hooks**: Not general debugging: a Windows plugin-hook fixer whose Fix section runs a script that rewrites other plugins' hook files and a command that copies a backup over hooks.json with no confirmation step.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **VictorStochero/fluxo-orca**: Upstream with only the skill names re-pointed (identical apart from two lines).
- **gylove1994/superpowers-deepseek-v4**: Upstream plus the worktree gate, an opening sentence and the unsourced statistics.
- **jnmetacode/superpowers-zh**: A Chinese translation of upstream.
- **leodorareluctant259/superpowers-zh**: A Chinese translation of upstream.
- **cheng6563/litepowers**: A short Chinese-language summary (about 1 KB).
- **jsonlee12138/agent-team**: Upstream with its skill names changed plus the unsourced statistics.
- **mzored/superpowers-cc-to-codex**: A port that hands investigation and fixes to Codex tools, invocable only on request. Its header says it diverges from upstream deliberately.
- **sitien173/superpowers-ccg**: A very short summary that leaves delegation and the regression-test cycle to other skills.
- **thepragmaticbear/bearpaws**: Upstream recast in XML tags and shortened.
- **the-inconvenience-store/skills**: Byte-identical to mattpocock/skills (same SHA-256).
- **Bossmann007/cursor-kit**: A near copy of mattpocock/skills with punctuation changes and the last paragraph of the final phase removed.
- **CapitalCantrip/quality-gates**: A near copy of mattpocock/skills; reads GLOSSARY.md where the original reads CONTEXT.md.
- **MokeyBytes/capstan**: A near copy of mattpocock/skills ported to that tool's folders; the human-script step becomes a skill that is not in the download.
- **helderberto/agent-skills**: A reworded variant of mattpocock/skills without the redaction rule; hands off to a skill that is not present.
- **RollRollRoll/agent-toolkit**: A Chinese translation of mattpocock/skills (Apache-2.0), read and verified.
- **dariovr1/sixth-sense**: A different skill with the same name, short and Java-specific, with a three-failures rule like this skill's. Only the narrowest-layer idea overlaps and is credited to dougborg.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Athyrr/aikit: no license declared
- Fintama/swisper-superpowers: no license declared
- Itzalive/resistance-ai: no license declared
- lukekeith/builder: no license declared
- orkeren21/shipshape: no license declared
