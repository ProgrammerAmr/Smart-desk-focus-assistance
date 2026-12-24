# 0009. Handle absence step by step
Status: Accepted  
Date: 2026-12-21

## Context
Leaving during a break is fine, but leaving while studying is not. A continuous alarm would annoy everyone at home.

## Options considered
- Alarm without stopping
- Pause at once
- Step by step

## Decision
First alert at 5 seconds, then every 15 seconds. At 60 seconds, stop, pause the timer and record an unplanned break. Resume when the face returns. Planned breaks raise nothing.

## Consequences
- **Good:** Understands the situation and calms down by itself.
- **Accepted trade-off:** Up to four alerts in the first minute.

## Note
The first version waited 10 seconds. The owner changed the timing on the same day.
