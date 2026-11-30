# Day 13: Answer Me With HTML

![Answer Me With HTML](banner.png)

A skill that makes your agent answer hard questions with one HTML page instead of a wall of text in the terminal. Flows, tables, callouts, state machines, sequence diagrams, charts, with light and dark mode, all in a single HTML file you open in the browser.

The agent doesn't hand-write the HTML. It writes a short Markdown draft and a CLI that ships with the skill (`scripts/am.mjs`, one file, no npm install) draws the page. So it's fast and doesn't burn tokens on SVG coordinates and CSS. The page on the banner is a real render from the skill's CLI, a `git push` explainer I made to test it.

## How to use

Needs Node.js 20+.

Copy the `answer-me-with-html/` folder into `~/.claude/skills/` (or `.claude/skills/` in one project). For Codex and others use `~/.agents/skills/`. Then just ask like you normally would:

```
> explain the TCP three-way handshake
> map out how the modules in this repo fit together
> redis or memcached for our cache?
```

Pages are saved in `~/.answer-me-with-html/pages/` and open in your browser. Tell your agent "stop opening the browser" and it turns that off (`am config set open off`).

By default it makes a page whenever it thinks a page helps more than text, so it shows up a lot. Say "plain text" when you don't want one.

It checks GitHub for a new version once a day (only downloads `package.json`, sends nothing about you). Turn it off with `AM_NO_UPDATE_CHECK=1` or `am config set update_check false` (`am` is `node <skill folder>/scripts/am.mjs`).

Or install from the source: `npx skills add QingYunA/answer-me-with-html`, or in Claude Code:

```
/plugin marketplace add QingYunA/answer-me-with-html
/plugin install answer-me-with-html@answer-me-with-html
```

## Credit

- [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html), MIT. Skill files copied as is (v0.6.4), license in `answer-me-with-html/LICENSE`
- Bundled Bangers font is SIL OFL 1.1, license in `answer-me-with-html/licenses/`
