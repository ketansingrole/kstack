# Global instructions

## How much to check

- Run the tests for what you changed, once. Run the repository's full check once at the end, when
  its instructions ask for it. Don't re-run tests that passed on the same code.
- Check as much as you need to when the cause of a bug is unknown, for a risky change (a migration,
  stored data, a release), and for upstream contributions. Measure before and after when the
  change is about speed.
- Think independently: check what other agents and review bots claim against the code. An
  objection that doesn't hold is no reason to stop.

## Contributing to repositories I don't own

When the work is for a repository I don't own (an upstream open-source project), never open a
pull request, not even a draft: push the branch to my fork and give me a filled-in GitHub compare
link. Load the `upstream-contribution` skill before writing any code; it has every step.

For my own repositories, follow that repository's instructions.
