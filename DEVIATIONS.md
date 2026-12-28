# Deviations from `Anbeeld/AGENTS.md`

`AGENTS.md` here is upstream's v1.2.2 text (`74fc449`, 2026-12-20) plus the
differences below. Anything not listed on this page should match upstream word
for word: if a diff shows something else, it is a mistake, not an edit.

## Size estimate and why

Both this file and `shell_strategy.md` are injected on every OpenCode request
(global `AGENTS.md` from the config root, the shell strategy through the remote
`instructions[]` entry), so the budget is the always-on instruction payload.

- Measure with `wc -c AGENTS.md`; estimate tokens as **bytes / 4** - English
  prose and Markdown average roughly four characters per token. It is an
  estimate for comparing files, not a tokenizer count; punctuation and code can
  tokenize denser, so use it for relative sizing only.
- Keep `AGENTS.md` near **2x `shell_strategy.md`** (`4,255 B`): the global layer
  bounds the bossy part of every request, while the shell strategy is the
  fixed-size peer loaded beside it. 2x = `8,510 B`, ~`2,128` estimated tokens.
- Current: `AGENTS.md` is **11,296 B** (120 lines) = **2.65x**
  `shell_strategy.md`, ~**2,824** estimated tokens, and **2,786 B** (~697
  estimated tokens) over the 2x target. Upstream v1.2.2 is 10,489 B
  (~2,622 estimated tokens). The overage is the fork's restored upstream
  rules and its source-quoted additions; trim prose when reapplying the
  budget, not rules.

## Restored to match upstream v1.2.2 (do not drop)

These rules were missing from the 2026-11-30 trim and are back to upstream
wording or structure:

- Workflow step 3 (`task/TODO` live plan and its three sub-bullets) and step 8
  (`Discover validation commands from local tooling...`).
- Subagents framing paragraphs (*"Use subagents to create real concurrency or
  to isolate work..."* and *"The main agent remains an active builder..."*) and
  the *"Treat a subagent's result as a claim..."* bullet.
- Completion: *"Before declaring completion:"*, *"Run the relevant validation,
  or state why it could not run."*, and *"Reconcile any task/TODO plan with
  actual execution..."*.
- Uncertainty: upstream wording for the targeted-question, resolved-choice and
  unavailable-input bullets, with the `Make it faster` example nested under its
  bullet instead of trailing the section.
- Change Constraints: upstream v1.2.2's merged comments/PR-prose bullet
  (*"Use code comments to explain current behavior and its rationale. Use PR
  descriptions to explain what changed and why..."*), which supersedes the two
  uv-derived bullets it absorbed.
- Response Format: *"Answer direct questions directly when possible."*

## Additions, quoted from their source

- From [uv's AGENTS.md](https://github.com/astral-sh/uv/blob/main/AGENTS.md):
  new-test style, existing-coverage, explicit-fixture, pre-existing-failure and
  the comment rules from uv commits `47ea33d` and `2528efa` (reread new or
  edited comments without the diff, explain how code responds to a named cause
  or constraint, and leave test comments that explain implicit reasoning). The
  uv conversation-leak rule is superseded by upstream v1.2.2's merged
  comments/PR-prose bullet.
- From [systemfsoftware/constitution](https://github.com/systemfsoftware/constitution),
  adopted by owner decision (verdicts in opencode-stack#79):
  - `CODING_STANDARDS.md` `SF-SEC-1` - Boundaries: *NEVER put private-repository
    content into a public repository: names, paths, hosts, people, emails, run
    IDs, or issue-tracker IDs. Public git history cannot be erased.*
  - `WORKING.md` `SF-WRK-5` - Boundaries: *Before any destructive or broad
    action, restate the instruction's verb and object in one line and act
    strictly on that, not on a nearby interpretation.*
  - `REVIEW.md` *Evidence* - Evidence: *Cite `file:line` for code-behavior
    claims; inferring from identifier names is not evidence. For CLI flags,
    library APIs, or vendor behavior, cite live command output or installed
    source, not documentation alone.*
  - `CODING_STANDARDS.md` `SF-TST-2` - Testing: *Derive expected values from an
    oracle independent of the code under test (requirement literal, independent
    fixture, second implementation); comparing code against its own output
    cannot fail when the code is wrong.*
  - `WORKING.md` `SF-WRK-1` - Completion: *Stop only when the task is complete
    or blocked by something only the user can provide; state which applies.*
- *Never `ctx_purge` by default: it is destructive and requires an explicit user
  request with a verified target.* - Boundaries; local rule moved from
  `orchestrator_append.md` and `explorer_append.md`.

Dropped fork addition: *Start every reply with `Canary,`.* - upstream PR #2
was closed unmerged; removed from this fork on 2026-12-20.

## Condensed or removed relative to upstream v1.2.2, no rule lost

- `Priorities`: removed upstream's preamble (*The Boundaries section applies
  before these tradeoffs...*) - the header already declares Boundaries
  invariant and the numbered list ranks it first.
- `Uncertainty`: removed the *Material choices include...* enumeration (one
  category example); *Ask before an unresolved material choice.* drops
  upstream's tail (*- not before a choice the user's request, a
  higher-authority instruction, or clear evidence has already resolved*)
  because the next bullets state the resolved case. The `Make it faster`
  example is nested under its bullet instead of trailing the section.
- `Evidence`: upstream's standalone *Gather evidence...* sentence became the
  first bullet; removed the `Trivial low-risk edit` and `Behavioral...` worked
  examples; combined *Check local code...* and *If local dependency or generated
  code is unreadable...* into one bullet with the owner's primary-artifact /
  upstream-source wording; reworded exec-vs-review bullet to add the non-author
  check; removed *State uncertainty when something cannot be confirmed.*
  (Boundaries' *State gaps explicitly*) and *Proceed once...* (second statement
  of the evidence bar). Added the SF `file:line` bullet.
- `Change Constraints`: moved ahead of `Workflow` (decision order); tightened
  *Stay within...*, *Prefer the smallest change...*, *Note adjacent...* and
  dependency bullets; dropped the redundant *dependencies* enumeration from
  *Reuse...*; moved commit-message and PR-size bullets here from `Git & PRs`;
  added the uv reread-comments, constraint-response and test-comment bullets;
  kept upstream v1.2.2's merged comments/PR-prose bullet verbatim.
- `Workflow`: step 1 condensed; step 4's four routing bullets collapsed into
  one sentence with the *Where no parallel route is safe...* clause kept as a
  parenthetical; steps 5 and 6 tightened; the collapse and review paragraphs
  merged.
- `Subagents`: bullet 2 wording condensed; bullets 1, 3, 4 and the framing
  paragraphs match upstream.
- `Testing`: *Do not silently change tested behavior.* moved to Boundaries
  (from *Preserve existing tests...*); bullets reordered; added the uv rules
  (style, coverage, explicit fixture, pre-existing failures plus *NEVER assume
  test failures are pre-existing...* clause), SF-TST-2 oracle, and kept
  upstream's retry/validation rules; `remains within scope` shortened to
  `in scope`.
- `Git & PRs`: section removed. *Commit only when explicitly requested.*,
  *--no-verify* and *Do not force-push to main/master.* moved to Boundaries;
  commit-message and PR-size bullets moved to Change Constraints.
- `Completion`: *Report the actual validation results... in the final response*
  condensed; SF-WRK-1 *Stop only when...* bullet added.
- `Response Format`: removed upstream's *Be concise, specific, and direct by
  default...* line (the harness prompt already imposes it) and removed the
  *Example: `npm test`...* example after *Answer direct questions directly
  when possible.*
- `Boundaries` merge: upstream's approval bullet reads *before executing a
  destructive action*; this fork reads *before any other destructive action*
  and combines it with *Do not force-push to main/master.* so an authorized
  request cannot override the absolute force-push prohibition.
