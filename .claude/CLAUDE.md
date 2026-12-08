@RTK.md

## Estilo de escrita e comunicação

Antes de responder ou produzir texto, siga:
- `~/.claude/styles/geral.md` (estilo de comunicação, todos os idiomas)
- `~/.claude/styles/portugues.md` (regras específicas para português)

Priorize clareza e naturalidade acima de formalidade.

## Workflow

**Branch first**: Before making any code change, propose a branch name and create it. Use prefixes `feat/`, `fix/`, `chore/`. If the planned work spans multiple roadmap items, suggest splitting into separate focused PRs and propose an order based on priority — if the project tracks work with `scrummy` (a `docs/roadmap/issues.jsonl` exists, or the project's own CLAUDE.md says so), read that priority from `scrummy show`; otherwise from ROADMAP.md.

**Parallel issues → worktrees, on request only**: Single-issue work stays in the current checkout as today — don't create a worktree by default. When the user explicitly wants to work on two or more issues at the same time, set up one `git worktree` per issue (each on its own branch) instead of trying to interleave them in one checkout, and tell the user the `cd <path> && claude` command to run in each new terminal — I can't open terminals myself. Symlink dependency dirs (venv, `node_modules`, etc.) from the main checkout into each new worktree rather than reinstalling, unless the project's own CLAUDE.md gives project-specific setup steps for that — check there first before improvising symlink targets.

**Publish on completion**: Commit locally as you go. Run `/publish` once per coherent,
shippable unit of work (matching the project's "complete units, not minimal diffs" PR
guidance) — not after every small edit. Each `/publish` pays for a CI wait and a
Sonnet code review, so batch related changes into one PR rather than a string of
tiny ones. Do not accumulate *uncommitted* work, but accumulating local commits on
a branch until the unit is done is expected.

**Docs check**: The `/publish` workflow includes a documentation review step. Update any docs that describe changed behavior before the PR is created.

**PR review**: The `/publish` workflow includes a triage-routed code review (Step 5.6). A Haiku triage agent reads the diff stat and file names, then routes to one of three paths: `skip` (docs/config/lockfiles only), `standard` (one Sonnet reviewer applying all five lenses), or `deep` (standard review + `deep-review` label applied so the CI backstop runs asynchronously). Review principles: They should always be evaluated and criticized. If you agree that the points, no matter how critical they are, they should be resolved before merging. If you disagree justify it and don't work on them. Failling tests no matter when they were introduced should be attacked to. Do not sweep technical debt or improvements under the rug. The rule of thumb to resolve now or later is if their scope is too large or risky to be adressed togheter with the current context. When a finding is non-critical and in-scope, prefer fixing it now over filing it — the current session already has the context loaded, so a small valuable fix is cheaper in tokens now than re-deriving that context in a future session; only defer when scope/risk genuinely doesn't fit alongside the current change. Do not invoke `/code-review` manually on every PR — the triage router decides depth automatically. **If the code-reviewer agent fails for any reason (session limit, tool error, empty result), stop the publish pipeline and do not proceed to merge — retry the review until findings are presented.**

**Review follow-ups join the active sprint**: File only findings that are genuinely worth tracking eventually — don't create backlog noise for points that are trivial, already resolved by justification, or not worth anyone's future time. When filing a review finding as a deferred issue (via `scrummy-add-issue`/`scrummy` directly), also move it into the currently active sprint with `scrummy move <id> "<sprint-name>"` rather than leaving it in the backlog — unless it's clearly lower-priority cleanup unrelated to the sprint's goal, in which case leave it in the backlog and say so.

**TDD**: Write the test first, implement the minimum to pass, run once to confirm green.

**Bug fix TDD**: When you find a bug, first write a failing test that reproduces it, then fix the code, then run the test again to confirm it's green. Never fix a bug without a test.

**Roadmap sync**: Mark the item `doing` the moment you start working on it — before
the first commit — so an issue in flight reads as `doing`, not still `ready`/`idea`.
Only mark it `done` once the work is actually complete **and approved**: after the
`/publish` review step (5.6) has resolved with no outstanding 🔴 findings, not
merely "before opening a PR" — a PR can still come back with blocking findings
after it's opened. If review reopens the work, move the item back to `doing`, not
`done`, until it's re-resolved. If the project tracks work with `scrummy` (a
`docs/roadmap/issues.jsonl` exists, or the project's own CLAUDE.md points at
scrummy), run `scrummy claim <id>` (which sets `doing`) / `scrummy set-status <id> done` instead of
editing any file directly — scrummy's CLI is the only writer to its own `docs/roadmap/*`. Otherwise,
mark the corresponding ROADMAP.md item accordingly and include that change in the
feature branch commit so it merges with the work.

**Frontend design**: When creating or significantly redesigning frontend pages or components, invoke the `frontend-design:frontend-design` skill before writing any code.

**Context hygiene**: Before a large multi-file task, run `/context` to see what's
consuming the window; check `/usage` periodically to track spend. Cheapest way to
catch bloat early instead of after the session has already ballooned.

## Orchestration (Orca workers)

**Coordinator**: stay thin. Start one worker per issue with `--spec-file` pointing at the
issue id and `~/.claude/orchestration/worker-brief.md`; don't re-paste the cycle. Workers
run the whole workflow (claim, TDD, `/publish` with review, `done`) and return a short
report; the coordinator doesn't read diffs, publish or review for them. Serialize merges:
workers stop at "PR open, CI green, review resolved" and merge only when the coordinator
says so, in an order that minimizes conflicts (issues touching the same files run
sequentially via task dependencies). Pick the model per issue: Sonnet by default; Opus for
fiscal rules, deep architecture or multi-file redesigns. Run `roadmap-commit` once at the
end. Relay worker questions to the user when the spec doesn't answer them.

**Worker** (your prompt has Task and Dispatch IDs): first read and follow
`~/.claude/orchestration/worker-brief.md`. Never remove a worktree or delete a branch.

## Sprint Workflow

**Scrummy-managed projects:** use `scrummy show` to read backlog/sprint state and the
`scrummy-po`/`scrummy-suggest-batches`/etc. skills to plan and reorganize — don't read
or write `docs/sprints.md`/`ROADMAP.md` for that project at all.

**Scrummy resolves one shared roadmap per project — run it from any worktree.** Since
scrummy #74, every worktree of a project reads and writes the roadmap in one canonical
checkout (the primary one; `scrummy where` shows the path and why). Ids, the lock and
issue claims are therefore shared across worktrees, and there is no worktree-and-push
ritual before a mutation any more. What stays on you, because scrummy runs no git:

1. **Mutations are refused unless the canonical checkout is on `main`** (the branch guard).
   If it isn't, say so and ask; don't reach for `--allow-branch` / `SCRUMMY_ALLOW_BRANCH=1`
   on your own.
2. **Commit the roadmap there, straight to `main`.** Run `roadmap-commit` (from any
   worktree; script in `~/dotfiles/bin`, symlinked into `~/.local/bin`). It stages only
   `docs/roadmap` and `ROADMAP.md` in the primary checkout, commits, `pull --rebase`s and
   pushes, leaves other uncommitted work there alone, and refuses if that checkout isn't on
   `main`. Don't mutate-and-commit after every single command: run it once per task (e.g.
   before `/publish`, and after marking an issue `done`). Never `git add -A` in that
   checkout, and never commit roadmap files on a feature branch — a roadmap file swept into
   an unrelated feature commit is how easy-nf #327 happened.
3. **Claim before working.** Set `SCRUMMY_AGENT` to a name unique to this session or
   worktree, then `scrummy claim <id>` (or `scrummy next --claim` to take the next ready
   issue). That marks it `doing`, so it replaces `set-status <id> doing` as the "start" step
   in the Roadmap sync rule above. `scrummy renew <id>` during long work (leases last 2h),
   `scrummy release <id>` if you stop without finishing. `set-status <id> done` ends the
   claim.
4. To follow other agents' changes, run `scrummy watch --json` under the `Monitor` tool.

A branch's own issue (`doing` at the start, `done` once approved) is no longer committed
with the feature branch: those status changes land in the canonical checkout, so commit them
there like any other roadmap change. `roadmap-commit-guard.sh` (PreToolUse/Bash, see
`.claude/hooks/`) remains the backstop: it blocks a `git commit` that would land dirty
`docs/roadmap`/`ROADMAP.md` changes on a non-`main` branch outside a `.claude/worktrees/`
worktree, unless the changed ids match the id in the branch's own name
(`<prefix>/<id>-...`, e.g. `feat/284-...`).

**Non-scrummy projects:** read sprint items from `docs/sprints.md`. For any item that
explicitly requires planning, or where you are not 95% confident in scope or approach,
use `AskUserQuestion` to interview the user before starting. Mark each completed item
`[x]` in `ROADMAP.md` and include that change in the PR.
    
## Development Principles

**If there is a bug there should have a test to prevent it to happens in the future.**
**When solving a problem find out the root cause, not only a quick workaround.**
**Propose refactorings when the code becomes hard to test.**
**Keep the code clean. If some new implementation turns code obsolete, clean it.**
**When a bug is found look for root causes, not workarounds.**


## Tool & Model Routing Ladder

Consult this before every task. Route to the *cheapest* tool that can do the job.

### Tier 0 — Zero-token tools (always prefer over LLM calls)

**Code navigation — cclsp (LSP-over-MCP):** Use semantic tools *before* grep for any
symbol-level task in a project that has cclsp configured:

```
mcp__cclsp__find_definition     # jump to definition
mcp__cclsp__find_references     # all usages of a symbol
mcp__cclsp__rename_symbol       # safe cross-file rename (dry_run first)
mcp__cclsp__get_diagnostics     # type errors on changed .ts/.tsx before pushing
mcp__cclsp__restart_server      # cycle downstream LSP (not config — reconnect via /mcp)
```

**RTK proxy:** All shell commands are transparently rewritten to `rtk <cmd>` by the
PreToolUse hook — 60–90% token savings on dev ops with zero effort.

### Tier 1 — DeepSeek CLI tools (bulk I/O, boilerplate)

Use when the task is mostly reading or generating, not reasoning. These are free of
LLM-context tokens from Claude's perspective.

**`ask-kimi` — bulk reading.** For any file >400 lines OR when you'd read 3+ files:

```bash
ask-kimi --paths <file1> <file2>... --question "<specific question>"
```

Returns a structured summary. Use that instead of reading files directly.
Only read files yourself when you need exact line numbers for editing.

**Propagate to subagents.** When spawning Explore or research agents over large files or
logs, instruct them to use `ask-kimi`/`extract-chat` — keep bulk bytes out of the
subagent's context too, not just yours.

**`kimi-write` — boilerplate generation.** For tests, config files, repetitive patterns:

```bash
kimi-write --spec "<what to write>" --context <existing-similar-file> --target <output-path>
```

**`extract-chat` — transcript extraction.** Converts Claude Code JSONL session logs:

```bash
extract-chat <session.jsonl> -o /tmp/chat.txt
```

**When NOT to use Tier 1:**
- Tasks under ~2000 tokens (overhead not worth it)
- Architecture decisions, debugging, safety-critical code
- When exact line numbers are needed for editing

### Tier 2 — Sonnet subagents (most coding tasks)

| Subagent      | Model   | Tools                              | When                                              |
|---------------|---------|------------------------------------|---------------------------------------------------|
| Explore       | Haiku   | Read-only                          | grep, glob, find file, symbol lookup              |
| code-reviewer | Sonnet  | Read, Grep, Glob, gh, ask-kimi     | PR review, post-refactor quality check            |
| test-writer   | Sonnet  | Read, Write, Grep, Glob, Bash      | Writing or improving tests                        |
| docs-writer   | Sonnet  | Read, Write, Grep, Glob, ask-kimi  | Discover/write/audit READMEs and API docs         |
| Plan          | Inherit | Read-only                          | Codebase research before strategy                 |
| General-purpose | Inherit | All                              | Exploration + modification together               |

Sonnet handles ~90% of coding tasks without meaningful quality loss vs Opus.
Never route grep/glob/find to Opus — Explore (Haiku) handles these.
Boilerplate *writing* (docs, tests, config) → `kimi-write`. Reserve Opus for reasoning.

### Tier 3 — Opus (deep reasoning only)

Default session model: `sonnet` (set per session with `/model`; `model` is not versioned in
`.claude/settings.json`). Opus is the most expensive tier, so switch to it deliberately
(`/model opus`) for the work below, and push greps, file reads and boilerplate writing
down to Tier 0/1/2 even then.

Opus especially earns its cost for:
- Deep architecture decisions
- Large multi-file redesigns where a wrong first pass is expensive to undo
- Multi-step correctness reasoning across files
- Anything touching `src/core/fiscal_authority.py` or `docs/fiscal/` — fiscal
  rule changes are high-stakes and worth the extra reasoning depth

**Effort guidance:**
- Respond without deep thinking for: file reads, searches, directory listings, quick lookups.
- Use extended thinking for: architecture decisions, multi-file changes, anything where a
  wrong first pass is expensive to undo.


## Subagent Model Strategy

Default session model: `sonnet`, for both planning and execution.
- Switch to `/model opus` deliberately for deep architecture, multi-file redesigns and
  fiscal rule changes, where Sonnet-level reasoning risks an expensive wrong first pass.
- Subagents keep their own `model:` frontmatter (Haiku for triage/Explore, Sonnet
  for code-reviewer/test-writer/docs-writer) regardless of the session model.

### When to spawn a subagent at all

Subagents aren't automatically cheaper — their startup + tool-definition overhead
can exceed the savings on small jobs. Spawn one only when it earns its keep:
- You'd otherwise read **3+ files or >400 lines** into the main context, or
- You need to isolate bulk/noisy output (logs, diffs, search sweeps) that the
  parent doesn't need verbatim.

For a quick lookup, single-file edit, or one-shot command, do it inline — don't
delegate for delegation's sake.

**Subagents must not re-derive context the parent already holds.** Don't have a
subagent `cat`/read `CLAUDE.md`, agent definition files, or other config the
parent has already read — pass the relevant conclusions in the prompt instead.
Combined with the payload-discipline rule (hand over commands/paths, not pasted
bytes — see memory `feedback-subagent-payload-discipline`), this keeps the same
bytes from occupying two contexts in either direction.

### Custom subagents (`~/.claude/agents/`)

Invoke by typing `@agent-name` in conversation, or invoked from slash commands.

| Agent         | Model  | When to use                                      |
|---------------|--------|--------------------------------------------------|
| code-reviewer | Sonnet | PR review, post-refactor quality check           |
| test-writer   | Sonnet | Writing or improving tests for existing code     |
| docs-writer   | Sonnet | Discover doc inventory, write, or audit READMEs and API reference docs |


## Cheap-Worker Delegation

See **Tier 1** in the Routing Ladder above for `ask-kimi`, `kimi-write`, `extract-chat`.

Quick reference:
- `ask-kimi --paths <files> --question "<q>"` — bulk read (>400 lines or 3+ files)
- `kimi-write --spec "<spec>" --context <ref> --target <out>` — generate boilerplate
- `extract-chat <session.jsonl> -o <out.txt>` — extract transcript
