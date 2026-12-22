---
name: upstream-contribution
description: Contribute to a repository the user doesn't own (an upstream open-source project) - research, change, tests, commits, and a filled-in GitHub compare link instead of a pull request. Use before writing any code for an upstream project, and when asked for its compare link.
---

# Upstream contribution

When the work is for a repository the user doesn't own (an upstream open-source project), never open a
pull request, not even a draft. Push the branch to the user's fork and reply with a GitHub compare link
that opens the pull request form already filled in, so they can review the title, body and
changes and click "Create pull request" myself:

https://github.com/<upstream-owner>/<repo>/compare/<base>...<username>:<fork>:<branch>?expand=1&title=<title>&body=<body>

- `expand=1` opens the form; `title` and `body` fill it. URL-encode both (spaces as %20,
  newlines as %0A, and so on).
- Write the body as the PR description, following the repo's pull request template if it has one.
- Use three dots, so the diff shows only what the branch adds.
- If the body is too long for a URL (over about 6,000 characters encoded), give the link with the
  title only and put the body in the reply for them to paste.

Every contribution should merge in one shot, without the maintainer having to fix anything. Work
through the steps below before giving the link. The repository's own rules win wherever they
are stricter.

## Before writing code

- Read every contribution guide: CONTRIBUTING files, AGENTS.md or CLAUDE.md, the PR template,
  the testing and style docs, and any review checklists or agent skills the maintainers keep.
- Search open and closed PRs and issues for the same work. If a maintainer already has it in
  progress, tell the user instead of starting.
- Search the code for an existing helper or path that already does the job, and reuse or extend
  it. Never write a second copy of something the repository already has.
- Learn what maintainers keep correcting. Read their review comments, the fix commits they pushed
  to contributors' branches, and the follow-up PRs on recent merged PRs: the user's and other
  contributors'. Make a checklist from them and pre-empt every item. For a large history, use
  subagents.

## The change

- One logical change, as small as it can be. A helper ships with its first caller. Leave
  unrelated cleanups and pre-existing gaps alone, and tell the user about them instead.
- Copy the guards and conditions of the existing path you extend. A dry-run refuses whatever the
  real run refuses.
- Every command, flag or hint the change suggests must work as written for that command, in that
  state.
- Existing output and API contracts change only by addition. Follow local precedent for how
  strict to be: a read that only adds to the output usually doesn't stop the operation when it
  fails.
- Update the docs that describe the behaviour in the same change.

## Tests

- Each new test catches a named regression. Show it failing on the base branch and passing with
  the change. For a guard that is new, show the test failing with the guard removed.
- Follow the patterns of the test file you're editing. Add rows to existing table tests rather
  than sibling tests. Decode structured output instead of matching substrings. No sleeps.
- Run the repository's full local gate, as its guide lists it, before pushing. Run long gates in
  the background.

## Commits, PR body and review

- Match the repository's commit style, including how long its subjects run. Before the PR exists,
  amending and `--force-with-lease` on the fork are fine. Once it exists, only add commits.
- Model the body on the template, or on recent PRs that merged cleanly. Typically:
  - a risk line;
  - Problem, with the exact command and output;
  - Change;
  - Tests, naming the regression each test catches and which ones failed before the change;
  - Validation, listing exactly what ran and what wasn't verified and why.
- Every claim in the body must be exactly true. Replace the user's private details (app names, IDs, build
  numbers, accounts) in examples.
- Never run mutations against the user's real accounts or apps to reproduce something without
  asking first. Say plainly what wasn't verified live.
- Right before the link, fetch upstream `main` again and search open and recently merged pull
  requests by the issue or PR number the work follows, by the files the branch touches, and by
  keywords. If a maintainer has the work in progress, tell the user instead of carrying on.
- Before giving the link, have a subagent review the branch cold: give it the code and the
  repository's rules, not my reasoning. Fix what it finds, then run the gate again.
- With the link, remind the user to leave "Allow edits by maintainers" ticked. Delete superseded
  branches on the fork only with the user's OK.
