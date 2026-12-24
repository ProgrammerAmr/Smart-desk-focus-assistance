# 0015. Measure eye closure with blendshapes
Status: Accepted  
Date: 2026-12-23

## Context
We need one number for how closed the eyes are.

## Options considered
- EAR, a ratio we compute from eye points
- MediaPipe blendshapes

## Decision
Blendshapes, with a personal limit from calibration.

## Consequences
- **Good:** Less code, and a ready score from 0 to 1.
- **Accepted trade-off:** We cannot fully explain how the model reaches the score. It is not proven better than EAR here.
