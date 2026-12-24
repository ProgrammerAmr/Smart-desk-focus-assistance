# 0017. Plan for failures and mark false alarms
Status: Accepted  
Date: 2026-12-23

## Context
Cameras disconnect, light changes and models make mistakes.

## Options considered
- Handle problems as they appear
- Decide the behaviour now

## Decision
Follow the failure table in the AI design, and add an 'I was focused' button.

## Consequences
- **Good:** No sudden crash, and false alarms can be counted.
- **Accepted trade-off:** A little more interface work.
