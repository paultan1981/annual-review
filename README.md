# Annual Review (Claude Code skill)

A Claude Code skill that runs a yearly review of your life and work. It follows the ARC method: appreciate the past, reflect on the present, create the future.

The skill starts by asking which language to use, then which version you want:

| Version | What it is | Time |
| --- | --- | --- |
| Short | Claude asks 46 questions one at a time and keeps the record | About 1 to 2 hours |
| Full | An eight-block workbook, filled in alone or with Claude guiding | About 5 to 7 hours with guidance |

Both versions let you stop at any point and continue another day. Both end with Claude's observations on what you wrote: recurring themes, gaps between what you say matters and what you chose, and things you circled without naming.

## What you end up with

| Version | Output |
| --- | --- |
| Short | A future self-portrait, a project list, two check-in dates, and an optional one-page summary you can share |
| Full | A future self-portrait, a project list, an annual letter and a check-in calendar |

The full version has an optional business block for people who run a business or a business unit.

## Languages

简体中文, English and Bahasa Melayu. Any other language is translated live from the English files.

## Requirements

- [Claude Code](https://claude.com/claude-code), in the CLI, desktop app or IDE.
- Optional: a document connector such as Claude Docs. Without one, the review is written as a markdown file in the working folder.
- Optional: a calendar connector, if you want the check-ins booked at the end.

## Install

```bash
git clone https://github.com/paultan1981/annual-review.git ~/.claude/skills/annual-review
```

Restart Claude Code. The skill shows up as `/annual-review`. It also triggers on requests such as "year-end review", "年度回顾" or "refleksi tahunan".

## Update

```bash
git -C ~/.claude/skills/annual-review pull
```

## Files

| File | Purpose |
| --- | --- |
| `SKILL.md` | Language, version choice, and the rules both versions share |
| `references/flow-short.md` | How the short version runs |
| `references/flow-full.md` | How the full version runs |
| `references/questions-*.md` | The 46 questions of the short version, one file per language |
| `references/workbook-*.md` | The full workbook, one file per language |

## Privacy

Your answers stay in your own review document or file. The skill does not send them anywhere.

## Credit

The method and structure come from *Life in Perspective* by Tiago Forte. The prompts are reworded, and the skill points to the book for the original wording. Buy the book if you use this.

This is an unofficial tool. It is not affiliated with or endorsed by Tiago Forte or the book's publisher.
