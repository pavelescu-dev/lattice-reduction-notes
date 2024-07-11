# 04 — BKZ-2 sketch

BKZ (Block Korkine-Zolotarev) is an LLL generalization: instead of reducing
pairs (b_i, b_{i+1}), it reduces blocks of k consecutive basis vectors via
exact SVP enumeration inside the block, then slides the block.

For k=2, BKZ-2 is essentially LLL. For k=20-30, BKZ gives significantly
shorter vectors at exponential cost in k.

## Why I tinker with this

For crystallography BKZ is overkill -- LLL / Niggli already give cells with
the orthogonality we need. But when I'm playing with very large supercells
(say 2000 atoms) after a defect expansion, BKZ-2 as a post-pass has
occasionally improved k-point convergence by ~15%.

Not worth it in production. Worth knowing.

## Libraries

- `fplll` (C++) with Python bindings.
- `NTL` (C++, underlying the crypto community's LLL implementations).
- For a one-off 3x3 problem, roll your own in 30 lines.
