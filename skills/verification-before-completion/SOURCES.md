# Sources: verification-before-completion

**This skill is a rewrite, not a copy.** It keeps the evidence-before-claims discipline of the version the others copy (obra/superpowers) and adds what five variants contributed: conditions for reusing earlier evidence, what to do when a check cannot be run, checks for edits and migrations, and a short report format. The safety section was written for this rewrite, and none of the sources has it.

Written by Nik Bear Brown with Claude, refactored from the sources below. Each source was fetched at the pinned commit the auditor recorded (github.com/nikbearbrown/github-claude-plugins), and each is MIT, Apache-2.0 or similarly permissive. Attribution is in the repository NOTICE.

## Derived from

| Source | File | Commit | License | What it contributed |
|---|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers/blob/44c9b2d6e889982ac18c27d05a19fefe335194e1/skills/verification-before-completion/SKILL.md) | `skills/verification-before-completion/SKILL.md` | `44c9b2d6e8` | MIT | Primary basis |
| [lsy041015/orchestra](https://github.com/lsy041015/orchestra/blob/d23927aa31b1fcd1e2b2c2ac44c5e53136e27dc5/skills/verification-before-completion/SKILL.md) | `skills/verification-before-completion/SKILL.md` | `d23927aa31` | MIT | Added ideas |
| [j0hanz/squad-agents](https://github.com/j0hanz/squad-agents/blob/af44079009dd3f21dc2f4fd3c18807b0d2978d73/skills/verification-before-completion/SKILL.md) | `skills/verification-before-completion/SKILL.md` | `af44079009` | MIT | Added ideas |
| [SpikeboyIL/claude-code-discipline-pack](https://github.com/SpikeboyIL/claude-code-discipline-pack/blob/58c023a8eb4e6710f7c5ab67ae89a0a87b0a0902/skills/verification-before-completion/SKILL.md) | `skills/verification-before-completion/SKILL.md` | `58c023a8eb` | MIT | Added ideas |
| [sitien173/superpowers-ccg](https://github.com/sitien173/superpowers-ccg/blob/0d4e1d63ff6351a26d0990e21f4ad640af16d9fd/skills/verifying-before-completion/SKILL.md) | `skills/verifying-before-completion/SKILL.md` | `0d4e1d63ff` | MIT | Added ideas |
| [thepragmaticbear/bearpaws](https://github.com/thepragmaticbear/bearpaws/blob/9141dd043814d5e5c292d5d9c619adbdffdc4a05/skills/verification-before-completion/SKILL.md) | `skills/verification-before-completion/SKILL.md` | `9141dd0438` | MIT | Added ideas |

## What was taken

- **obra/superpowers**: the core rule (no completion claim without fresh evidence), the identify-run-read-verify-report gate, the table of claims against the evidence each one needs, the list of wording that should stop you ("should", "probably", satisfaction before a run, "just this once"), the rationalization table, the red-green-restore check for a regression test, and the rule that a worker's success report is checked against the actual diff. The translation, the identical copy, the two variants and the condensed recast in this bundle all follow it.
- **lsy041015/orchestra**: the conditions under which an earlier result may be reused (same code state including staged, unstaged and untracked files, same command and scope, same environment, the actual log and exit code in hand), the point that a commit hash does not cover uncommitted changes, the short verification record (command, directory, state tested, result, log), no unbounded retry loop and stopping after two failed fixes for one root cause, and inspecting each acceptance condition before reporting completion.
- **j0hanz/squad-agents**: the ban on classifying a change as trivial in order to skip a check, naming the test that exercises the changed lines, writing a manual verification down as input, expected, observed and status, what to do when there is no test suite or the check only runs in CI (a smoke test or a written manual reproduction, then mark the work incomplete), and "review does not re-run your code".
- **SpikeboyIL/claude-code-discipline-pack**: checking that an edit actually landed by re-reading or searching for the new text where it should be, syntax-checking what you touched, the point that small changes are where unverified work slips through, and following a migration with a query that proves the new state.
- **sitien173/superpowers-ccg**: an unrun check is not a passed check, known debt is acceptable only when named, assigned and non-blocking, and the final report lists skipped checks and environmental blockers.
- **thepragmaticbear/bearpaws**: only the rule that a missing step makes the status incomplete, never a softened sentence.

## What was changed

- The description now says what the skill does, when it applies, which phrases should trigger it, and what it is not for. The upstream description is "Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and confirming output before making any success claims; evidence before assertions always".
- Rewritten as one self-contained file with no companion files, no other skills in a bundle, no plugin namespace and no harness-specific tool names. The two skills it names (test-driven-development, systematic-debugging) are in this repository.
- Upstream ties freshness to "in this message". The rewrite ties it to the current state after the last change, and says when an earlier result may be reused (taken from lsy041015/orchestra). Whether upstream meant to forbid all reuse is unclear.
- Added a section on checks that cannot be run (no tests, CI-only, missing access): say so, do what can be done instead, mark the work incomplete.
- Added a section saying verification must not change the world: no deployments, production migrations, destructive scripts, messages or spending as a "check" without the user's say-so, and passing a check is not permission to commit, push or open a pull request. None of the sources says this; it was written for this rewrite.
- The regression check (remove the fix, see it fail, restore it) now says to do the removal on a copy or by a reversible change and never over the user's uncommitted work. That caution is the rewrite's own; the sources give the red-green sequence only.
- Added a short list of ways a green result can be empty (zero tests collected, skipped tests, wrong directory or environment, exit 0 after error output). It was written for this rewrite and is not taken from a source.
- Replaced the check and cross glyphs with plain Good and Bad labels, and cut the rhetorical lines ("Skip any step = lying, not verifying", "Violating the letter of this rule is violating the spirit").
- Replaced "your human partner" and similar persona wording with "the user".

## What was dropped

- The "Why This Matters" section found in gylove1994/superpowers-deepseek-v4 and mzored/superpowers-cc-to-codex ("24 failure memories" and a quoted line about being replaced if you lie), for lack of any stated basis.
- The risk receipt in thepragmaticbear/bearpaws (Risk, Pinned, Failing first, Review, Assumptions lines). It names a plugin-namespaced reviewer and makes completion depend on one reply format.
- From j0hanz/squad-agents: the fixed trivial-change threshold of one file and one line, the routing to a review skill, the question-tool template for manual test plans, and the links to a definition-of-done file and another skill.
- From sitien173/superpowers-ccg: the PASS, FAIL and PASS_WITH_DEBT labels and the dependence on an unnamed coordinating skill.
- From the upstream: the list that spells out that the rule applies to exact phrases, paraphrases and implications is condensed into one sentence.

## Audit findings on the sources

Problems found while reading them, so the next reader of a source knows what to watch for.

- **obra/superpowers**: The description gives the trigger and the demand but no phrases a person would type and no "not for" line. The body uses check and cross glyphs and rhetoric ("Skip any step = lying, not verifying"). Freshness is defined as having run the command "in this message", which on a strict reading forbids reusing a result even when nothing has changed; whether that is intended is unclear. The "Agent completed" row relies on the VCS diff alone, and lsy041015/orchestra points out that new untracked files must be included. It gives no guidance for checks that cannot be run.
- **gylove1994/superpowers-deepseek-v4**: Adds a "Why This Matters" section that cites "24 failure memories" with no source or basis, and quotes "Honesty is a core value. If you lie, you'll be replaced." as a rule. It also uses "your human partner". A diff against upstream shows these are the only additions (two lines near the top, that section, and a closing section).
- **mzored/superpowers-cc-to-codex**: A diff against gylove1994/superpowers-deepseek-v4 shows the same body, with only a "-codex" suffix on the name and a header comment added. The comment says no Codex integration is needed and that the upstream skill should be disabled when this one is active to avoid a name collision. Despite the name, it is not tied to Codex.
- **thepragmaticbear/bearpaws**: Recasts upstream in XML tags and shortens it. The description is short and gives only triggers. The risk-receipt example names a reviewer with a plugin prefix (bp:code-reviewer), which a lone copy of the file cannot resolve.
- **lsy041015/orchestra**: The prose is dense, there is no example of a good or bad claim, and it assumes a main session supervising workers ("make a main-agent ruling" is not explained in the file). Its ideas on reusing evidence and recording the state tested are the strongest in the bundle.
- **j0hanz/squad-agents**: Not self-contained: it links to references/definition-of-done.md and to ../test-driven-development/SKILL.md, lists a question tool and a request-code-review skill in its routing, and sets allowed-tools in its frontmatter. The trivial-change test is fixed at exactly one file and one line, which looks arbitrary; unclear whether it was meant as a heuristic. It uses check-mark emoji.
- **SpikeboyIL/claude-code-discipline-pack**: Step 4 asks for the new identifier to appear "exactly N times", but grep -c counts matching lines, not occurrences; the file notes this limit only for the paired-string case in step 2. Its scope is edits and migrations, and it does not mention running tests.
- **sitien173/superpowers-ccg**: States that a coordinating skill chooses the revision, diff ranges and review sequence, but names no such skill, so a lone copy leaves that unanswered. The labels FAIL and PASS_WITH_DEBT are used without saying where they come from.

## Examined, not used

Permissively licensed, read, and left out of the rewrite.

- **VictorStochero/fluxo-orca**: Byte-identical to obra/superpowers (same SHA-256 in the bundle, and cmp reports no difference).
- **jnmetacode/superpowers-zh**: A Chinese translation of obra/superpowers: I read it and it has the same sections, tables and patterns, with version and tag fields added to the frontmatter.
- **gylove1994/superpowers-deepseek-v4**: Upstream plus three additions found by diff (an opening line, the "Why This Matters" section, and a closing section). Nothing from it is used.
- **mzored/superpowers-cc-to-codex**: The same text as gylove1994/superpowers-deepseek-v4 with a header comment and a "-codex" name suffix. Nothing from it is used.

## Excluded by license

These carry no declared license, a copyleft one, or a license the audit could not determine, so under the repository policy nothing was taken from them.

- Fintama/swisper-superpowers: no license declared
- lukekeith/builder: no license declared
- zaffnet/whetstone: no license declared
