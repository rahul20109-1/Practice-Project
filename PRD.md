# PRD: Twitter Content System (Rahul)

## 1) Product Summary
A documentation-first content operating system for X/Twitter that helps Rahul publish consistently in a beginner-documenting voice.

## 2) Target User
- Primary: Rahul (single operator)
- Audience served by content: beginner to intermediate creators building an audience and monetization path

## 3) Problem
Without structure, content output becomes inconsistent, vague, and hard to scale across sessions.

## 4) Goals
- Publish 4 tweets daily
- Publish 3-4 threads weekly
- Publish 3-4 articles weekly
- Preserve a consistent brand voice across all outputs
- Reduce session reset by storing context and progress in project files

## 5) Non-Goals
- Building a web app or SaaS product
- Building a scheduling platform
- Running analytics automation

## 6) Core Requirements
### R1: Voice Consistency
All outputs must follow:
- Beginner documenting journey
- Casual, honest, reflective tone
- No guru framing
- No invented outcomes or authority

### R2: Content Quality
Every output must optimize for:
- Clarity over cleverness
- One core idea per post
- Short lines and skimmability
- Reader-first framing (WIIFM)

### R3: Publishing Cadence Support
System must produce content aligned to:
- 4 daily tweet slots
- Weekly lanes and themes
- Optional thread/article generation based on day

### R4: Documentation-First Workflow
AI must reference canonical docs before producing or editing content.

### R5: Session Persistence
Each session must start with existing state and end with updates to progress and lessons.

## 7) Success Criteria
- Daily output generated in under 30 minutes
- Outputs require minimal manual rewrite for tone drift
- New AI sessions can continue work without re-explaining context

## 8) Constraints
- Use only approved voice and prompt rules in this repository
- No hashtags or emojis unless explicitly requested
- Keep reading level around grade 7

## 9) Risks
- Tone drift into guru style
- Generic outputs not grounded in real moments
- Losing continuity across sessions

## 10) Mitigations
- Enforce CLAUDE.md startup checklist
- Require real-moment inputs from last 48 hours
- Update progress.txt and lessons.md every session
