# APP_FLOW: Content Workflow and Navigation

## 1) Workspace Navigation
- Root docs define system behavior
- .github/prompts contains slash commands
- MOMENT_BANK.md stores raw observations
- WEEKLY_TEMPLATE.md defines cadence

## 2) Session Start Flow
1. Open workspace
2. Read CLAUDE.md
3. Read progress.txt
4. Read IMPLEMENTATION_PLAN.md current step
5. Execute only planned step

## 3) Daily Content Flow
1. Capture 1-3 real moments in MOMENT_BANK.md
2. Run /daily-worksheet with day and lane
3. Fill worksheet blanks from real moments
4. Run /tweet for 4 slots
5. If required by day:
- Run /thread
- Run /article
6. Run /rewrite or /critique on weak drafts
7. Final polish and post

## 4) Weekly Flow
- Monday: tweets only
- Tuesday: tweets + thread
- Wednesday: tweets + article
- Thursday: tweets + thread
- Friday: tweets + article
- Saturday: tweets + thread + article
- Sunday: tweets + thread + article

## 5) Decision Points
- If no real moment is captured: do not publish generic advice; return to moment capture prompts
- If tone feels preachy: run /rewrite with keep tone and beginner constraints
- If hooks are weak: run /hook-bank and replace only the opener

## 6) Error States and Recovery
### E1: Generic Output
- Symptom: content reads broad or copy-paste
- Recovery: inject one specific observation, one concrete scenario, one emotional truth

### E2: Voice Drift
- Symptom: sounds like expert guru
- Recovery: add uncertainty language and remove authority claims

### E3: Session Reset
- Symptom: new session forgets status
- Recovery: enforce CLAUDE.md startup and maintain progress.txt

## 7) Completion Criteria (Per Session)
- Output generated for planned cadence
- progress.txt updated
- lessons.md updated if a repeated mistake appears
