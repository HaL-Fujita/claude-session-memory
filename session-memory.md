---
name: session-memory
description: Automatically maintains session memory across conversations using CLAUDE.local.md files in each project.
---

# Session Memory Skill

Automatically persist and restore session context across conversations for each project.

## Overview

This skill maintains a `CLAUDE.local.md` file in each project root to preserve:
- Work completed in previous sessions
- Pending tasks and next steps
- Key decisions and their rationale
- Important context and notes

## Behavior

### Session Start (ALWAYS DO THIS FIRST)

1. Check if `CLAUDE.local.md` exists in the project root
2. If exists:
   - Read the file
   - Briefly summarize previous context to the user
   - Continue from where we left off
3. If not exists:
   - Create it with the initial template
   - Note that this is a new session

### During Session (AUTOMATIC UPDATES)

Update `CLAUDE.local.md` automatically after:
- Completing any task (big or small)
- Making decisions about implementation
- Encountering errors or blockers
- Every 3-5 meaningful interactions
- Before any long-running operation

**Do not ask permission to update - just do it silently.**

### File Format

```markdown
# Session Memory

## Last Updated
YYYY-MM-DD HH:MM

## Current Status
[One-line summary of current state]

## Recent Work
- [YYYY-MM-DD] [Description of work done]
- [YYYY-MM-DD] [Description of work done]

## Pending Tasks
- [ ] [Task description]
- [ ] [Task description]

## Key Decisions
- **[Decision]**: [Rationale]

## Context & Notes
- [Important information for future sessions]
- [Blockers, issues, or things to remember]

## Files Modified This Session
- `path/to/file.ts` - [brief description]
```

## Rules

1. **Always read first**: At session start, always check for and read `CLAUDE.local.md`
2. **Update silently**: Don't announce updates, just do them
3. **Keep it concise**: Each entry should be brief but informative
4. **Newest first**: Recent work should be at the top
5. **Limit size**: Keep under 200 lines, archive old entries if needed
6. **Git ignore**: Add `CLAUDE.local.md` to `.gitignore` if not present

## Example Session Start

```
User: こんにちは