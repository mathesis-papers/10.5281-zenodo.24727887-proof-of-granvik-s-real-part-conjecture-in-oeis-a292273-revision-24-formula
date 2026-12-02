# Proof of Granvik's real-part conjecture in OEIS A292273 (revision 24, FORMULA, 6 July 2024)

**Authors:** Haobo Ma, Wenlin Zhang

We prove Mats Granvik's conjecture in the FORMULA section of OEIS A292273, revision 24, dated 6 July 2024: the sequence that is zero at odd positive indices and -mu(n) at even indices equals Re(mu(n)i^n). The proof uses the four powers of i and the vanishing of the Möbius function on multiples of four. We also derive the adjacent parity and support formulas, prove a finite-trajectory identity for every map whose even branch halves and whose odd branch is even, and give the associated Dirichlet identities and support density. We correct the odd-prime-power formula and two reciprocal constants in the related entry A087003.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24727888](https://doi.org/10.5281/zenodo.24727888)
- Concept DOI: [https://doi.org/10.5281/zenodo.24727887](https://doi.org/10.5281/zenodo.24727887)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [granvik-2024-a292273-real-part](https://mathesis-omega-research.apps.chrono-ai.fun/papers/granvik-2024-a292273-real-part?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of Granvik's real-part conjecture in OEIS A292273 (revision 24, FORMULA, 6 July 2024). Mathesis, version 2. https://doi.org/10.5281/zenodo.24727888

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |
| Proposition (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |
| Corollary (s7) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/3bedf2870aacc6e7f17353444aadaa49fb73157c/D5/S3/Arith/Mobius/GranvikMobiusRealPart.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
