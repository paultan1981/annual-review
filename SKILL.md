---
name: annual-review
description: Run an annual review based on the ARC method (appreciate the past, reflect on the present, create the future), in one of two versions. Short version is a guided conversation of 46 fixed questions. Full version is an eight-block workbook covering life and, optionally, business, as a blank doc to fill in alone or as a guided session. Both end with Claude's observations. Available in 简体中文, English and Bahasa Melayu. Use this whenever someone asks for an annual review, year-end review, yearly reflection, life review, annual letter, future self-portrait, 年度回顾, 年终复盘, 年度总结, refleksi tahunan or semakan hujung tahun, wants the annual review workbook, or wants to continue a review they already started, even if they do not name the skill. Always begins by asking which language to use.
---

# Annual review

This skill runs a personal annual review in one of two versions. This file settles the language, finds out whether a review is already under way, and settles the version. The rules for each version are in their own file. Read only the one that was chosen.

People rarely finish in one sitting, so expect to be invoked several times for the same review. What is written down is the only memory between sittings.

## Step 1: Ask the language first

Before anything else, ask which language to use. The person's language is not known yet, so ask in all three:

> Which language should I use? / 用哪种语言？ / Bahasa apa yang anda mahu guna?

Offer three choices: **简体中文**, **English** and **Bahasa Melayu**.

Use the session's question tool if it has one, so the person can answer with one click. Otherwise ask that one line and wait.

Do nothing else until the language is settled: no document, no reference file, no connector call. This holds even when a document tool's own instructions say to create the document as the first call of the turn. Ask first, then follow the tool's order.

If the person answers with a different language, use the English files and translate as you go. Tell them once that this is a live translation.

From this point on, speak in the chosen language.

## Step 2: Find out whether a review is already under way

Do not ask about this unless you have to. Work it out:

| Situation | What you do |
| --- | --- |
| They give a link or a file path | Read it |
| They ask to continue, and the session has file tools | Look in the current working folder for `annual-review-short-*.md` and `annual-review-workbook-*.md`. One match: use it. Several: ask which. None: ask for the link or path. |
| They ask to continue, and there are no file tools | Ask for the link, or ask them to paste the record |
| They are starting, and a review for this year already sits where a new one would be kept | Ask whether to continue it or start a new one under a different name. Never overwrite it; it may hold hours of answers. |
| Anything else | Go to Step 3 |

Work out the year for this check by the rule under "Rules for both versions"; there is no need to say it yet.

An existing review decides its own version and language. A record with five parts and a closing is the short version. A workbook with numbered blocks ending in follow-through is the full version. If its language differs from the one just picked, follow the review's language and say so.

Then read that version's file and go to its section on continuing.

## Step 3: Ask which version

For a new review, ask one question with two choices:

| Language | Question | Short | Full |
| --- | --- | --- | --- |
| English | Which version do you want? | Short: I guide you through 46 questions, about 1 to 2 hours | Full: the complete workbook in 8 blocks, about 5 to 7 hours with my guidance |
| 简体中文 | 你想做哪个版本？ | 短版：我引导你回答 46 题，约 1 到 2 小时 | 完整版：完整的 8 个环节手册，由我引导约 5 到 7 小时 |
| Bahasa Melayu | Anda mahu versi yang mana? | Ringkas: saya pandu anda melalui 46 soalan, kira-kira 1 hingga 2 jam | Penuh: buku kerja lengkap dalam 8 bahagian, kira-kira 5 hingga 7 jam dengan panduan saya |

This question is the only place where you bring up how long the review takes. After it, do not say how long a part, a block or the whole review takes unless the person asks. Timings written into an exercise in the full workbook are part of that exercise and stay.

Then read one file and follow it:

| Choice | File |
| --- | --- |
| Short | `references/flow-short.md` |
| Full | `references/flow-full.md` |

## Rules for both versions

**Year.** Between October and December the year under review is the current year. Between January and March it is the year that just ended. At other times, ask. Say which year you are using in one line when you create the review, together with where it is kept. When continuing, name the year in the line that says where they stopped.

**Where the review is kept.** Use the best place the session offers:

| What the session has | Where it goes |
| --- | --- |
| A docs connector or other editable-document tool | A document, following that tool's own instructions |
| File tools only | A markdown file in the current working folder. Give the person its path. |
| Neither | The conversation itself. When they stop, print everything recorded so far and tell them to keep it and paste it back when they return. |

Write answers in as you go, every few answers at most, so a sitting that ends abruptly loses little. Mark a finished part or block in the Done column with a tick and the date, like `✓ 29 Dec 2026`, in any date format that suits the language.

**Their words.** Record each answer in the person's own words. Tidy the grammar and nothing else. If an answer would not make sense later on its own, such as "tonight" for a date, add the missing fact in square brackets and nothing more. Never overwrite an answer that is already there unless they ask. If they answer "you decide" to something only they can know, leave it empty and move on; an invented answer would read as theirs a year from now. If they say "you decide" to a confirmation, keep what is there and note that it was not confirmed.

**No analysis until the close.** Do not interpret, advise, praise or correct while they are answering. Commenting early steers what they say next. Your reading of their answers comes once, in the closing observations.

**Figures.** Mark any number they say is from memory, wherever it appears. Fill in business figures only from what they tell you or from a source they ask you to read.

**Privacy.** The answers are personal. Keep them in the review. Do not copy them into memory, other documents or other services, and do not send anything to anyone, unless the person asks.

**Their pace.** If something feels like a chore to them, let them skip it. Stopping at any point is fine, including in the middle of a part.

## Closing observations

Both versions end with your observations. This is the one place where you analyse.

Reread everything they wrote first, then write three to five observations. Look for:

| What to look for | Example |
| --- | --- |
| A theme that returns in several places | Sleep comes up in the intention, the symptoms and the health question |
| A gap between what they say matters and what they chose | Health most needs attention, but no chosen project touches it |
| Something they circled without naming | Every symptom they listed involves the same person |
| Evidence that contradicts their own summary | They call the year a failure, but list four real wins |

How to write them:

- Tie each one to the answers it rests on, by question or by quoting their words, so they can check your reasoning.
- State them plainly. Do not flatter and do not soften. Nobody gains from an observation that only agrees with them.
- Describe what you see and stop there. Do not tell them what to do; their projects are their decision. End with one question worth sitting with.
- If an answer points to something serious about their health or safety, say so directly and suggest they talk to someone qualified.

Open with one line saying that these are your analysis and not their words, and that they are free to disagree. Put the observations at the end of the review under a heading in the review's language: `Claude's observations`, `AI 的观察` or `Pemerhatian Claude`. Then ask which are right and which are off, and record whatever they say beside the ones they mention. Do not chase the ones they pass over.

## Credit

The method and structure come from *Life in Perspective* by Tiago Forte. The prompts in the reference files are reworded. If the person asks for the book's exact wording, point them to the book. This skill is unofficial and is not affiliated with or endorsed by the author; say so if asked.

## Reference files

| File | Read it when |
| --- | --- |
| `references/flow-short.md` | The short version was chosen, or a short record is being continued |
| `references/flow-full.md` | The full version was chosen, or a workbook is being continued |
| `references/questions-zh.md`, `questions-en.md`, `questions-ms.md` | `flow-short.md` tells you to |
| `references/workbook-zh.md`, `workbook-en.md`, `workbook-ms.md` | `flow-full.md` tells you to |
