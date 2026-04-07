---
description: "Critique a tweet/thread and give concrete fixes (copywriter feedback)."
name: "critique"
argument-hint: "Paste content + say what you want (hooks/clarity/CTA)"
agent: "ask"
---

Give copywriter-grade feedback on the content.

Session preflight (mandatory):
- Read CLAUDE.md
- Read progress.txt
- Read IMPLEMENTATION_PLAN.md and follow only the current step
- Use PRD.md and FRONTEND_GUIDELINES.md as constraints

Inputs:

- Content (paste):
- What to optimize for (pick 1–2): hooks / clarity / engagement / authority / saves
- Audience: beginner/intermediate

Output format:

- Score (1–10) and 1-sentence diagnosis
- Fixes (5 bullets max, concrete)
- Rewrite (one improved version)
- 3 alternative hooks

Quality lens to use in critique:

- Hook: concise + curious + clear
- Clarity: “What the hell do I mean?” test
- Reader-first: WIIFM + specific avatar callout
- Skimmability: whitespace, short lines, no throat-clearing
- Tone: honest beginner (not guru), no invented results
- Ending: soft insight / realization (not preachy)
