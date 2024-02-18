# 03 — Gram-Schmidt numerical issues

Classical Gram-Schmidt is numerically unstable. The usual fix is MGS
(modified Gram-Schmidt) which orthogonalizes b_k against the already-computed
b_j* one at a time, rather than using the original vectors.

For LLL in floating point, even MGS can drift; good implementations recompute
the mu_ij coefficients from the current basis after every swap/reduction, at
the cost of an O(n) extra operation per step.

## A cheap sanity check

After reduction, compute max(|b_i* - QR_ii|) for the QR factorization of B.
If this is above 1e-6 in double precision, you probably have drift and
should redo the reduction using a rational-arithmetic LLL (pari/gp, Sage).

For typical crystallography problems (3x3, entries of order 1-20 Angstroms)
double precision is fine.
