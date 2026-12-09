# The H1-Holonomy Ladder and the Two-Track Discovery Engine

A zero-dependency, deterministically reproducible publication bundle containing:

- `main.tex` — Complete arXiv-ready LaTeX manuscript
- `references.bib` — Verified authentic BibTeX bibliography
- `reproduce_all.mjs` — Standalone Node.js ESM verification suite and runnable `TwoTrackDiscoveryEngine`
- `results.json` — Exact machine-generated numerical receipt matching every table and claim in `main.tex`
- `figures/` — Data-driven publication vector SVG figures (`fig1_holonomy_ladder.svg`, `fig2_2d_pincer_curl_scaling.svg`, `fig3_shattering_quantum_bbp.svg`)

## One-Command Reproduction

```bash
node paper/reproduce_all.mjs
```

Runs in under 8 seconds with zero external npm packages, verifying:
1. Runnable Two-Track Discovery Engine triage (negative controls `CTRL-CRANK` and `CTRL-BLOAT` rejected; all five holonomy modules promoted with compiled `FALSIFIED_BOUNDARY` audits).
2. Rung 0: Degree-4 origami spinodal snapback (`174.88 deg`, `1e-16` 3D closure), 2D Maslov Monge-Ampere stratification (`99.89%` Gaussian curvature at 0D vertices, exact Maxwell diamond area `12.0000`), and 3D spherical Gauss-Bonnet (`1.78e-15`).
3. Scaled 2D Benchmark & Non-Strawman Baselines: Finite-size scaling (`L = 16, 24, 32, 48`) showing `133.4x` Adaptive LOD speedup, continuous vortex-curl sweep (`gamma = 0.00 -> 0.60`), and head-to-head comparison against 5 real baselines (7x7 local patch, 6-hop Neumann graph propagators, oracle-tuned static percolation) showing `3.1x–4.4x` lower unexplained variance (`r = 0.978`, `AUC = 0.984` symmetric; `r = 0.956`, `AUC = 0.975` under curl).
4. Off-Lattice 2D Bidisperse Soft-Disk AQS DEM Granular Shear (`N = 64, phi = 0.90`, FIRE minimization): Explicit `FALSIFIED_BOUNDARY` proving unsigned contact clusters (`AUC = 0.524`) and static force-chain backbones (`AUC = 0.465`) crack off-lattice due to signed Eshelby quadrupolar unloading (`65.2%` of grains unload), whereas the exact mechanical stability factor `lambda_min(H)` of the `2N x 2N` Hessian survives (`AUC = 0.729`, beating global Cauchy stress `0.672`).
5. Rung 1 & Bridges: Exact Schnakenberg cycle pairing (`8.88e-16`), structured coarse-graining anomaly (`+0.222123`), discrete-time TUR violation (`Q = 0.3178 < 2`), BBP phase transition (`theta_c = 0.7071`), Physarum genesis of creases (`b1 = 0`) and cycles (`b1 = 1`), and exact `2^14`-word crypticity.
6. Rung 2: Exact `p`-adic ultrametricity (`100.00%` max-isosceles), 12-realization quenched `2^16` SK spin glass vs Mattis magnet, and exact `2^16` random 3-SAT shattering (`88.0%` shattered while `100%` SAT at `alpha = 3.2`).
7. Rungs 3–4: `U(1)` Berry phase (`-Omega/2`), Golden Mean `q`-machine compression (`-40.10%` below classical `C_mu` vs `0.00%` on zero-crypticity Even process), CHSH Bell gluing obstruction (`2.8284` vs `2.0000`), decoherence wall (`p_crit = 0.2929`), and `SU(2)` non-Abelian commutator (`sqrt(2)`).

## Building the PDF (Standard LaTeX + Inkscape/rsvg-convert)

Convert the SVG figures to PDF (or use `\usepackage{svg}` with `--shell-escape`), then run:

```bash
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```
