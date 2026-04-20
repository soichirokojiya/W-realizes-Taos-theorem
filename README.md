# W realizes Tao's Theorem 1

**An explicit finite unit-distance graph without bichromatic origin in 4-colorings**

Soichiro Kojiya, April 2026.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19658902.svg)](https://doi.org/10.5281/zenodo.19658902)

## Abstract

The Hadwiger–Nelson problem asks for the chromatic number $\chi(\mathbb{R}^2)$ of the unit-distance graph of the Euclidean plane. Tao and Polymath16 contributors proved that no 4-coloring of $\mathbb{R}^2$ can contain a bichromatic vertex, thereby establishing the measurable chromatic number $\chi_m(\mathbb{R}^2) \ge 5$. Their proof uses an abstract unit-distance graph argument anchored on the half-angle identity $\eta := \exp(i \arccos(5/6)/2)$. While candidate finite witnesses (e.g., Tao's $M_1$ on roughly 278 vertices) have been discussed informally on Polymath16, no such graph has been fully written out with a third-party-verifiable unsatisfiability proof in the published literature.

We show that de Grey's 301-vertex, 1230-edge graph $W$ — defined as a trimmed Minkowski sum of the 31-vertex Moser-based generator $V$ — provides such a realization. The SAT formula expressing "the origin of $W$ is 4-bichromatic" is unsatisfiable; we provide a DIMACS CNF instance (with SHA-256 hash) and a CaDiCaL-generated DRAT proof that is independently verified by `drat-trim`.

## Main results

1. **Realization (Theorem 4).** $W$ is a fully written, SAT-verified finite realization of Tao's theorem.
2. **Core extraction (Proposition 8, Observation 10).** A greedy unsat-core reduction yields ~374 edges on 124 vertices concentrated on the three orbit distances $(1, 1/\sqrt{3}, \sqrt{3})$ used in Tao's manual proof.
3. **Structural explanation of $V \to W$ (§4.1).** The local structure at the origin is invariant under $V \to W$; only the origin-centered orbits at distances $1/\sqrt{3}$ and $\sqrt{3}$ acquire multiplicities 18 and 30 from zero.
4. **5-coloring barriers (Theorems 12 and 13).** In $W$ and in $W+H$ (1441 vertices) the origin is 5-bichromatic. 1505 separate SAT calls verify that every vertex of $W$ attains each of the 5 colors under some proper 5-coloring.

## Reproducibility

All numerical claims are reproduced by a single master script `paper_verify.py` (runs in ~3 minutes on a commodity CPU core). Theorem 13 is verified by `review_fix1_W_full.py` (1505 SAT instances, ~10 seconds).

## Citation

```
Kojiya, Soichiro. (2026). W realizes Tao's Theorem 1: An explicit finite
unit-distance graph without bichromatic origin in 4-colorings (v1.0.0).
Zenodo. https://doi.org/10.5281/zenodo.19658902
```
