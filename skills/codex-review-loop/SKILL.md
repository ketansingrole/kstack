---
name: codex-review-loop
description: Run repeated rounds of a Codex CLI code review over the codebase, verify every finding against the code, fix the real ones with regression tests, and commit after each round. Use when the user asks to have Codex review the code and fix what it finds, for N iterations or rounds, or says "codex review loop".
---

# Codex review loop

Each round: Codex (read-only) reviews, you check every finding yourself, fix the real ones with
a regression each, run the project's checks, and commit. Then the next round reviews again,
including your fixes.

Inputs, from the request or these defaults:
- **Rounds:** 3.
- **Model and effort:** the user's, else `model` and `model_reasoning_effort` from
  `~/.codex/config.toml`. Map a spoken model name onto the matching slug in config; if none
  matches, ask.
- **Scope:** the whole codebase unless the user names a diff, branch or area.
- **Branch:** the one the user names. Commit only, never push, unless asked.

## Before the first round

1. `codex --version`; `codex exec --help` for the flags below. Read `~/.codex/config.toml`.
2. Read the repo's agent instructions (`AGENTS.md`, `CLAUDE.md`, `GUARDRAILS.md`, ...) for its
   invariants, its check commands, and its rules on commits and tests. They win over this skill.
3. `git status` must be clean (or contain only what the user asked for).

## Each round

1. **Prompt.** Write it to a scratch file (not the repo). It names the repo, tells Codex to read
   the agent instruction files, to review the whole scope and **not modify files**, and to focus
   on real defects: correctness, data loss, concurrency/cancellation, security, and violations
   of the repo's own stated invariants. No style nits. At most 10 findings, each with severity,
   `file:line`, defect, concrete failure scenario and suggested fix.
   From round 2 on, list every earlier finding (fixed in which commit, or judged not a defect
   and why). Tell Codex not to report those again, to check the fix commits for mistakes, and to
   look at other areas.
2. **Run Codex** read-only, in the background (it takes minutes), with output in scratch files:
   ```bash
   codex exec -m <model> -c model_reasoning_effort=<effort> -s read-only --ephemeral \
     -o <scratch>/reviewN.md - < <scratch>/promptN.md > <scratch>/runN.log 2>&1
   ```
   Wait for the completion notice; do not poll or sleep.
3. **Check every finding against the code yourself.** Read the cited code and its callers.
   Trace whether the failure scenario can actually happen through real entry points. Check
   whether tests, recorded fixtures or the repo's docs pin the behaviour as intended. Sort each
   finding:
   - **Real:** fix it.
   - **Real but narrower than claimed:** fix it, and say what the actual trigger is.
   - **Intended or pinned behaviour, or a design limit needing a larger change:** don't fix.
     Report why.
   - **Wrong:** don't fix. Report the evidence.
4. **Fix** each real finding the way the surrounding code does it. Keep each fix minimal. Add a
   regression test for the concrete failure sequence, next to the existing tests for that code.
   Confirm each test fails with the fix temporarily reverted. If it passes anyway, it isn't
   testing the bug (wrong timing, or it asserts only part of the effect): fix the test. To revert,
   copy the file to scratch and copy it back afterwards. Never use `git stash` or a checkout that
   could drop other work. If a fix truly can't be reached from a test without new test hooks,
   say so in the commit and the report.
5. **Verify:** formatter, then the focused tests, then the repo's fast check (run long checks
   in the background).
6. **Commit** only the files you changed, staged explicitly. Use the repo's commit style. The
   message lists what each fix does, notes the review round, and ends with any attribution line
   the environment requires.
7. Tell the user what the round found: confirmed, fixed, rejected and why, with the commit hash.

A later round reviewing your own fixes is part of the point: when it finds a flaw in one, check
that claim the same way and fix it in that round.

## After the last round

Summarize all rounds: findings per round, what was fixed in which commit, and what was rejected
and why. Also say what was not run (e.g. the repo's full pre-push check) and that nothing was
pushed.
