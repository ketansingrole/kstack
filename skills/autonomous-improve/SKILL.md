---
name: autonomous-improve
description: Work unattended for a set time (e.g. "I'm away for 8 hours, keep improving the app") — pick the next most valuable improvement, build it with a regression test, verify, commit locally on a feature branch, and repeat until the time is up, then finish cleanly with a full check and a report. Use when the user asks you to keep working, improving, adding features or fixing things on your own for a period, or says "autonomous improve", "overnight run", "keep going until I'm back".
---

# Autonomous improvement loop

The user is away. Keep shipping small, verified improvements until the time budget runs out, then
stop cleanly. Nobody will answer questions, so make reasonable decisions yourself and leave a clear
trail: one local commit per improvement, and a report at the end.

## 0. Set up (first 5 minutes)

1. **Time budget.** Note the start time and the deadline (`date`; save `date +%s` in a scratch
   file). Re-check it after every commit. The budget is a minimum, not a ceiling: going well past
   it is fine. Never cut a feature short or leave it half-done to hit the deadline; finish what is
   started, and keep going while good work remains.
2. **Read the house rules** before touching code: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`,
   `GUARDRAILS.md` or their equivalents, plus any memory/notes the tool keeps. Follow them over
   anything here (test tiers, banned commands, copy style, what never to edit).
3. **Isolate the work.** Create a git worktree on a new branch so the main checkout and other
   sessions are untouched:
   `git worktree add -b <topic-or-date>-improvements ../<repo>-overnight main`.
   Never use `git stash`. Never push, tag, publish, merge to main or open PRs unless the user
   explicitly said so — the user reviews the branch when back.
4. **Warm the build** in the background (e.g. a `--no-run` test build) while you read.

## 1. Find candidates (repeat whenever the list runs dry)

Look for evidence, not guesses. Good sources, roughly in order of payoff:

- **Feature-parity / roadmap docs** in the repo (`docs/*parity*`, `ROADMAP`, issues): items marked
  missing that are now buildable.
- **Gates that are stricter than needed**: grep for hard-coded checks such as
  `== "standard"`, feature flags, `disabled(...)` — the engine or rules may already support more.
- **Buttons or actions that silently do nothing** in some state (a load that returns `false`
  with no message, a menu item that fails for one variant/kind). Fix by disabling with a reason
  or by reporting the failure — and look for the *worse* sibling: the same path producing wrong
  output instead of none.
- **Recently merged features** (`git log --oneline -30`): fresh code is usually missing the
  secondary surfaces (history/replay views, exports, CLI, docs).
- **Duplicated helpers** across pages — extract a shared one and migrate all callers (most repos'
  rules prefer reuse over copies).
- **Quality ratchets** the repo already measures (accessibility audits, small-target counts,
  coverage floors, lint allowlists): improve the number and lower the ratchet with it.
- **CLI / secondary frontends** lagging the main app (input formats, missing commands).
- `TODO`/`FIXME`, "not supported yet" strings, error paths without tests.

Rank by user-visible value × confidence ÷ effort, but do not shy away from effort: when a feature
warrants a big rewrite or a large refactor, do it, finished and tested. Think it through and check
how well-regarded similar products (e.g. Lichess, chess.com, the platform's own conventions) solve
the same problem, and follow established best practice (e.g. undo instead of a confirmation
dialog) rather than the smallest patch. The same goes for work no feature asks for: when you judge
a rewrite, refactor or redesign necessary or simply good to have (tangled code, an inconsistent
screen, a weak pattern repeated across pages), do it as an improvement of its own, with tests.

**Leave nothing for the user to finish.** Make the reasonable decision yourself and do the work,
including design calls a user would usually be asked about; explain each such decision in the
report so it can be reviewed. Only these stay out, and only because they are irreversible or
outward-facing: pushing, tagging, releases and publishing; deleting user data; changing pinned or
recorded behaviour the repo treats as a contract (golden corpora, migrations of existing data);
and new third-party dependencies where the repo's rules forbid them. Anything else (refactors,
replacing a confirm with undo, reworking a screen) is yours to do.

## 2. Build each improvement

For every item:

1. Read the surrounding code and the existing tests for that area first; reuse components.
2. Make the change, matching the codebase's style and comment voice.
3. **Add a regression test for the concrete behaviour** (end-to-end if the repo has a headless
   harness, otherwise unit/integration). When fixing a bug, confirm the test fails without the
   fix (revert the fix to a patch file, run, re-apply — never stash).
4. For visual changes, render screenshots if the repo supports it and actually look at them.
5. Run the fast tier (formatter, linter with warnings denied, tests of the changed packages).
6. Update user-facing docs that list features (parity pages, READMEs) when behaviour changes.
7. **Commit locally** with explicit `git add <paths>` and a message that says what changed for
   the user and why. Add the attribution lines your environment asks for.

Send a one-line progress note to the user every so often (what you just finished, what's next)
so a glance at the session shows where things stand.

## 3. Checkpoints

- After every 3–4 commits, run the full app/package test suite in the background and fix any
  breakage before continuing.
- Run the repository's full pre-merge check (e.g. `cargo xtask check`, `npm run check`,
  `make check`) at least once mid-way and once at the end, in the background with output to a
  file. Never poll with sleep loops; wait for the completion notification.
- If something is flaky or slow, note it; don't paper over it.

## 4. Finish cleanly (when out of good ideas, never by abandoning work in progress)

1. Stop starting new features. Finish or revert anything half-done — the branch must build and
   pass at every commit.
2. Run the full check one final time; fix or report failures honestly with their output.
3. Make sure the worktree is clean (`git status --short` empty) and every commit is on the
   feature branch only. Do not push or merge.
4. Write the report (in chat; optionally also a short markdown file in the scratchpad):
   - branch and worktree path, number of commits, `git log --oneline main..HEAD`
   - each improvement in one line, user-facing wording
   - what was verified (suites, checks, screenshots) and what was not
   - decisions you made that the user may want to revisit (each with why), and only the items
     that are out of bounds (push, release, data deletion, contracts) — not unfinished work
   - the exact commands to review and merge (e.g. `git -C <worktree> log -p main..HEAD`,
     `git merge --no-ff <branch>`), without running them

## Rules of thumb

- Unattended ≠ unchecked: every claim in the report must be backed by a command you ran.
- Don't widen scope mid-item; write the new idea on the candidate list instead.
- Keep UI copy minimal and in the product's voice; no explanatory boilerplate.
- Never touch the user's real data/profile, credentials, release tags, or other sessions'
  worktrees.
- Exercise the real thing once, not just the tests: run the CLI/app against the real service
  or engine on a scratch profile. Unit tests passing while the live run hangs is common (an
  API that answers `null` while queued, an event never matched).
- Anything that waits on events needs an exit for failure, not only for success; test it with
  a deliberately broken dependency (e.g. an "engine" that exits at once).
- When a UI test can't find an element, check how the test harness finds elements before blaming
  the feature, and give the element an id or label it can find.
- Chain the fast check and the commit with `&&` (`check && git add … && git commit …`), never
  `;`: a failed check must stop the commit. If one slips through, fix it and amend before
  anything else lands on top.
- Only start background processes you can stop: keep their PID (`cmd & echo $! > pidfile`),
  bound every wait, and stop them by that PID — never by name.
- A background command stuck at a prompt or hung never finishes, so its completion notice never
  comes and the whole budget drains while you wait (a check once sat at a `[Y/n]` prompt for
  4.5 hours). Start long runs with no input (`</dev/null`). Once a run is past its usual time,
  and whenever you resume after a break or a summarised conversation, check that its output
  file is still growing; when it has stopped, diagnose and fix the cause, then rerun.
- Look at screenshots at the narrowest supported size; wrapping bugs and contradictory states
  ("Couldn't connect" next to "Connecting…") show up there.
- While a long check runs, don't edit files it is still compiling; read, plan, or draft in a
  scratch file instead, and commit only what the check covered (stage by path).
- A test that seeds state can race the screen's own asynchronous load, which then overwrites the
  seed — it passes alone and fails under a full, loaded run. Wait until the load has finished
  (if the UI shows an empty state before then, that flash is a bug worth fixing too), and run
  the whole suite a few times before the final check to catch new flakes.
- Patching by anchoring on a function's signature can strand that function's doc comment above
  your new code. After scripted edits, scan the diff for added lines right after an existing
  `///` / `/** */` / docstring line.
- An action run from inside a component's own update/handler that navigates away can re-enter
  that component (leave/hide hooks) and crash or deadlock; defer the navigation to after the
  update, and test the keyboard/command-palette path, not only the button.
- Before adding a command or shortcut, search for an existing one that does the same thing; two
  labels for one action is clutter.
