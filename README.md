# CP², 2CP², and 3CP² Admit Infinitely Many Unmarked Exotic Smoothings with Negative Yamabe Invariant

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/JDEAZ.XNFHA  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25452020  
**Preprint (Zenodo, all versions):** https://doi.org/10.5281/zenodo.25156376  
**Preprint (Hexagon):** https://hexagonmath.org/2612.01696

## Abstract

Building on the Airy nonabelian monopole theory of OpenAI (December 2026), we prove that CP², 2CP², and 3CP² each admit infinitely many pairwise nondiffeomorphic unmarked exotic smoothings—extending to connected sums with odd-order spun lens spaces B_n and H_g = #^g(S¹ × S³)—with strictly negative smooth Yamabe invariant (addressing Kirby's list, K3, and Rosenberg's 2007 conjecture). On M_k = k(CP²-bar) (k in {1, 2, 3}), coupling to K-hat = (Spin(4) × SU(2)⁴)/<(-1; -1, -1, -1, +1)> with triple twist w₂(P_A) = w₂(P_B) = w₂(P_C) = w₂(TX), w₂(P_D) = 0 keeps index zero, eliminates marked stabilizers, and gives bare CP²-bar moduli space (S²)³ with Euler count ±6. Connected-sum polynomiality and orientation-sign squaring establish all-pairs unmarked nondiffeomorphism and uniform bounds Y <= -4π√(8 - 2k) < 0 for m = 1 and all sufficiently large m, giving non-spin definite counterexamples to Rosenberg's conjecture (unconditionally for k = 2, 3, and in the small-perturbation chamber for k = 1).

## Contents

- `exotic_cp2_negative_yamabe_v4.pdf` — Preprint PDF (`v4`, 25 pages).
- `exotic_cp2_negative_yamabe_v4.tex` — LaTeX source (single file, compiles with `pdflatex`).
- `SHA256SUMS` — SHA-256 checksums for all tracked repository files.

The first version (`v1.02`) remains available at tag `v1.02`.

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_exotic-cp2-negative-yamabe/tree/v2.01/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000024&version=1 ). The one checked statement (a sharp finite test, up to signs, for a scalar model of the polynomial conditions in Theorem 6.3, with positive degree bound, nonzero rational seed, positive zero indices, and comparison pairs closed under common shifts, which extends Steps 1 and 2 of that proof) is proved unconditionally using only Lean's three standard axioms. Theorems 1.1–1.6, 4.2, 5.3, 6.3, and 6.4, Propositions 5.1, 5.2, 6.1, and 6.2, and Lemmas 2.1–2.3, 3.1, 3.2, 4.1, 6.6, and 6.7 are not formalized as stated.

The Lean folder also holds a library of supporting statements outside this check, listed in `lean/CLAIM_MAP.tsv` at tag `v2.01`.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 02:57:14 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981266** (`2026-12-23 03:27:48 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
