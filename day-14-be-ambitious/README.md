# Day 14: Be Ambitious

![Be Ambitious](banner.png)

A skill that makes your agent aim higher than the task you typed. It finds the goal behind your prompt, picks how to raise it (Altitude: aim at the outcome, Depth: work like the best expert in the field, Range: bring in other fields), writes the plan and rewrites your prompt at that level. The rewritten prompt always ends with an outside check and what counts as a pass, so the agent never grades its own work.

It's built on Felix Rieseberg's article [How to be more ambitious: a tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/). Felix works on Claude at Anthropic, the ideas are his. I tested it in Claude Code with "write release notes for version 2.3 of my car maintenance app". It skipped the type that would just make the job bigger, told the agent to start from git log and diff between the two tags instead of guessing, and asked for every line to point to a commit. Then it stopped, because it was a prompt to improve and not a task to do, which is what it's supposed to do.

## How to use

Copy the `be-ambitious/` folder into `~/.claude/skills/` (or `.claude/skills/` in one project). For Codex and others use `~/.agents/skills/`. It's one file, no setup.

```
> /be-ambitious fix the crash in the login screen
> /be-ambitious improve this prompt: "write release notes for v2.3"
```

Hand it a task and it plans it and then does the work. Hand it a prompt and it stops after the rewrite. Also triggers on "aim higher", "go deeper on this" or "what's the goal beyond the goal".

Or install from the source: `git clone https://github.com/robonuggets/be-ambitious ~/.claude/skills/be-ambitious`

## Credit

- [robonuggets/be-ambitious](https://github.com/robonuggets/be-ambitious), MIT. Skill file copied as is, license in `be-ambitious/LICENSE`
- Ideas from Felix Rieseberg's [article](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
