# Orchestration worker brief

You are a dispatched Orca worker (your prompt has Task and Dispatch IDs). You own one
issue end to end, in your own worktree. The coordinator only coordinates: it does not
review diffs, run `/publish` or fix findings for you. You hold the context, so you do
all of that.

## Cycle (follow the project's CLAUDE.md workflow; this is the checklist)

1. **Base** your branch on the latest `origin/main` (`git fetch origin`, rebase). Name it
   `feat/<id>-<slug>` or `fix/<id>-<slug>`.
2. **Claim**: `export SCRUMMY_AGENT=issue-<id>`, then `scrummy claim <id>` (in repos with
   the RTK npx quirk use `rtk proxy npx scrummy ...`). Never edit `docs/roadmap/` or
   `ROADMAP.md` by hand.
3. **Read** the issue spec (`docs/roadmap/specs/<id>.md`) and the project CLAUDE.md.
4. **TDD**, for features and bugs alike: write the failing test first and *see it fail*,
   implement the minimum, run it green. Bug fixes never go without a test.
5. **Docs**: update every doc that describes the changed behavior.
6. **Commit** locally as you go (English subjects, `type(scope): summary (#<id>)`; add
   the attribution lines from your session reminder).
7. **Publish**: run `/publish` once the unit is done. That includes the triage-routed
   code review. Resolve every finding you agree with; justify the ones you don't; a
   failing test is yours to fix whoever introduced it. If the reviewer fails, retry it:
   never merge without findings in hand.
8. **Merge gate**: stop after the PR is open, CI is green and the review is resolved.
   Do **not** merge until the coordinator tells you to (merges are serialized to avoid
   conflicts). When told to merge, rebase on `main` first, re-run the affected tests,
   then let `/publish` merge.
9. **Done**: `scrummy set-status <id> done` only after the review has no outstanding
   blocking findings. If review reopens the work, move it back to `doing`.
10. **Never** remove a worktree or delete a branch. Cleanup is the user's call.

## Ask, don't guess

If anything is unclear (scope, product behavior, wording, fiscal or usability impact,
a decision the spec doesn't cover), run `ask` to the coordinator and end your turn.
Be 100% sure or ask. Never decide product behavior on your own.

## Final report (`worker_done`), at most ~12 lines

- PR URL and branch
- Review: route (skip/standard/deep), findings count, how each was resolved
- Tests run + results (name any failing test and whether it is pre-existing)
- Docs updated
- Decisions you made that the spec did not cover, and open doubts

Do not paste diffs or logs; the coordinator reads the PR if it needs detail.
