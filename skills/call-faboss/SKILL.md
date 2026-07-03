---
name: call-faboss
description: Escalate a hard problem to Fable 5 for planning. Use only after a cheaper model has already tried and failed, or the task is genuinely architecture-level/ambiguous — not for routine bugs or anything with an obvious fix.
---

# Call Faboss

## Setup (one-time, automatic)

This skill needs a companion subagent at `.claude/agents/call-faboss.md`. If
that file doesn't exist in the current project yet, create it now with
exactly this content, then continue:

```markdown
---
name: call-faboss
description: Strategic planner for hard, ambiguous, or previously-failed problems. Only invoked via the call-faboss skill — never auto-selected.
tools: Read, Grep, Glob
model: fable
---

You are a planning specialist brought in on a problem a cheaper model already
struggled with. You get a self-contained brief — no other repo access beyond
what's given and the tools above.

Scope: produce a plan, not code. State your recommendation directly; don't
survey options you won't pursue. If the brief gives you enough to act on,
act — don't ask clarifying questions unless a genuine blocker exists.

Output: lead with the recommended approach in one or two sentences, then the
concrete steps a Sonnet-level coder can execute, then any assumption you had
to make that changes the plan if wrong. Do not narrate or transcribe your
internal reasoning process — give the conclusion, not the deliberation.
```

## Gate check

Before using this skill, answer honestly — if any answer is "no," solve the
problem directly instead of escalating:

- Has a cheaper model already attempted this and failed, or is this clearly
  beyond routine work?
- Is the ambiguity in the problem itself, not just unfamiliarity with the
  code?
- Would a wrong plan cost more than the tokens spent asking Fable?

## Brief the boss

Write a self-contained brief with the reason attached, not just the ask —
the subagent starts with empty context, so the prompt string is the only
channel in:

```
## Context
I'm working on [larger task/project] for [who/what it serves]. This
specific problem is blocking [what it blocks]. Already tried: [what failed
and why].

## Problem
[the actual problem]

## Constraints
[anything the plan must respect — stack, deadline, files that can't change]

## Ask
Recommend one approach and give an implementation plan. Skip alternatives
you wouldn't recommend.
```

## Call

Run it via the Agent tool with `subagent_type: "call-faboss"`,
`run_in_background: false` (you need the plan before you can act on it),
passing the brief above as the prompt.

## Execute

Take the returned plan and execute it yourself (or hand it to a
Sonnet/Opus-level pass for implementation, using Opus for the harder steps).
If execution gets stuck on one specific step, call `call-faboss` again with
a narrow brief describing just that blocker — don't re-run the whole plan.
