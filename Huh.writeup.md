# Assignment 5 Write-Up

## Design
For this assignment, I modeled image denoising as an energy-minimization problem using a pairwise Markov Random Field (MRF). Each unknown clean pixel $x_i \in \{-1,+1\}$ is connected to its observed noisy version $y_i$, and also to its four neighboring clean pixels. This structure is useful because it captures the two goals of the task at the same time: stay consistent with the noisy observation and enforce local smoothness in the recovered image.

## Algorithm Description
I used coordinate descent and initialized with the noisy image ($x=y$). For each pixel, I checked whether flipping from $x_i$ to $-x_i$ would reduce energy, and applied the flip only when it improved the objective. To make updates efficient and stable, I used a red-black checkerboard sweep: update one parity class while holding the other fixed, then switch. I repeated this until no useful flips remained (or stage max iterations were reached).

## Parameter Justification
The model energy is:

$$
E(\vec{x},\vec{y}) = h\sum_i x_i - \beta\sum_{\{i,j\}}x_ix_j - \eta\sum_i x_i y_i
$$

I used a two-stage parameter schedule:

1. Stage 1: $h=-0.27$, $\beta=0.54$, $\eta=0.20$
2. Stage 2: $h=0.27$, $\beta=1.06$, $\eta=3.83$

These values were tuned empirically. Stage 1 favors neighborhood regularization and removes obvious isolated noise. Stage 2 increases data agreement and sharpens final structure. In practice, this staged setup performed better than a single fixed parameter setting.

## Evaluation
I measured recovery using pixel-wise accuracy against the clean reference image.

- Baseline noisy accuracy: **89.97%**
- Final denoised accuracy: **97.92%**

This exceeds the 96% target. The solver converged quickly (3 iterations in stage 1 and 3 in stage 2), and the visual results also show reduced speckle noise with cleaner boundaries.

## Reflection
This lab made the smoothness-versus-data-fit tradeoff very concrete. Small parameter changes can significantly affect edge quality and residual noise. I also found that staged coordinate descent is a practical strategy: a coarse cleanup pass followed by a refinement pass gave a clear quality gain.
