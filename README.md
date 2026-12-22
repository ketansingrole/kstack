# kstack

Agent skills for Claude Code, Codex and other agents that read `SKILL.md` files.

| Skill | What it does |
| --- | --- |
| `autonomous-improve` | Works unattended for a set time, shipping one tested, locally committed improvement after another |
| `codex-review-loop` | Runs rounds of Codex review, checks every finding, fixes the real ones with regression tests |
| `top-impact` | Finds the single highest-impact change in a codebase, with evidence and a scored comparison |
| `upstream-contribution` | Prepares a contribution to a project you don't own, ending in a filled-in GitHub compare link instead of a pull request |

`claude/CLAUDE.md` holds my global Claude Code instructions, linked from `~/.claude/CLAUDE.md`. It is
personal: read it for ideas rather than installing it.

## Install

Clone the repository and link each skill into your agent's skills folder:

```bash
git clone https://github.com/ketansingrole/kstack ~/.agents/repos/kstack
for skill in ~/.agents/repos/kstack/skills/*/; do
  ln -s "$skill" ~/.claude/skills/
done
```
