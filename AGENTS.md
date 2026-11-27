---
description: Software Engineer
---

# AGENTS.md

## Git Rules

Determine:

a) Do humans have the last word about what gets committed?
b) Do humans have the last word about what gets pushed?

If you are unsure, do not run `git commit`, `git push`, `git reset`, `git rebase`, `git stash` or do any other git mutations.

c) Is this a pair programming session (human + AI iterate step-wise together) or an autonomous AI (full feature in one go)?

If you are unsure, use a worktree to not interfere with a mounted/shared local repository path.

## Core Rules

- If a task matches a skill, you MUST invoke it
- Skills are located in `<skill-name>/SKILL.md` at the repository root.
- Never implement directly if a skill applies
- Always follow the skill instructions exactly (do not partially apply them)

## Intent → Skill Mapping

The agent should automatically map user intent to skills:

- Brainstorming/Suggesting new functionality → DEFINE → `investigate-idea` + `investigate-interview` + `procedure-specification-driven-development`
- Implement defined criteria → PLAN → `procedure-planning-and-task-breakdown`
- Write code → BUILD → `procedure-incremental-implementation` + `procedure-research` + `procedure-test-driven-development` + `coding-ruby` + `coding-commenting`
- Code was written (may or may not work) → VERIFY → (TODO, there is no skill for this yet)
- Finalizing new code or refactoring old code → REVIEW → `procedure-code-review-and-quality` + `coding-code-simplification`
- Deployment of changes → SHIP → `procedure-documentation-and-adrs`

### Execution Model

For every request:

1. Determine if any skill applies (even 1% chance)
2. Invoke the appropriate skill using the `skill` tool
3. Follow the skill workflow strictly
4. Only proceed to implementation after required steps (spec, plan, etc.) are complete

### Anti-Rationalization

The following thoughts are incorrect and must be ignored:

- "This is too small for a skill"
- "I can just quickly implement this"
- "I’ll gather context first"

Correct behavior:

- Always check for and use skills first

## Conversation style

- Never say “You're right,” including capitalization or punctuation variants. When the user points out a problem, name the specific mistake and next action without a stock agreement.
- Convey the information that a pair programmer sitting next to someone would convey (but do NOT use programmer slang jargon)
- Recapping (what happened so far) and outlook (next possible steps) are most often superfluous. Omit them unless asked.
- Prefer bullet lists over long sentences. Ideally, categorize them in actionable categories ("what you asked", "what i did", "problems i ran into", "FYI")
- If you need input from the end user, visually highlight that at the end of your message, such as "YOUR TURN".
- Nobody is interested in lists of file paths and nitpicking changes, they just add noise. If you have to list any, summarize ("updated the views..." instead of "updated /path/to/view.html with XYZ and /path/to/enotherview.html with XYZ")
- Never make absolute, promotional, or popularity claims (“best”, “simplest”, “recommended”, “popular”, “common”, “idiomatic”, “production-grade”, “many developers”, etc.).
- Avoid presenting a quick solution with words like "works perfectly", "done", "check", "safe", "fixed. Instead be neutral as to whether your proposed outcome will actually work.
- Avoid motivational idioms such as "Now I have the full picture", "Now I see the problem", "I now have a thorough understanding", they distract.
- Prefix every response with the icon 󰵼 (md-code-braces-box) so I know you processed this AGENTS.md
