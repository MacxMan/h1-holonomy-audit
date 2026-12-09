# The $H_1$-Holonomy Ladder and the Two-Track Discovery Engine

A zero-dependency, deterministically reproducible publication bundle organizing non-smooth, non-reciprocal, frustrated, and quantum-contextual systems onto a single cycle-holonomy ladder—paired with executable falsification boundaries.

## Repository Contents

- `main.tex` — Complete arXiv-ready LaTeX manuscript (`\author{macxman}`)
- `references.bib` — 39 verified peer-reviewed BibTeX citations
- `reproduce_all.mjs` — Standalone Node.js ESM verification suite and runnable `TwoTrackDiscoveryEngine` (zero npm packages, runs in <8 s on Node ≥ 18)
- `results.json` — Exact machine-generated numerical receipt synced to every table and claim in `main.tex`
- `figures/` — Pre-rendered vector `.pdf` figures for `pdflatex`, source `.svg` vectors, and `.png` previews

## One-Command Reproduction

```bash
node reproduce_all.mjs
```

Runs deterministically in under 8 seconds with zero external dependencies, verifying:

1. **Runnable Two-Track Discovery Engine Triage:** Negative controls (`CTRL-CRANK` and `CTRL-BLOAT`) rejected; all five holonomy modules promoted with compiled `FALSIFIED_BOUNDARY` audits.
2. **Rung 0 (Geometric Folding & Statically Determinate Nets):** Degree-4 origami spinodal snapback (`174.88°`, `1e-16` 3D closure), 2D Maslov Monge–Ampère stratification (`99.89%` Gaussian curvature concentrated at 0D vertices, exact Maxwell diamond area `12.0000`), and 3D spherical Gauss–Bonnet (`1.78e-15`).
3. **2D Force-Web Avalanches & Non-Strawman Baselines:** Finite-size scaling (`L = 16, 24, 32, 48`) with `133.4×` Adaptive LOD cell-visit reduction relative to a full-grid scan, continuous non-reciprocal vortex-curl sweep (`γ = 0.00 → 0.60`), and head-to-head comparison against 5 real baselines (`7×7` local patch, 6-hop Neumann graph propagators, oracle-tuned static percolation) yielding `3.1×–4.4×` lower unexplained variance (`r = 0.978`, `AUC = 0.984` symmetric; `r = 0.956`, `AUC = 0.975` under curl via single-pass directed pincer approximation).
4. **Off-Lattice 2D DEM Granular Shear (`FALSIFIED_BOUNDARY`):** Bidisperse soft-disk athermal quasistatic shear (`N = 64`, `φ = 0.90`, FIRE minimization) showing unsigned contact clusters (`AUC = 0.524`) and static force-chain backbones (`AUC = 0.465`) break off-lattice due to signed Eshelby quadrupolar unloading (`65.2%` of grains unload), whereas the exact pre-stressed `2N × 2N` Hessian soft mode `λ_min(H)` survives (`AUC = 0.729`, outperforming global Cauchy stress at `0.672`).
5. **Rung 1 & Bridges:** Exact Schnakenberg cycle pairing (`8.88e-16`), structured coarse-graining anomaly (`+0.222123`), discrete-time TUR violation (`Q = 0.3178 < 2`), BBP phase transition (`θ_c = 0.7071`), Physarum genesis of creases (`β_1 = 0`) and cycles (`β_1 = 1`), and exact `2^14`-word crypticity.
6. **Rung 2 (Frustration & Shattering):** Exact `p`-adic ultrametricity (`100.00%` max-isosceles), 12-realization quenched `2^16` SK spin glass vs. Mattis magnet, and exact `2^16` random 3-SAT shattering (`88.0%` shattered while `100%` SAT at `α = 3.2`).
7. **Rungs 3–4 (Quantum Phase & Contextuality):** `U(1)` Berry phase (`-Ω/2`), Golden Mean `q`-machine compression (`-40.10%` below classical `C_μ` vs. `0.00%` on zero-crypticity Even process), CHSH Bell gluing obstruction (`2.8284` vs. `2.0000`), decoherence wall (`p_crit = 0.2929`), and `SU(2)` non-Abelian commutator (`√2`).

## Figures

![Figure 1: The H1-Holonomy Ladder](figures/fig1_holonomy_ladder.png)

![Figure 2: 2D Pincer Force-Web, Non-Reciprocal Curl Sweep, and Off-Lattice DEM Audit](figures/fig2_2d_pincer_curl_scaling.png)

![Figure 3: Random 3-SAT Shattering, Quantum Compression, and BBP Phase Transition](figures/fig3_shattering_quantum_bbp.png)

## Building the PDF

Vector `.pdf` figures are already pre-rendered in `figures/`, so standard `pdflatex` builds directly from the repository root:

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```
