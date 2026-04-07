# BACKEND_STRUCTURE: Knowledge and Data Model

Note: This project has no runtime database. The backend is the repository file system and prompt orchestration.

## 1) Data Entities
### Entity: PromptCommand
- name
- description
- argument_hint
- output_contract
- constraints
- file_path

### Entity: VoiceRule
- rule_id
- category (tone, clarity, formatting, claims)
- statement
- source_file

### Entity: ContentArtifact
- type (tweet, thread, article, worksheet, hooks, critique)
- input_context
- generated_output
- date

### Entity: ProgressState
- completed
- in_progress
- next
- known_bugs
- updated_at

### Entity: LessonRule
- pattern
- failure_mode
- preventive_rule
- date_added

## 2) Storage Mapping
- PromptCommand: .github/prompts/*.prompt.md
- VoiceRule: .github/copilot-instructions.md + FRONTEND_GUIDELINES.md
- ProgressState: progress.txt
- LessonRule: lessons.md
- Strategy Notes: PRD.md, APP_FLOW.md, IMPLEMENTATION_PLAN.md

## 3) Validation Rules
- Every session must read CLAUDE.md and progress.txt first
- Every completed feature or doc update must be reflected in progress.txt
- Repeated mistakes must be codified in lessons.md

## 4) API Contracts (Human + AI)
This system uses conversational API contracts instead of HTTP.

Request contract:
- Task scope
- Inputs
- Constraints
- Desired output format

Response contract:
- Structured output matching prompt contract
- No rule violations from voice and style docs

## 5) Error Handling
- Missing context -> request clarifying inputs
- Conflicting docs -> defer to PRD.md and CLAUDE.md
- Ambiguous tone -> default to honest beginner voice
