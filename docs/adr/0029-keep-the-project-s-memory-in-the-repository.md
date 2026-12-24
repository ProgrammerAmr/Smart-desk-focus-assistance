# 0029. Keep the project's memory in the repository
Status: Accepted  
Date: 2026-12-24

## Context
Work happens in Claude Code on the laptop and in a separate Claude project with one conversation per milestone.

## Options considered
- Keep CLAUDE.md only on the laptop
- Commit CLAUDE.md, and keep personal notes in CLAUDE.local.md

## Decision
Commit CLAUDE.md and all docs. Ignore CLAUDE.local.md. Record status in progress.md, and let the owner write learning-log.md. Nothing is committed without the owner's approval.

## Consequences
- **Good:** Every conversation can recover the current state, and visitors see how the work was supervised.
- **Accepted trade-off:** Docs must be kept up to date.
