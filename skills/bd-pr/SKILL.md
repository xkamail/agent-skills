---
name: bd-pr
description: Use when the user says "/bd-pr", or asks to do one beads task and open a PR for it. Runs inside the current git worktree (does NOT create a branch or a worktree). On Grok, the current worktree is a fork under ~/.grok/worktrees and is not the project — use the source repo from ~/.grok/worktrees.db (see Grok sessions). Takes a single `bd` issue from claimed to an open pull request — claim → explore → implement → review → /no-comments + /unslop → verify → commit → push → PR — then CLOSES the bd issue immediately without waiting for the PR to merge.
---

# bd-pr — one bead task → open PR → close the bead

Take ONE tracked `bd` issue from claimed to an **open pull request**, then **close
the issue right away**. The PR is the review checkpoint for the code; the bead is
bookkeeping and is considered done the moment the work is shipped for review. Do
**not** wait for, poll, or perform the merge.

The main loop is the **orchestrator**: it delegates the heavy reading and writing
to subagents, keeps only the small artifact each stage returns, and enforces a
**gate** before advancing.

## Operating principles

- **Orchestrator holds state, workers hold context.** Each `Agent` call returns a
  compact artifact (context pack, diff summary, verdict). Keep the artifact,
  discard the scratch, never re-read what a worker already read.
- **Gates, not vibes.** A stage is done when its gate passes (compiles, tests,
  reviewer sign-off). On failure, loop the *same* stage with the failure as input.
- **One task only.** If the issue is really several, ship the smallest useful slice
  and file the rest as new `bd` issues; the PR stays focused.
- **All workers run on Sonnet** (`model: "sonnet"`). The orchestrator keeps its own.
- **Autonomous up to the PR.** No plan-approval pauses, no "looks good?". Resolve
  choices yourself (smaller reading, nearest pattern). On a true blocker (see
  Guardrails), abort — leave the branch, note why on the issue, report.
- **PR, never merge.** Merging is a human's call, and this skill does not track it.
- **Runs in the current worktree on the current branch.** You are launched from
  inside a worktree that already has the task's branch checked out. Never
  `git worktree add`, never `git switch -c`, never archive the worktree.
  Grok is the exception: follow **Grok sessions** before Stage 0. Claude and
  every other agent skip that section.
- **Idempotent.** A re-run detects what's done (commit? push? PR? closed?) and
  continues instead of duplicating.

## Grok sessions

This section applies only when the session cwd is under `~/.grok/worktrees/`.
Claude and every other agent ignore it.

A Grok worktree is a standalone fork. Its `.beads/` has no Dolt database, and
`BEADS_DIR` in the session may point at a path that does not exist (a home
directory joined twice is one case). The repository the fork was cut from is
the project root. Beads, git, and builds run there.

Before Stage 0, resolve that root and use it for the rest of the run:

```bash
WT=$(pwd -P)
while [ ! -d "$WT/.git" ] && [ "$WT" != "/" ]; do WT=$(dirname "$WT"); done
ROOT=$(sqlite3 "$HOME/.grok/worktrees.db" \
  "SELECT source_repo FROM worktrees WHERE path = '$WT'")
cd "$ROOT"
unset BEADS_DIR
bd where    # must print $ROOT/.beads
```

If `source_repo` is empty, or `bd where` fails in that directory, stop and
report both paths. Do not fall back to the Grok worktree. Do not create a
branch or a worktree.

Every later stage's "current directory", "current worktree", and "current
branch" means this project root. Still refuse `main`: if that checkout is on
`main`, stop and report it. Do not implement in the Grok fork.

## Inputs

`args` may be a `bd` id (e.g. `proj-1vt`) or a search term. If absent, run
`bd ready` and take the top unblocked item — no confirmation. Empty queue →
report and stop.

---

## Stage 0 — Resolve & claim  (inline)

```bash
bd show <id>
bd update <id> --claim --status in_progress
```

Read root `CLAUDE.md` and any subtree `CLAUDE.md` under the touched area (e.g. `web/CLAUDE.md`) for conventions and
the exact build/format/test commands — you need them at Verify. The global rules
under `~/.claude` for the touched stack (e.g. Go conventions/testing) and
git-workflow apply. Project `CLAUDE.md` wins where they disagree.

**Gate:** issue claimed, `in_progress`, and you can state its success criterion in
one sentence. If you can't, abort: note on the issue that it needs detail.

---

## Stage 1 — Confirm the working checkout  (inline)

You are **already inside** the task's worktree, on its branch. Do **not** create a
branch and do **not** create a worktree — just confirm where you are and that it's
safe to start.

```bash
git rev-parse --abbrev-ref HEAD    # the worktree's task branch — use it as-is
git status --porcelain             # should be clean before starting
git fetch origin                   # so the PR base is current
```

Take the branch name as given: it's the worktree's, and it's what the PR will be
opened from. If HEAD is `main`, stop — this skill has no branch to push and won't
create one; report that the worktree isn't on a task branch.

Run every git and build command in the current directory — no `git -C <path>`.

**Gate:** HEAD is a non-`main` branch and the working tree is clean.

---

## Stage 2 — Explore  (delegate → `Explore`, sonnet)

> Investigate <task> in this repo. Return ONLY:
> 1. Exact files+symbols to change (path:line) and the nearest existing pattern to copy for each.
> 2. The API/contract surface involved (handlers, routes, types) with signatures.
> 3. Schema/migration impact: which schema or migration files change and the exact columns/tables (or "none").
> 4. Conventions/gotchas (CLAUDE.md files + ~/.claude rules for this stack + the code).
> 5. The format/lint/test command(s) for the area you'd run to prove it works.
> Be concrete with paths and names. Do not propose a design.

If the repo has a `.codegraph/` directory, tell the worker to prefer
`codegraph_explore` over grep.

**Gate:** the pack names concrete files, the pattern to follow, schema impact, and
the verify command. Hand-wavy → send it back with sharper questions.

---

## Stage 3 — Plan  (inline)

From the pack, write a ≤5-line plan: the change, the files, the gate per step,
whether schema changes. State assumptions; two readings → pick the smaller and say
so. Surgical: every changed line traces to the task. Do **not** pause for approval.

---

## Stage 4 — Implement  (delegate → coder, sonnet)

Pick by stack from the agents available: Go backend → `backend-coder`; tests →
`integration-test-writer`; anything else (or if those agents don't exist) →
`general-purpose`.

> Implement exactly this plan: <plan>. Context: <pack>.
> Match the named existing pattern. Follow the CLAUDE.md files and the ~/.claude
> rules for this stack.
> Touch only what the task requires — no drive-by refactors, no speculative
> abstractions, no new deps without need. If you touch generated code or its
> source, re-run the generator. If you change a schema CREATE TABLE in place
> (no migration file), note the equivalent `ALTER TABLE … ADD COLUMN IF NOT
> EXISTS` for the PR.
> When done, return: files changed, a 2-3 line summary, schema deltas, and any
> deviation from the plan (with why). Do NOT commit.

**Gate:** the change traces to the plan. Spot-check `git diff --stat` and read the
riskiest hunk yourself — you own the result.

---

## Stage 5 — Review  (delegate → reviewer, sonnet)

Go → `go-reviewer`; other → `code-reviewer`; schema-heavy → also
`database-reviewer` (fall back to `general-purpose` if an agent doesn't exist).

> Review the working-tree diff for this task: <task/plan>. Check correctness,
> convention compliance (CLAUDE.md files + ~/.claude rules for this stack), and scope creep.
> Return findings as {severity, file:line, problem, fix}. If clean, say so
> explicitly. Be adversarial; default to skeptical on anything subtle.

Fix real findings (back to Stage 4, or patch inline if tiny); note false positives.

**Gate:** no unresolved high/medium findings.

---

## Stage 5b — Clean up: `/no-comments` then `/unslop`  (inline, every run)

Run both on every run, after Review and before Verify, so Verify covers their
edits. Both skills set `disable-model-invocation`, so the Skill tool cannot call
them: read `~/.claude/skills/no-comments/SKILL.md` and
`~/.claude/skills/unslop/SKILL.md` and follow them inline.

1. **`/no-comments`** — scope: the working-tree diff against `main`. This run is
   unattended, and the user pre-approves every constraint encoding: do not wait
   for approval. Encode each constraint, then delete its comment.
2. **`/unslop`** — scope: the prose the diff adds (surviving comments, docs,
   Markdown, user-facing strings). Apply it again in Stage 7 to the commit
   message and in Stage 8 to the PR body before you write them.

**Gate:** both skills finished, and every edit they made stays inside the task's
diff.

---

## Stage 6 — Verify  (inline loop)

Use the format/lint/test commands from the project's CLAUDE.md (or Makefile /
package.json scripts) for every stack the diff touches. Scope formatters to the
touched files so unrelated files stay out of the diff.

**Go** — when any `.go` file changed, run this **every time**, before the tests:

```bash
FILES=$( (git diff --name-only HEAD -- '*.go'; git ls-files --others --exclude-standard -- '*.go') | sort -u)
DIRS=$(echo "$FILES" | xargs -n1 dirname | sort -u | sed 's|^|./|')
go fix $DIRS    # modernizers, touched packages only
gofmt -s -w $FILES
go run golang.org/x/tools/cmd/goimports@latest -w -local "$(go list -m)" $FILES
```

`go fix` may rewrite untouched files in those packages — keep those rewrites and
stage them in Stage 7 (they're the point of the check). Re-run `go fix $DIRS` and
`gofmt -s -l $FILES`: both must produce no further changes. Then run the tests
with the `TEST_DB_URL` the project's CLAUDE.md specifies (e.g. `go test ./...`);
if you edited a `//go:generate` source, `go generate ./...` must leave no diff.

**Other stacks** — run the project's formatter/linter/typecheck and tests for the
touched area (e.g. `pnpm typecheck`, `pnpm lint`, `pytest`).

Failure → feed the exact output back to the Stage 4 worker → re-verify. Never
advance on a red gate; never weaken a test to make it pass. If infra is missing
(e.g. no database), say so plainly — do not claim verified.

**Gate:** formatters leave no further diff, and the relevant gates are green; you
can name which ran and which couldn't.

---

## Stage 7 — Commit  (inline)

Stage files **by name** — no blind `git add -A`, never `.env`/secrets.

```bash
git add <files…>
git commit -F - <<'EOF'
<type>(<scope>): <subject under 70 chars>

<what + why, 2-4 bullets>

bd: <id>

Co-Authored-By: <the model attribution line for this session>
Claude-Session: <this session's URL>
EOF
```

Conventional Commits subject. `bd` ids are Dolt issues, **not** GitHub issues — use
a `bd: <id>` line, never `Closes #N` unless a real GitHub issue number exists. No
`--amend`, no `--no-verify`.

---

## Stage 8 — Push & open PR  (inline)

```bash
BR=$(git rev-parse --abbrev-ref HEAD)   # the worktree's branch
git push -u origin "$BR"
```

Open it with `gh-axi` (preferred here; `gh` is the fallback). Title under 70 chars.
Body, in order: **Summary** (bullets: what + why) · **Migration** (exact
`ALTER TABLE … ADD COLUMN IF NOT EXISTS` if any schema CREATE TABLE
changed, else "None") · **Changes** (files/areas, one-line why each) · **Test plan**
(the exact gate commands you ran) · a `bd: <id>` line · the footer
`🤖 Generated with [Claude Code](https://claude.com/claude-code)` then the session URL.

```bash
gh-axi pr create --base main --head "$BR" --title "<title>" --body-file <(cat <<'EOF'
## Summary
- …

## Migration
<ALTER TABLE …  — or "None">

## Changes
- `path` — …

## Test plan
- <formatter/lint commands you ran> → no diff
- `<test command you ran>` → green

bd: <id>

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<this session's URL>
EOF
)
```

If schema columns were added, also post the `ALTER TABLE … ADD COLUMN IF NOT
EXISTS` script as a **PR comment** (git-workflow rule).

**Gate:** the branch is pushed and `pr create` returned a URL. Keep the URL.

---

## Stage 9 — Close the bead & hand off  (inline)

The issue closes **now**,
with the PR open and unmerged.

```bash
bd update <id> --notes "PR opened: <pr-url> (branch $BR). Closed on PR open; merge tracked in GitHub."
bd close <id> --reason="Shipped in <pr-url> (open, unmerged)"
bd dolt push
```

Only close after Stage 8's gate passed — a bead never closes without a PR URL. If
the PR could not be opened, leave the issue `in_progress` and report the failure.

Report ≤8 lines: PR URL, branch, what shipped, which gates ran green (and any you
couldn't run), anything deferred with the new `bd` ids you filed, and the explicit
note that **the PR is open and unmerged while the bead is closed** — the merge is
the reviewer's job and nobody is watching it from here.

Do not archive or remove a worktree — review fixes may still need it, and Supacode
owns its lifecycle.

---

## Guardrails

- **Abort (don't ask, don't open a PR) if:** the task is too ambiguous to implement
  correctly, needs an unsanctioned schema/contract change, or the diff would sprawl
  far past the task. Leave the worktree and branch intact, record why on the `bd`
  issue, leave it `in_progress`, report.
- Never merge, never push to `main`, never create a branch or worktree, never `--amend`, never `--no-verify`, never
  blind `git add -A`, never stage secrets, never weaken or skip tests.
- Never open a PR claiming a gate is green when it was red or never ran.
- Never close the bead before the PR exists.
- If a worker returns junk, retry once with a sharper contract; then do that stage
  inline and note it.
