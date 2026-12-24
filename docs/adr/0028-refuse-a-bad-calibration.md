# 0028. Refuse a bad calibration
Status: Accepted  
Date: 2026-12-24

## Context
Calibrating while sleepy would teach the app that sleepy is normal.

## Options considered
- Accept any result
- Check and repeat

## Decision
Reject values that do not make sense, say why, and ask again.

## Consequences
- **Good:** Protects every rule that depends on calibration.
- **Accepted trade-off:** Some users will need a second try.
