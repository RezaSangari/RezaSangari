# Reza Sangari Abiz

ML Engineer working in Scientific Machine Learning (SciML), Physics-Informed Neural Networks (PINNs), nonlinear PDEs, and hybrid metaheuristics. Python / PyTorch.

**MSc in Soft Computing & Artificial Intelligence** — Damghan University (2026).
**BSc in Computer Science** — Birjand University of Technology (2019–2023).

## Featured evidence

### [Hybrid MFO–BOA for Nonlinear PDEs](https://github.com/RezaSangari/MFO-BOA-PDE-Solver)

MSc thesis implementation combining Moth-Flame Optimization (MFO), Butterfly Optimization Algorithm (BOA), and B-spline collocation for nonlinear PDEs. Public, MIT-licensed, DOI-archived (10.5281/zenodo.21795703), with tests (`tests/`, 6 test files), passing CI, examples, and documented limitations. Repository layout: `src/`, `tests/`, `examples/`, `docs/`, `results/`, `figures/`, `thesis/`, `notebooks/`.

**Current public-code benchmark (honest status):** Burgers' equation, 10 runs per algorithm, equal budget (2,000 evaluations), same seeds, mean RMSE: MFO 0.582, BOA 0.608, Hybrid MFO–BOA 0.595. The hybrid is **not** the best method at this budget, and current code does **not** reproduce the thesis-reported error. Thesis figures should not be quoted as current-code performance. See the repository README for benchmark details and limitations.

## PINN Burgers' equation (comparators included)

Relative L2 error: PINN 5.67e-4 vs FDM 1.04e-4. The FDM baseline is more accurate and faster on this problem; no PINN superiority is claimed. No public repository for this experiment is currently available.

## Manuscripts and poster

- MFO-BOA manuscript: **submitted** (ID MMR-2607-1000), not published.
- Single-author manuscript formerly submitted to MedLife: in preparation/revision, not published and not currently submitted.
- Nanotechnology review: separate **conference poster** (NCWNN7), not a journal paper.

## Contact

- LinkedIn: https://www.linkedin.com/in/reza-sangari-abiz/
- Email: rezasangari@gmail.com
