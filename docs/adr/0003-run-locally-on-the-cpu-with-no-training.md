# 0003. Run locally on the CPU, with no training
Status: Accepted  
Date: 2026-12-21

## Context
The laptop has a Xeon E-2276M, 32 GB of memory and no GPU.

## Options considered
- Pretrained models on the laptop
- Train a model on Kaggle

## Decision
Use pretrained models on the CPU and measure the speed early.

## Consequences
- **Good:** Free to run, private and quick to start.
- **Accepted trade-off:** Accuracy may be lower than a model trained for this exact scene.
