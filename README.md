# Reza Sangari Abiz

ML Engineer working in Scientific Machine Learning (SciML), Physics-Informed Neural Networks (PINNs), nonlinear PDEs, and hybrid metaheuristics. Python / PyTorch.

**MSc in Soft Computing & Artificial Intelligence** — Damghan University (2026).
**BSc in Computer Science** — Birjand University of Technology (2019–2023).

## Featured evidence

### [Hybrid MFO–BOA for Nonlinear PDEs](https://github.com/RezaSangari/MFO-BOA-PDE-Solver)

MSc thesis implementation combining Moth-Flame Optimization (MFO), Butterfly Optimization Algorithm (BOA), and B-spline collocation for nonlinear PDEs. Public, MIT-licensed, DOI-archived (version DOI 10.5281/zenodo.24222698; concept DOI 10.5281/zenodo.24222697), with 33 tests across six modules (`tests/`), passing CI, and documented limitations. Repository layout: `configs/`, `src/`, `results/`, `tests/`, `docs/`.

**Current public-code benchmark (honest status):** Burgers' equation, 10 runs per algorithm, equal budget (2,000 evaluations), same seeds, mean RMSE: MFO 0.582, BOA 0.608, Hybrid MFO–BOA 0.595. The hybrid is **not** the best method at this budget, and current code does **not** reproduce the thesis-reported error. Thesis figures should not be quoted as current-code performance. See the repository README for benchmark details and limitations.

## PINN Burgers' equation (comparators included)

Relative L2 error: PINN 5.67e-4 vs FDM 1.04e-4. The FDM baseline is more accurate and faster on this problem; no PINN superiority is claimed. No public repository for this experiment is currently available.

## Manuscripts and poster

- MFO-BOA manuscript: **submitted** (ID MMR-2607-1000), not published.
- Single-author PINN manuscript: in preparation, intended for the MedLife 2027 congress; not yet submitted and not published.
- Nanotechnology review: **conference poster presented** at NCWNN7 (Dec 2026), not a journal paper.

## Contact

- LinkedIn: https://www.linkedin.com/in/reza-sangari-abiz/
- Website: https://rezasangari.github.io/
- Email: reza.abiz80@gmail.com
