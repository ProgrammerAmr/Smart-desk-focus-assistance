# 0021. FastAPI on this machine opens the camera
Status: Accepted  
Date: 2026-12-24

## Context
The page is hidden behind the PDF while studying, and browsers slow down hidden pages.

## Options considered
- The browser opens the camera
- The backend opens the camera

## Decision
FastAPI runs on 127.0.0.1 and Python opens the camera.

## Consequences
- **Good:** Watching continues when the page is hidden, and test clips use the same path.
- **Accepted trade-off:** Not ready to be hosted on the internet.
