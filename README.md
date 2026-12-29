# A Worked Control for Tier C1: One Positive and Four Negative Controls for Lattice Monte Carlo Codes

Supplement S1 to *Testing "A Chebyshev Sum over Odd Prime Powers": A Ready-to-Run Benchmark Protocol for Monte Carlo and Quantum Simulation Codes*. A practitioner's guide: it shows that the benchmark can fail, and how a tester checks that their own code catches the same faults.

**Roger Cooperman** (ORCID https://orcid.org/0009-0009-5011-2135) · **A.E. Petrunina V.V.** (ORCID https://orcid.org/0009-0002-4595-736X), XISOSIS Validation Protocol, Vienna, 29 December 2026

- GitHub: https://github.com/teknoquants/A-Worked-Control-for-Tier-C1
- DOI: https://doi.org/10.5281/zenodo.25755743
- alphaXiv: https://www.alphaxiv.org/abs/2612.lattice-monte-carlo-control-benchmark
- License: MIT

Reference control run of 29 Dec 2026 (`results/`): positive control PASS (z = 0.31); N1 wrong coupling, N2 broken acceptance, N3 frozen boundary and N4 reused seeds all FAIL for their designed reasons, N1 and N2 at their exactly predicted wrong values.

## Quick start

```bash
pip install numpy scipy
python3 bouquet_benchmarks.py reference --tier C1 --s 2 --x 30 --L 2 > ref.json
python3 bouquet_benchmarks.py demo-z2 --sweeps 20000          # reference Metropolis run
python3 bouquet_benchmarks.py score ref.json measurements.csv  # z-scores, PASS/FAIL
python3 bouquet_benchmarks.py score-dist ref.json samples.txt --thin 10
```

Before testing your own code, run the worked control (Supplement S1, `control_supplement.pdf`): one positive and four negative controls with exactly predicted outcomes.

```bash
python3 bouquet_benchmarks.py predict --s 2 --x 30 --L 2 > predictions.json
python3 bouquet_benchmarks.py control --s 2 --x 30 --L 2 --sweeps 20000 --replicas 10   # about 4 minutes
python3 bouquet_benchmarks.py score-replicas my_replicas.csv --target 26.9611283004
```

Replace the demo with your own code: follow the tier's setup in `protocol.pdf`, then write `name,value,error` rows to a CSV file, using the observable names from `ref.json`.

## Tiers

| Tier | Tests | Exact targets |
|---|---|---|
| A | Arithmetic pipeline | ψ(x), Ḡ_s(x), vortex defect, prime-zeta constants |
| B | Samplers, error bars, rare events | Mean, variance and full distribution of G_U(x) |
| C1 | Gauge-field Monte Carlo (2D Z₂) | Same as B, realised exactly by a lattice gauge theory |
| C2 | SU(2) heat bath (2D) | Winding expectations from Bessel-function ratios |
| D | Eigensolvers, quantum hardware | Flip-averaged spectral moments, hub return amplitude |

## Files

- `protocol.pdf` / `protocol.tex`: the protocol white paper
- `control_supplement.pdf` / `control_supplement.tex`: Supplement S1, a worked positive and negative control for tier C1
- `results/`: the reference control run of 29 Dec 2026 (per-replica CSV, summary, predictions, `ref.json`, run identifiers). Positive control PASS; N1–N4 all FAIL for their designed reasons
- `bouquet_benchmarks.py`: reference generator, scorers, demo simulation and control runs (numpy, scipy)
- `CITATION.cff`, `LICENSE` (MIT)

## Related papers

- *Testing "A Chebyshev Sum over Odd Prime Powers": A Ready-to-Run Benchmark Protocol for Monte Carlo and Quantum Simulation Codes* (the protocol, included here as `protocol.pdf`), DOI 10.5281/zenodo.25692430 (https://github.com/teknoquants/Testing-A-Chebyshev-Sum-over-Odd-Prime-Powerses; alphaXiv: https://www.alphaxiv.org/abs/2612.chebyshev-prime-powers-simulation-benchmarks)
- *From Quantum Mechanics to Prime Counting: SU(2) Wilson Loops and the Riemann Hypothesis*, DOI 10.5281/zenodo.25175854
- *A Chebyshev Sum over Odd Prime Powers: The Sharp Constant Σ_p log p/pˢ and the Linear Independence of 1/log p*, DOI 10.5281/zenodo.25682803 (https://github.com/teknoquants/-log-p; alphaXiv: https://www.alphaxiv.org/abs/2612.chebyshev-prime-powers-sharp-constant)

## License

MIT License, Copyright (c) 2026 Roger Cooperman and A.E. Petrunina V.V. It covers every file in this repository: the supplement and protocol (PDF and LaTeX source), `bouquet_benchmarks.py`, and the run data in `results/`. See `LICENSE`.
