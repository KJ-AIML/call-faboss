<div align="center">

# call-faboss

**Skills for Claude Code — escalate hard problems to Fable 5 for planning, then execute with cheaper models.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Install via npx skills](https://img.shields.io/badge/install-npx%20skills%20add-6E56CF)](https://github.com/vercel-labs/skills)
[![Made for Claude Code](https://img.shields.io/badge/made%20for-Claude%20Code-CC785C)](https://claude.com/claude-code)

</div>

---

## Install

```bash
npx skills add KJ-AIML/call-faboss
```

Install a single skill by name once this repo has more than one:

```bash
npx skills add KJ-AIML/call-faboss --skill call-faboss
```

## Why

Fable 5 plans better than it codes, and it's expensive. The pattern here:
gate hard problems behind a checklist so routine work never reaches it,
brief it once with full context (subagents start empty), let it produce a
plan instead of code, then execute that plan with Sonnet or Opus.

## Skills

| Skill | Use when |
|---|---|
| [`call-faboss`](skills/call-faboss/SKILL.md) | A cheaper model already tried and failed, or the problem is genuinely architecture-level/ambiguous — not for routine bugs. |

Each skill is self-contained: on first use it writes its own companion
subagent into `.claude/agents/`, so installing the skill is the only setup
step.

## License

[MIT](LICENSE)
