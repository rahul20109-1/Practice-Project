---
description: "Generate tweet + thread ideas tailored to Rahul’s niche and audience."
name: "idea-sprint"
argument-hint: "Themes you want + how many ideas"
agent: "ask"
---

Generate content ideas Rahul can write today.

Session preflight (mandatory):
- Read CLAUDE.md
- Read progress.txt
- Read IMPLEMENTATION_PLAN.md and follow only the current step
- Use PRD.md, APP_FLOW.md, FRONTEND_GUIDELINES.md, and WEEKLY_TEMPLATE.md as constraints

Inputs:

- Themes (examples: habits, persuasion, procrastination, identity, attention, social proof, writing practice):
- Audience segment (beginner/intermediate):
- Mix: % single tweets vs threads (e.g., 70/30):
- Count (default 20):
- Lanes to include (optional): psychology of inaction / writing practice / AI for thinking / build in public

Constraints:

- No clickbait. No fake authority.
- Tie back to audience-building/writing online when relevant.
- Prefer “transformation” framing (Point A → Point B) over broad topics.
- Include a mix of magnetic content: personality, advice, stories.

Voice constraints:

- Ideas should fit a beginner documenting their journey.
- Each idea should tie back to a relatable moment or feeling (fear, overthinking, inconsistency).
- No guru tone, no invented results.
- If lanes are omitted, default to WEEKLY_TEMPLATE.md lane for the current day when possible.

Output format (numbered):

- Type (Tweet/Thread):
- Premise (1 line):
- Lane (A/B/C/D or name):
- Angle (lesson/story/framework/build-in-public):
- One suggested hook (≤12 words)

Optional (if you can): add 3–5 Article ideas at the end using the same lanes.
