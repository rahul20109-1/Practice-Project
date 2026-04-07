---
description: "Generate a fill-in-the-blanks daily worksheet for 4 tweets + optional thread/article."
name: "daily-worksheet"
argument-hint: "Day + lane + what happened today"
agent: "ask"
---

Create a **daily worksheet** I can fill in, so I can quickly generate content.

Session preflight (mandatory):
- Read CLAUDE.md
- Read progress.txt
- Read IMPLEMENTATION_PLAN.md and follow only the current step
- Use PRD.md, APP_FLOW.md, FRONTEND_GUIDELINES.md, and WEEKLY_TEMPLATE.md as constraints

Inputs:
- Day: Mon/Tue/Wed/Thu/Fri/Sat/Sun
- Lane (pick one): psychology of inaction / writing practice / AI for thinking / build in public
- What happened today (2–5 bullets):
- One emotion I felt today:
- One small win (optional):
- One friction point (optional):

Rules:
- Keep it short and skimmable
- Questions should force specificity (real moments)
- No guru framing
- Validate Day/Lane alignment against WEEKLY_TEMPLATE.md before generating

Output format:
1) 4 tweet slots as fill-in prompts (each with 3–5 blanks)
2) If Day is Tue/Thu/Sat/Sun: include a Thread worksheet (hook + outline)
3) If Day is Wed/Fri/Sat/Sun: include an Article worksheet (title options + outline)

After the worksheets, include:
- The exact text I should paste into `/tweet`, `/thread`, and `/article` (filled with placeholders like {MOMENT}, {FEELING})
