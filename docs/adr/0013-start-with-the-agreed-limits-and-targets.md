# 0013. Start with the agreed limits and targets
Status: Accepted  
Date: 2026-12-23

## Context
'Works well' cannot be tested.

## Options considered
- Decide limits now
- Decide while coding

## Decision
Use the numbers in the contract, with 85% phone detection and at most one false alarm in 25 minutes as targets.

## Consequences
- **Good:** Everything can be tested.
- **Accepted trade-off:** The first numbers are guesses and will be tuned with evidence.
