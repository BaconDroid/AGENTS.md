# Deviations from `Anbeeld/AGENTS.md`

`AGENTS.md` here is upstream's text plus the additions below. Anything not
listed on this page should match upstream word for word: if a diff shows
something else, it is a mistake, not an edit.

## Additions, quoted from their source

- *Start every reply with `Canary,`.* - [PR #2](https://github.com/Anbeeld/AGENTS.md/pull/2).
- From [uv's AGENTS.md](https://github.com/astral-sh/uv/blob/main/AGENTS.md):
  the CONTRIBUTING.md pointer, the new-test style, existing-coverage,
  variant-scope and explicit-fixture rules, the pre-existing-failure rule, the
  comment-rationale rule, and the conversation-leak rule (also
  [PR #3](https://github.com/Anbeeld/AGENTS.md/pull/3)).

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
