# 02 — Cell reduction: Niggli vs. LLL

Niggli reduction is the canonical approach in crystallography. It produces a
unique cell (the Niggli cell) that is both primitive and as close to
orthogonal as the symmetry allows. LLL reduction is more general but does
not respect the crystallographic conventions.

## When to use which

- Input is a large supercell with distorted vectors after expansion/slab
  construction -> LLL first to fix numerical ugliness.
- Input is a standard CIF from ICSD/COD -> already Niggli-reduced, don't
  touch.
- Input is a symmetry-reduced primitive cell but you want a conventional one
  for publication -> use spglib's `find_primitive` / `standardize_cell`.

## Useful tools

- `spglib` (Python bindings): `spglib.niggli_reduce(cell)`
- `ase.build.cut`: for constructing specific slab orientations; run LLL
  post-cut to clean up the resulting basis.
- QE's `cell_fixed` lets you keep the user-provided non-conventional cell for
  reproducibility.

## Gotcha

Running `niggli_reduce` on an already-relaxed cell will re-label the axes
(a, b, c) in ways that break k-point paths if you hard-coded them. Always
recompute the high-symmetry path after reduction.
