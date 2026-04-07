---
description: "Write 4 daily slot-based tweets for Rahul (beginner documenting the journey)."
name: "tweet"
argument-hint: "Topic + angle + CTA (optional)"
agent: "ask"
---

Write **4** stand-alone X tweets in Rahul’s voice, matching the daily slots.

Session preflight (mandatory):
- Read CLAUDE.md
- Read progress.txt
- Read IMPLEMENTATION_PLAN.md and follow only the current step
- Use PRD.md, APP_FLOW.md, FRONTEND_GUIDELINES.md, and WEEKLY_TEMPLATE.md as constraints

Inputs (fill what you know):

- Topic:
- Angle (choose one: lesson / story / framework / mistake / build-in-public):
- Day (optional): Mon/Tue/Wed/Thu/Fri/Sat/Sun
- Lane (optional): psychology of inaction / writing practice / AI for thinking / build in public
- Audience segment (beginner/intermediate):
- Desired outcome (follow/engagement/replies):
- CTA (optional):
- Constraints (optional: no controversy, no sales, etc.):

Rules:

- 1 tweet each (no threads)
- 240 characters max each
- No hashtags, no emojis
- Strong hook in the first 6–10 words (clear > clever)
- One idea per tweet
- 7th-grade reading level
- Beginner documenting tone (honest, reflective; uncertainty is OK)
- Default to reader transformation (Point A → Point B) but from personal experience
- Use whitespace and short lines for skimmability
- Use “but” and “because” for flow
- End with a soft insight or realization (not a command)
- If Day or Lane is provided, align messaging with WEEKLY_TEMPLATE.md
- If Day is provided and Lane is missing, infer lane from WEEKLY_TEMPLATE.md

Slots (produce exactly one tweet per slot):

- Slot 1 — Motivational thought (original, from a real moment; not a quote)
- Slot 2 — StoryTweet (setup → feeling → soft realization)
- Slot 3 — Tiny tip/framework (beginner-level; specific; practical)
- Slot 4 — Build-in-public log (what I did → what felt hard → what I’m noticing)

Output format:

Slot 1: ...

Slot 2: ...

Slot 3: ...

Slot 4: ...
