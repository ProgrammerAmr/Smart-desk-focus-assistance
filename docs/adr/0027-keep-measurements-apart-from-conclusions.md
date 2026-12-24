# 0027. Keep measurements apart from conclusions
Status: Accepted  
Date: 2026-12-24

## Context
A camera sees a turned head. It does not see concentration.

## Options considered
- Log only the final state
- Log both separately

## Decision
The log stores observations and inferences separately. The report says 'time without observed distraction', not 'focus percentage'.

## Consequences
- **Good:** Honest, and easier to debug.
- **Accepted trade-off:** The file is slightly larger and the wording less catchy.
