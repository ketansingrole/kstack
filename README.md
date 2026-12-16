# kstack

Agent skills for Claude Code, Codex and other agents that read `SKILL.md` files.

| Skill | What it does |
| --- | --- |
| `autonomous-improve` | Works unattended for a set time, shipping one tested, locally committed improvement after another |
| `codex-review-loop` | Runs rounds of Codex review, checks every finding, fixes the real ones with regression tests |
| `top-impact` | Finds the single highest-impact change in a codebase, with evidence and a scored comparison |

## Install

Clone the repository and link each skill into your agent's skills folder:

```bash
git clone https://github.com/ketansingrole/kstack ~/.agents/repos/kstack
for skill in ~/.agents/repos/kstack/skills/*/; do
  ln -s "$skill" ~/.claude/skills/
done
```
