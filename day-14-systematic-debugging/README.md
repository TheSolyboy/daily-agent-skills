# Day 14: Systematic Debugging

![Systematic Debugging](banner.png)

A skill that stops your agent from guessing at bugs. It has to find the root cause before it is allowed to propose a fix: read the errors, reproduce the problem, compare with working code, test one hypothesis at a time, and only then change anything. If three fixes in a row fail, it stops and questions the approach instead of trying a fourth.

It's part of Jesse Vincent's [superpowers](https://github.com/obra/superpowers). The skill comes with a few helper docs: root cause tracing, defense in depth, condition-based waiting, and a script that finds which test pollutes the others.

## How to use

Copy the `systematic-debugging/` folder into `~/.claude/skills/` (or `.claude/skills/` in one project). For Codex and others use `~/.agents/skills/`. No setup.

It triggers on its own for any bug, failing test or unexpected behavior. You can also call it directly:

```
> /systematic-debugging the login test fails on CI but passes locally
```

## Credit

- [obra/superpowers](https://github.com/obra/superpowers) by Jesse Vincent, MIT. Skill files copied as is from `skills/systematic-debugging/`, license in `systematic-debugging/LICENSE`
