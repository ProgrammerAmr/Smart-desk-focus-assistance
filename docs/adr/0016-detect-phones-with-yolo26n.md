# 0016. Detect phones with YOLO26n
Status: Accepted  
Date: 2026-12-23

## Context
Two small Ultralytics models fit the job.

## Options considered
- YOLOv8n
- YOLO26n

## Decision
YOLO26n, with YOLOv8n as the fallback.

## Consequences
- **Good:** More accurate and faster in the maker's own comparison. Switching back can be as small as changing the file name.
- **Accepted trade-off:** Fewer tutorials. The published numbers are not about phones or this laptop.
