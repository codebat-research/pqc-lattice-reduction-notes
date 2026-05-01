# Lattice Reduction Attacks on LWE

A technical study notes repository covering lattice reduction algorithms (LLL, BKZ, sieving) and their application to attacking Module-LWE-based post-quantum schemes such as ML-DSA (FIPS 204) and ML-KEM (FIPS 203).

## Scope

This repository contains end-to-end notes covering:

- **Lattice fundamentals**: definition, basis equivalence under unimodular transformations, fundamental domain, determinant, successive minima, Minkowski's theorem.
- **LLL algorithm (1982)**: the three-step iteration (Gram-Schmidt, size reduction, swap), the Lovász condition, convergence proof via potential functions, polynomial-time complexity, approximation factor 2^((n-1)/2).
- **BKZ algorithm (1987)**: projected sublattice construction, β-dimensional SVP oracle, Hermite factor δ as a function of β, BKZ-2.0 improvements (pruning, progressive BKZ).
- **SVP oracle implementations**: Kannan enumeration, cylindrical/extreme pruning, sieving (Nguyen-Vidick → GaussSieve → BDGL16/LDSieve).
- **LWE → Lattice reductions**: primal attack with Kannan's embedding, dual attack and BDD reformulation, hybrid attack (lattice + combinatorial).
- **NIST Core-SVP methodology**: how the 2^193 figure for ML-DSA-65 Level 3 is derived; quantum corrections via Grover-accelerated sieving.
- **MATZOV-style improvements**: 2022 reformulation of dual attacks as BDD problems with better cost accounting.

## Contents

| File | Description |
|---|---|
| `lattice-reduction-attacks-on-lwe.md` | Main technical note. Two parts: (A) Pedagogical exposition from intuition to attack paths; (B) Rigorous reconstructed version with full proofs and complexity analyses. |

## Why This Repository Exists

Almost every PQC product website states that its scheme provides "NIST Level 3 security, equivalent to 192-bit AES." Very few explain how that 192 figure is calculated, what assumptions it depends on, or what would change it.

The actual security claim is:

> Breaking ML-DSA-65 requires running BKZ with block size β ≈ 660. Under the Core-SVP cost model, this costs approximately 2^(0.292·β) ≈ 2^193 classical operations, or 2^(0.265·β) ≈ 2^176 with Grover-accelerated quantum sieving.

Each component of that statement — the 0.292 constant, the choice of β = 660, the Core-SVP simplification, the Grover speedup — is the result of decades of cryptanalytic research. The number can change. NIST publishes ML-DSA-87 specifically as a hedge against future BKZ improvements.

Anyone evaluating PQC products, advising on PQC migration, or defending PQC adoption to regulators should understand these mechanics. This repository attempts to provide a self-contained technical foundation.

## Reading Order

For readers new to the topic:
1. Part A, sections on lattice basics and LLL.
2. Part A, BKZ and the Hermite factor.
3. Part A, primal/dual/hybrid attacks and Core-SVP.

For readers seeking complete proofs and parameter calculations:
- Skip directly to Part B, sections 1–6.

For readers wanting the bottom line on ML-DSA-65 security:
- Part A: "NIST Core-SVP Methodology" section.
- Part B, section 6: complete bit-security calculation.

## Companion Repositories

- [`pqc-algebraic-attacks-notes`](https://github.com/codebat-research/pqc-algebraic-attacks-notes) — Why lattice schemes resist Gröbner basis attacks; historical context for NIST PQC selection.
- [`pqc-sieving-cryptanalysis-notes`](https://github.com/codebat-research/pqc-sieving-cryptanalysis-notes) — LDSieve/BDGL16 LSH analysis, MATZOV BDD reduction, quantum sieving estimates.

## References

The notes draw primarily on:

- Lenstra, Lenstra, Lovász (1982) — the original LLL paper.
- Schnorr (1987) — BKZ.
- Chen, Nguyen (2011) — BKZ 2.0.
- Albrecht, Player, Scott (2015) — concrete hardness of LWE; the basis of LWE Estimator.
- Becker, Ducas, Gama, Laarhoven (2016) — BDGL16 sieving.
- MATZOV (2022) — improved dual lattice attack.
- NIST FIPS 204 (2024) — ML-DSA standard.

Inline citations are provided in the main note.

## License

Content released under [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE).

## Maintainer

Raymond Chang — Codebat Technologies (codebat.ai). Issues, corrections, and pull requests are welcome.
