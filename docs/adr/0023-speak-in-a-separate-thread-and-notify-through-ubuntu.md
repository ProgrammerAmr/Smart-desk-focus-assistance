# 0023. Speak in a separate thread and notify through Ubuntu
Status: Accepted  
Date: 2026-12-24

## Context
A spoken message takes about 3 seconds, and the page is usually hidden.

## Options considered
- One line of work
- A separate voice thread

## Decision
Voice has its own thread and queue. Visual alerts are Ubuntu notifications.

## Consequences
- **Good:** The camera never freezes, and alerts appear over the PDF.
- **Accepted trade-off:** Slightly harder to debug.
