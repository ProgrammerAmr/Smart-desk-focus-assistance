# 0020. Store sessions as JSON and show the report as a page
Status: Accepted  
Date: 2026-12-24

## Context
A session must be saved and displayed.

## Options considered
- JSON files and a page
- SQLite and a report inside the app

## Decision
One JSON file for each session, shown as an HTML and CSS page.

## Consequences
- **Good:** Easy to open, read and explain.
- **Accepted trade-off:** Comparing many sessions is harder.
