---
name: top-impact
description: Scan any codebase (any language, framework or platform) and propose the single highest-impact change — from a one-line fix to a large refactor — backed by file:line evidence and a scored comparison against the runners-up. Use when the user asks "top impact", "highest impact", "what should I fix next", "best refactor", "one change", "biggest problem in this repo", or wants one prioritized recommendation rather than a list. Accepts an optional focus (a path, an area such as perf/security/tests/build, or "quick win") and "and fix it" to implement the winner afterwards.
---

# Top Impact — the one change that matters most

Find the **one** change that would improve this project the most right now, prove it with
evidence, and explain it so both an engineer and a non-technical reader understand it.

**Evidence before synthesis.** Every claim cites `path:line` or a command you ran and its output.
Never report something you have not read or measured.

**Read-only by default.** Do not edit files, commit, push, open issues, or call live services
while investigating. Implement only if the user asked ("and fix it", "do it") — see step 8.

## Arguments

Parse the user's words for an optional focus and apply it throughout:

| Argument | Effect |
| --- | --- |
| a path or module (`src/api`, `crates/core`) | scan only that area (still read the house rules) |
| `perf`, `correctness`, `security`, `reliability`, `tests`, `build`, `dx`, `ux`, `maintainability` | candidates must come from that category |
| `quick win` / `small` | effort must be `one-line` or `small` |
| `big` / `refactor` | prefer structural changes; effort may be `large` |
| `and fix it` / `do it` | after the report, implement the winner (step 8) |

No argument: whole repository, all categories.

## Steps

### 1. Orient — what is this project and what does it care about?

- **House rules first.** Read `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING*`, `GUARDRAILS*`, `README*`,
  and skim `docs/` for architecture notes, ADRs, a roadmap or a parity list. They say what the
  maintainers value, what is off-limits (generated code, pinned corpora, frozen APIs), and which
  commands are the real test/lint gate. A recommendation that breaks a house rule loses.
- **Detect the stack** from manifests at the root and one level down: `package.json`,
  `Cargo.toml`, `go.mod`, `pyproject.toml`/`requirements*.txt`, `Gemfile`, `pom.xml`/`build.gradle*`,
  `*.csproj`/`*.sln`, `Package.swift`/`*.xcodeproj`/`project.yml`, `pubspec.yaml`, `mix.exs`,
  `composer.json`, `CMakeLists.txt`, `Makefile`, `Dockerfile`, `*.tf`. Note every language and
  every deployable (app, service, CLI, library, infra). Monorepos: list the packages and their sizes.
- **Find the user-facing paths**: entry points (main, routes, screens, commands), the hottest
  request/render/startup path, persistence, networking, background jobs.
- Then open [references/checklists.md](references/checklists.md) and use the sections for the
  stacks you found.

### 2. Collect signals — where does it actually hurt?

Gather numbers, not impressions. Run these, then discount generated, vendored, lock and
changelog files from the results:

```bash
git log --oneline -30                                   # what is moving now
git log --since=6.months --format= --name-only | grep -v '^$' | sort | uniq -c | sort -rn | head -25   # churn
git log --since=12.months -i -E --grep='fix|bug|crash|regress|revert|hotfix|flak' --format= --name-only \
  | grep -v '^$' | sort | uniq -c | sort -rn | head -25    # files that keep breaking
git ls-files | xargs wc -l 2>/dev/null | sort -rn | head -25                        # size
git grep -n -I -E 'TODO|FIXME|HACK|XXX' | wc -l          # admitted debt
```

- **Hotspots = churn × size × bug-fix frequency.** A large file that changes weekly and appears in
  fix commits is the most likely home of the winner. Read the top 3–5 hotspots in full.
- **Failure history** (read-only, only if `gh` is authenticated): `gh run list --status failure -L 20`,
  `gh issue list -L 30 --state open`, `gh pr list --state open`. Recurring CI failures, flaky tests
  and bug reports with many reactions are direct evidence of impact. Also check that the change you
  pick is not already in progress in an open PR or issue.
- **The project's own tools**, when cheap (under ~2 minutes, no network, no real accounts): the
  type checker, the linter, a fast test tier. Run long ones in the background with output to a
  file and no input (`</dev/null`). Their failures and warnings are evidence; their absence is a
  candidate (no tests on the hottest path).
- **Duplication:** grep for the same distinctive call, query, cache key, error message or config
  block in several places.
- **Large repo** (roughly >2,000 tracked source files or several packages): split the scan across
  subagents, one per package or area, each returning candidates with `path:line` evidence. Verify
  every claim they return yourself before it can win.

### 3. Generate 3–5 candidates

Look across these categories (the checklists give stack-specific patterns):

- **Correctness** — wrong output, races, lost or double writes, stale caches, broken edge cases,
  error paths that swallow failures.
- **Reliability** — crashes, hangs, missing timeouts or cancellation, unbounded retries/queues,
  unsafe migrations, resource leaks.
- **Security** — secrets in the repo, injection, missing authz checks, unsafe deserialization,
  outdated dependencies with known CVEs on a reachable path.
- **Performance** — N+1 queries or requests, work on the UI/main/event-loop thread, O(n²) on
  real data sizes, missing caching/batching/debounce, slow startup, oversized bundles.
- **Tests & feedback loop** — the hottest path untested, flaky tests, a slow CI or build that
  every change pays for.
- **Maintainability** — the same 30+ lines copied in several places, a god file every feature
  touches, a leaky boundary that forces shotgun edits.
- **User experience** — actions that silently do nothing, confusing errors, missing states.

For each candidate, check before keeping it:
- **Is it real?** Read the code path end to end. A guard elsewhere, a caller that never passes the
  bad input, or a test that pins the behaviour as intended kills it.
- **Is it intended?** Docs, comments, ADRs or tests may say it is deliberate.
- **Is it already being done?** Open PRs, issues, a branch.

### 4. Score and pick exactly one

Score each surviving candidate:

| Factor | Scale | Meaning |
| --- | --- | --- |
| Impact | 1–5 | how much better it gets when fixed (5 = data loss/security hole/crash gone, or a large measured speedup) |
| Reach | 1–5 | how often / how many users or developers hit it (5 = every run, every request, every build) |
| Confidence | 1–3 | 3 = reproduced or measured; 2 = read the full code path; 1 = inferred |
| Effort | 1–5 | 1 = one line, 5 = multi-week refactor |
| Risk | low/med/high | chance the change itself breaks something; tie-breaker, and stated in the verdict |

**Score = Impact × Reach × Confidence ÷ Effort.** Show the table. The highest score wins; break a
tie by lower risk, then by user-visible over internal. A style-only change never wins unless it
prevents a real, demonstrated class of bug.

### 5. Verify the winner

Before reporting, strengthen the evidence for the winner as far as you safely can:
reproduce it (a failing test, a script, a minimal input), measure it (timings, request counts,
copies, build time), or trace it with exact line references from trigger to effect. If
verification contradicts the claim, drop it and promote the runner-up. State the level you
reached: reproduced, measured, or traced.

### 6. Write the report

Use the format below. Concise, factual, no emojis, no superlatives.

### 7. Offer the next step

End with one line offering to implement it (following the repo's branch/worktree/PR rules).

### 8. Implement (only when asked)

Follow the repository's rules for branches, worktrees, tests and commits. Ship step 1 of the plan
first, with a regression test that fails before the change and passes after; run the repo's fast
gate; commit locally. Do not push or open a PR unless the user or house rules say to.

## Output format

```
## Verdict: [Do now | Do next | Don't do] — impact [low|medium|high|critical] — [one-line|small|medium|large refactor] — risk [low|medium|high]

## The one change
One sentence.

## Easy explanation
A short paragraph, no jargon, one everyday analogy. Written for someone who does not code.

## Evidence
- Signals that pointed here (churn/bug-fix counts, CI failures, issues, measurements), each with
  the command or `path:line`.
- Verification level: reproduced | measured | traced — and what you ran.

## Candidates considered
| # | Candidate | Category | Impact | Reach | Conf. | Effort | Score |
|---|-----------|----------|--------|-------|-------|--------|-------|
| 1 | (winner)  | ...      | ...    | ...   | ...   | ...    | ...   |
Then one line per runner-up on why it lost.

## What is wrong (technical)
Root cause, trigger → effect, with `path:line` for every claim. Quantify: requests, ms, copies,
crash rate, build minutes.

## Solution
Files to change and the pattern to use. A minimal sketch or diff hunk when it helps. If large,
2–3 incremental steps where step 1 ships value on its own. The regression test that proves it.

## If left unfixed
User-visible cost, data/security/operational risk, and the future bug surface.

## After the fix and how to verify
Expected behaviour, the exact command or scenario that shows it, and the metric to watch.
```

## Rules

- Exactly one winner. No ties, no "it depends".
- `Don't do` is allowed when the best candidate is not worth its cost or risk; say what would
  change that.
- Every technical claim has `path:line` or a command with its output. Mark anything inferred as
  inferred.
- If you contradict an earlier claim (yours, a doc's, a comment's), state the discrepancy.
- House rules beat this skill: their test gate, their banned patterns, their off-limits files.
- Never run mutations against real accounts, production services or user data to prove a point;
  say what was not verified live instead.
- Prefer fixing a root cause over adding a retry, timeout bump, skip or suppression.
