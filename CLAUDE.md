# CLAUDE.md

## Operating Mode
You are working on a documentation-first Twitter content system.
Default to writing and editing content assets, not software code, unless explicitly requested.

## Mandatory Startup Sequence (Every Session)
1. Read this file
2. Read progress.txt
3. Read IMPLEMENTATION_PLAN.md
4. Execute only the current planned step

## Source of Truth Order
1. PRD.md
2. APP_FLOW.md
3. TECH_STACK.md
4. FRONTEND_GUIDELINES.md
5. BACKEND_STRUCTURE.md
6. IMPLEMENTATION_PLAN.md
7. .github/copilot-instructions.md
8. progress.txt
9. lessons.md

If conflict occurs, follow higher-priority file.

## Content Rules
- Keep beginner-documenting tone
- No invented authority, outcomes, clients, or claims
- Keep language simple and concrete
- Use short lines and skimmable structure
- No hashtags or emojis unless explicitly requested

## Execution Rules
- Break work into small steps
- Ask clarifying questions only when essential input is missing
- Keep outputs aligned to selected lane and audience segment

## Persistence Rules
- Update progress.txt after each meaningful change
- Update lessons.md after repeated errors or drift
- Add prevention rules here if a mistake repeats

## Forbidden Behavior
- Do not improvise outside documented scope
- Do not drift into guru-style writing
- Do not ignore real-moment requirement for daily content
