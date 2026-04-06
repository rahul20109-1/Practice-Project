# Twitter Content System (Rahul)

This workspace is a minimal, repeatable content system built on VS Code Copilot Chat prompt files.

## How to use

Open Copilot Chat → type `/` → run one of these:

- `/tweet` → generates 4 daily slot-based tweets
- `/thread` → drafts one honest beginner-style thread
- `/article` → drafts one beginner-documenting article
- `/daily-worksheet` → generates fill-in-the-blanks prompts for today
- `/idea-sprint` → generates content ideas
- `/hook-bank` → generates hook options
- `/rewrite` → rewrites a draft
- `/critique` → critiques + rewrites

## The core rules (brand voice)

- Beginner documenting the journey (casual, honest, reflective)
- Talk to one person: your past self
- One idea per post
- 7th-grade reading level, short lines, whitespace
- No guru tone, no invented results
- Clear > clever hooks, no clickbait
- End with a soft realization

## Publishing cadence

- 4 tweets every day
- 3–4 threads per week
- 3–4 articles per week

See WEEKLY_TEMPLATE.md for the repeatable weekly structure.

## Files that control behavior

- .github/copilot-instructions.md → always-on writing rules
- .github/prompts/*.prompt.md → the slash commands in chat
