# teach-me

An AI agent skill based on [Learning by teaching](https://en.wikipedia.org/wiki/Learning_by_teaching).

Instead of the AI lecturing you, it pretends it knows nothing about a topic and asks honest beginner questions while you teach it from scratch. If you skip a step, use jargon, or hit a gap, it won't fill it in for you. At the end, it drops character and tells you what you explained clearly, what stayed fuzzy, and anything that was wrong.

## Install

```bash
npx skills add sercandogan/teach-me
```

Or copy `skills/teach-me/SKILL.md` into your `.claude/skills/teach-me/` or `.cursor/skills/teach-me/` folder.

## Usage

Run `/teach-me <topic>` or just say "let me teach you about <topic>".