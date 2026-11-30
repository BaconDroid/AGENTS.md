# Deviations from `Anbeeld/AGENTS.md`

`AGENTS.md` here is upstream's text plus the additions below. Anything not
listed on this page should match upstream word for word: if a diff shows
something else, it is a mistake, not an edit.

## Additions, quoted from their source

- *Start every reply with `Canary,`.* - [PR #2](https://github.com/Anbeeld/AGENTS.md/pull/2).
- From [uv's AGENTS.md](https://github.com/astral-sh/uv/blob/main/AGENTS.md):
  the new-test style, existing-coverage, explicit-fixture,
  pre-existing-failure, comment-rationale and conversation-leak rules (also
  [PR #3](https://github.com/Anbeeld/AGENTS.md/pull/3)). Four further uv rules
  were borrowed and have since been dropped - see *Removed as unused here*.

## Condensed or removed to hold `AGENTS.md` at ~2x `shell_strategy.md`

The stack loads both files through `instructions[]` on every request, so this
fork now carries a budget: `shell_strategy.md` is 4,255 B, and `AGENTS.md` was
trimmed to **8,533 B (2.005x)**. Anything below is sized against that
target, not against upstream.

### Removed, no rule lost

- *The Boundaries section applies before these tradeoffs. For remaining
  conflicts, lower-numbered priority wins* - the numbered list under it still
  ranks Boundaries first, and the preamble of the file already declares
  Boundaries invariant. The sentence was a restatement of both.
- *Material choices include behavior, API/UX, naming, persistence, auth,
  dependencies, config, and compatibility* - an enumeration of one category.
  The rule (*ask before an unresolved material choice*) and its opposite
  (*proceed when resolved or low-risk*) remain.
- *Trivial low-risk edit: inspect the target file and adjacent context* and
  *Behavioral, API, dependency, or infrastructure change: trace execution path,
  call sites, constraints, and regression surface* - the two worked examples of
  *gather evidence proportional to risk*. The rule itself stays; the examples
  told it apart only along one axis, effort, which the rule already owns.
- *Proceed once the execution path, constraints, and regression surface are
  clear enough for a minimal correct change* - a second statement of the same
  evidence bar, ending the section on paraphrase.
- *Be concise, specific, and direct by default. Avoid flattery, filler,
  restated requirements, and agreement with incorrect premises* - style
  guidance that the harness prompt below already imposes. The binding
  requirement (*follow the user's requested output shape*) is the next line and
  is untouched.

Together -687 B (-172 tokens). What remains: 12 sections, 49 bullets, the
Workflow procedure renumbered 1-7 -> 1-6 after the `task/TODO` rules went, and
`## Boundaries`, `## Safety & Infrastructure` and `## Response Format` intact
byte for byte.

## Moved, unchanged

- *Do not silently change tested behavior.* - Testing to Boundaries.
- *Commit only when explicitly requested.*, the `--no-verify` /
  `--no-gpg-sign` rule, and *Do not force-push to main/master.* - Git & PRs to
  Boundaries.
- The commit-message and PR-size rules - Git & PRs to Change Constraints. The
  `Git & PRs` heading is gone.

## Reordered on purpose

- `Change Constraints` sits before `Workflow`. Upstream has it after `Testing`,
  which states the size and scope limits after the step that applies them
  ("Implement the smallest correct change"). The decision order is: limits,
  procedure, delegation, verification.
- The `Make it faster` example is nested under the bullet it illustrates
  instead of trailing the section.

## Corrected on purpose, do not restore the upstream wording

- The approval rule reads *before any other destructive action*. Upstream says
  *before executing a destructive action*, which lets an authorized request
  override the absolute force-push prohibition that opens the same bullet.
  `any other` closes that hole.
- *Ask before an unresolved material choice.* drops upstream's tail (*- not
  before a choice the user's request, a higher-authority instruction, or clear
  evidence has already resolved.*): the next bullet states the same rule from
  the other side.
- uv's *NEVER assume clippy warnings or test failures are pre-existing...* loses
  `clippy warnings or`, which is Rust-specific.

## Removed as duplicates or example, no rule lost

- *State uncertainty when something cannot be confirmed.* - Boundaries'
  *State gaps explicitly* covers it.
- *If not, ask or report the gap.*
- *keep unfinished, blocked, or superseded work represented accurately...* -
  Completion states it.
- *Treat a subagent's result as a claim: revalidate it against current state and
  never assume success.* - Workflow step 6 states it.
- *Answer direct questions directly when possible. Example: `npm test`, not
  `The command to run tests npm test.`* - the example only.

## Removed as unused here, no rule lost

Both were uv's and are recorded as borrowings above.

- *Read CONTRIBUTING.md for guidelines on how to run tools.* -
  `CONTRIBUTING.md` does not exist in `opencode-stack` or `unraid-stack`, so
  the rule can never fire in the repositories this file governs.
- *Include a variant only when it exercises behavior specific to the change;
  shared parsing and rendering belong in tests for their owning layer.* - uv's
  vocabulary (`variant`, `parsing and rendering`) has no referent here: no
  `Cargo.toml`, no `*.rs`, no `pyproject.toml`, no `package.json`. The
  principle it carried is the bullet immediately above it, *ALWAYS check
  whether the behavior of a new test is already covered by an existing test*.

Together -202 B. `AGENTS.md` 10,799 -> 10,597 B.

## Replaced upstream's delegation sentence, do not restore it

Workflow step 4, second route bullet. Upstream's sentence read:

> Delegate non-trivial work to a subagent; act directly when you already hold
> the needed context and the change is small and clear - a delegate starts cold
> and must re-load it. Prefer a working result now over a perfect plan later;
> do not stall on decisions you can make and revisit. Split work into
> independent lanes and dispatch in parallel.

Two of those clauses are already in OMO-Slim's orchestrator role prompt
("act directly when you already hold the needed context...", "prefer a working
result now over a perfect plan later") and the third is in its Workflow block
("split work into independent lanes and dispatch in parallel"), so an OpenCode
session was paying for all three twice.

Replaced by the local rule, which states something the harness prompt does not:
delegation wins on isolation, parallelism and specialization even when the main
agent could do the work itself, and a track stays local only when it is
trivially small, strictly sequential with no useful concurrency, or
spawn-dominated.

This was commit `d78cbd5` and had not been recorded here until now.

## Condensed on purpose, do not restore the upstream wording

- Workflow step 1: upstream's two sentences ("A track is work that owns a
  distinct useful deliverable. This is bounded scoping, not a requirement to
  finish substantive work before delegating.") became one. Both claims kept.
  The em-dashes are upstream's.
- Workflow step 3: the two sub-bullets (mark items completed when done; update
  the plan before substantive work that differs from it) folded into the lead
  sentence. Both rules kept.
- Workflow steps 5 and 6: tightened. Every obligation kept - continue
  non-conflicting main work while subagents run, otherwise wait, do not
  duplicate assigned work or idle, synchronize before depending on a result,
  collect, reconcile, re-read targets.
- Change Constraints bullets 1, 2 and 4: tightened. Every obligation kept.
- Change Constraints yielded only 11 B: the section is nine short imperatives
  and two of them are uv's, which must stay byte-exact (see Additions).

## Additions 2026-11-30, quoted from their source

Surveyed in full and adopted by owner decision; per-file verdicts (what was
deliberately *not* adopted and why) are in the closing comment of
[opencode-stack#79](https://github.com/BaconDroid/opencode-stack/issues/79).

- From [systemfsoftware/constitution](https://github.com/systemfsoftware/constitution),
  `CODING_STANDARDS.md` `SF-SEC-1` - Boundaries:
  *NEVER put private-repository content into a public repository: names,
  paths, hosts, people, emails, run IDs, or issue-tracker IDs. Public git
  history cannot be erased.*
- From the same repo, `WORKING.md` `SF-WRK-5` - Boundaries: *Before any
  destructive or broad action, restate the instruction's verb and object in one
  line and act strictly on that, not on a nearby interpretation.*
- From the same repo, `REVIEW.md` *Evidence* - Evidence: *Cite `file:line` for
  code-behavior claims; inferring from identifier names is not evidence. For
  CLI flags, library APIs, or vendor behavior, cite live command output or
  installed source, not documentation alone.*
- From the same repo, `CODING_STANDARDS.md` `SF-TST-2` - Testing: *Derive
  expected values from an oracle independent of the code under test
  (requirement literal, independent fixture, second implementation); comparing
  code against its own output cannot fail when the code is wrong.*
- From the same repo, `WORKING.md` `SF-WRK-1` - Completion: *Stop only when
  the task is complete or blocked by something only the user can provide; state
  which applies.*
- *Never `ctx_purge` by default: it is destructive and requires an explicit
  user request with a verified target.* - Boundaries; local rule moved here
  from `orchestrator_append.md` and `explorer_append.md` so every lane holding
  the tool sees it. No upstream source.

Deliberately not adopted: `SF-WRK-2` (routes decisions to Gemini), `SF-WRK-6`
(single agent loop, conflicts with the orchestrator/subagent model by design),
`REVIEW.md`'s org-specific P0-waiver, and `CODING_STANDARDS.md` wholesale.

## Condensed again 2026-11-30 to offset the additions above, do not restore

- Evidence bullets 2-3 and Change Constraints bullets 1 and 5 reworded by the
  owner the same day (primary-artifact preference, non-author check, dropped
  the redundant "dependencies" enumeration); every obligation kept.
- Whole-file prose tightening after that: Uncertainty bullets merged to
  equivalents, Workflow step 3's four routing cases into one sentence,
  Subagents and Completion tightened. Section count, order, and all rules
  unchanged; -391 B against the post-addition state.

Budget note: `AGENTS.md` is 9,109 B = 2.14x `shell_strategy.md` (4,255 B).
The 2.005x target held until the owner-directed additions above; the next
trim should reclaim the delta.
