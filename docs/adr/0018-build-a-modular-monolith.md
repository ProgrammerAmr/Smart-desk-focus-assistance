# 0018. Build a modular monolith
Status: Accepted  
Date: 2026-12-24

## Context
The owner wants to practise clean structure.

## Options considered
- One large script
- Modular monolith
- Microservices

## Decision
One program with modules that each have one responsibility and clear borders.

## Consequences
- **Good:** Each part can be understood and tested alone.
- **Accepted trade-off:** More organisation at the start.
