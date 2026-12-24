# 0008. Use AI only to see
Status: Accepted  
Date: 2026-12-21

## Context
It would be possible to ask AI for the decision as well.

## Options considered
- AI for everything
- AI for seeing, code for deciding

## Decision
MediaPipe and YOLO produce measurements. Plain code makes every decision.

## Consequences
- **Good:** Fast, free, testable and explainable.
- **Accepted trade-off:** We tune the limits by hand.
