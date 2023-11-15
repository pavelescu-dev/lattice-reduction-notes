# 01 — LLL Introduction

The LLL algorithm (Lenstra-Lenstra-Lovasz, 1982) produces an almost-shortest
basis of a lattice in polynomial time. For DFT work the interesting part is
not the cryptographic applications but the fact that a reduced basis gives a
unit cell with near-orthogonal vectors, which keeps Brillouin-zone sampling
numerically well-conditioned.

## Parameters

- delta (typically 3/4): tradeoff between quality and speed.
- The algorithm guarantees |b_1| <= (2/sqrt(4*delta-1))^(n-1) * lambda_1(L).

## 3x3 example

Start with basis:

```
b1 = (2, 0, 0)
b2 = (1, 5, 0)
b3 = (0, 3, 7)
```

Gram-Schmidt:

- b1* = b1
- mu_21 = <b2,b1>/<b1,b1> = 2/4 = 0.5
- b2* = b2 - 0.5 b1 = (0, 5, 0)
- ...

(Fill in: result is already reduced because all mu_ij <= 1/2.)

## Why it matters for DFT

A long, skewed cell vector = a short reciprocal vector = a distorted BZ that
demands more k-points in one direction to resolve the same band structure.
LLL-reducing first gives uniform k-spacing for the same quality.

See also: Grosse-Kunstleve, Sauter, Adams (2003) on Niggli reduction.
