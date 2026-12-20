# CP², 2CP², and 3CP² Admit Infinitely Many Unmarked Exotic Smoothings with Negative Yamabe Invariant

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026; registry link added; mathematics unchanged)  
**Preprint:** [Zenodo (latest version): 10.5281/zenodo.25156376](https://doi.org/10.5281/zenodo.25156376) ([v3: 10.5281/zenodo.25452020](https://doi.org/10.5281/zenodo.25452020)) | [Hexagon 2612.01696](https://hexagonmath.org/2612.01696)

## Abstract

Building on the Airy nonabelian monopole theory of OpenAI (December 2026), we prove that CP², 2CP², and 3CP² each admit infinitely many pairwise nondiffeomorphic unmarked exotic smoothings—extending to connected sums with odd-order spun lens spaces B_n and H_g = #^g(S¹ × S³)—with strictly negative smooth Yamabe invariant (addressing Kirby's list, K3, and Rosenberg's 2007 conjecture). On M_k = k(CP²-bar) (k in {1, 2, 3}), coupling to K-hat = (Spin(4) × SU(2)⁴)/<(-1; -1, -1, -1, +1)> with triple twist w₂(P_A) = w₂(P_B) = w₂(P_C) = w₂(TX), w₂(P_D) = 0 keeps index zero, eliminates marked stabilizers, and gives bare CP²-bar moduli space (S²)³ with Euler count ±6. Connected-sum polynomiality and orientation-sign squaring establish all-pairs unmarked nondiffeomorphism and uniform bounds Y <= -4π√(8 - 2k) < 0 for m = 1 and all sufficiently large m, giving non-spin definite counterexamples to Rosenberg's conjecture (unconditionally for k = 2, 3, and in the small-perturbation chamber for k = 1). Key deductions and supporting results are verified in Lean.

## Contents

- `exotic_cp2_negative_yamabe_v3.pdf` — compiled preprint PDF (`v3`, 25 pages; MD5 `495562290a94aeebdaf27b7c90fb6184`).
- `exotic_cp2_negative_yamabe_v3.tex` — standalone single-file LaTeX source (compiles cleanly with `pdflatex`; MD5 `967b16ce3647e4d5e76c7e1fe22d7345`).
- `SHA256SUMS` — SHA-256 checksums for all tracked repository files.

The first version (`v1.02`) remains available at tag `v1.02`.

## Formal Verification Companion

Only the sharp finite unsigned polynomial comparison theorem was checked locally with `lake comparator` using `nanoda 0.4.32` (zero custom axioms) and registered on Palomar at [`PALOMAR-2026-12-18-000024`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000024&version=1). Supporting arithmetic, algebraic, and conditional deduction steps are formalized separately in the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_exotic-cp2-negative-yamabe/tree/v2.01/lean) (Apache-2.0).

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).
