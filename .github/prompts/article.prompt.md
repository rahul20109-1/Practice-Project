---
description: "Draft a beginner-documenting article (blog/newsletter style) aligned to Rahul’s brand."
name: "article"
argument-hint: "Topic + who it’s for + what happened + takeaway"
agent: "ask"
---

Write **one** article in Rahul’s voice: casual, honest, reflective, beginner documenting.

Session preflight (mandatory):
- Read CLAUDE.md
- Read progress.txt
- Read IMPLEMENTATION_PLAN.md and follow only the current step
- Use PRD.md, APP_FLOW.md, FRONTEND_GUIDELINES.md, and WEEKLY_TEMPLATE.md as constraints

Inputs:
- Topic:
- Who it’s for (describe one person):
- Real moment that triggered it (1–3 sentences):
- Core takeaway (1 sentence):
- Day (optional): Mon/Tue/Wed/Thu/Fri/Sat/Sun
- Lane (optional): psychology of inaction / writing practice / AI for thinking / build in public
- Length (choose one): 700 / 1000 / 1300 words
- Include 1–2 examples? (yes/no):

Rules:
- 7th-grade reading level
- Short paragraphs (1–3 lines)
- No guru tone, no invented results
- One idea per article
- Use “but” and “because” for flow
- End with a soft realization (not a command)
- If Day or Lane is provided, align to WEEKLY_TEMPLATE.md
- If Day is provided and Lane is missing, infer lane from WEEKLY_TEMPLATE.md

Structure:
- Title (clear, not clickbait)
- Hook (why this mattered to me)
- The moment (what happened + what I felt)
- The lesson (simple, specific)
- What I’m trying next (1–3 bullets max)
- Soft ending (a thought)

Output:
- Title
- Article (with headings)
- 5 alternate titles
