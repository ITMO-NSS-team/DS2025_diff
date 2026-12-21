# Differentiation Methods as a Systematic Uncertainty Source in Equation Discovery

Code, configurations, verification tests, and per-run benchmark records accompanying the revised manuscript (**v2**):

> **M.D. Khilchuk, I.O. Markov, and A. Hvatov**, *"Differentiation methods as a systematic uncertainty source in equation discovery"*, submitted to *Journal of Inverse and Ill-Posed Problems (JIIP)*.

---

## Repository Structure

* `revision_v2/` — **Revised benchmark suite (JIIP revision, v2):**
  * `notebooks/` — Self-contained, runnable Google Colab / Jupyter notebooks reproducing every controlled synthetic, geophysical (`pyqg`), and verification experiment.
  * `results/stage2_synthetic/` — Controlled synthetic ODE/PDE benchmark configuration (`stage2_config.json`), Type-II ANOVA summaries, and full per-run CSV records (`SINDy`, `E-SINDy`, `WSINDy`, `EPDE`).
  * `results/pyqg/` — Coarse-grained two-layer quasi-geostrophic (`pyqg`, $256\times 256 \to 64\times 64$) derivative errors, baselines, withheld-trajectory evaluation, 20-day autonomous RK4 rollouts, EPDE branch classification, Type-II ANOVA, and per-run CSVs.
  * `results/verification_kdv2/` — Analytical unit tests for all differentiators (including Chebyshev vs. `scipy.signal.savgol_filter`), periodic/non-periodic grid-convergence study ($N \in \{64,128,256,512,1024\}$), KdV conditioning audit, and exact Hirota two-soliton KdV control benchmark.
  * `figures/` — Vector PDF figures included in the revised manuscript.
* `v1` *(git tag `v1.0-initial-submission` / legacy files)* — Original scripts preserved for provenance of the initial submission.

---

## Paper-to-Artifact Map (Revised Manuscript v2)

| Manuscript Section / Item | Notebook (`revision_v2/notebooks/`) | Primary Data Files (`revision_v2/results/`) |
|---|---|---|
| **Sec. 4 & App. A.5** — Unit tests & grid convergence (Tables 7–8, Fig. 6) | `04_verification_and_kdv_twosoliton.ipynb` | `verification_kdv2/unit_tests_differentiators.csv`, `unit_test_all6_expcos.csv`, `grid_convergence_periodic.csv`, `grid_convergence_nonperiodic.csv`, `grid_convergence_orders.csv` |
| **Sec. 5.6 & App. B** — Controlled Stage 2 synthetic ODE/PDE benchmark & Type-II ANOVA (Tables 1–2, 9–10; Figs. 1, 5, 7–8) | `02_synthetic_benchmark_and_anova.ipynb`, `02b_epde_clean_benchmark.ipynb` | `stage2_synthetic/stage2_config.json`, `per_run_sindy.csv`, `per_run_esindy.csv`, `per_run_wsindy.csv`, `per_run_epde_clean.csv`, `anova.csv` |
| **Sec. 5.6 & App. B.1** — KdV conditioning audit & Hirota two-soliton KdV control (Table 11, Fig. 9) | `04_verification_and_kdv_twosoliton.ipynb` | `verification_kdv2/kdv_conditioning_audit.csv`, `kdv2_summary.csv`, `kdv2_anova.csv`, `kdv2_esindy_vs_diff.csv`, `kdv2_per_run_sindy.csv`, `kdv2_per_run_esindy.csv`, `kdv2_per_run_wsindy.csv` |
| **Sec. 5.7** — Coarse-grained two-layer `pyqg` benchmark, withheld trajectories, 20-day rollouts & Type-II ANOVA (Tables 3–6, Figs. 2–4) | `03_pyqg_case_rework.ipynb`, `03_pyqg_postprocess.ipynb` | `pyqg/pyqg_v8_baselines.csv`, `pyqg_v8_deriv_errors.csv`, `pyqg_v8_per_run_sindy.csv`, `pyqg_v8_per_run_esindy.csv`, `pyqg_v8_per_run_wsindy.csv`, `pyqg_v8_per_run_epde_full_eval.csv`, `pyqg_v8_epde_branch_overview.csv`, `pyqg_v8_epde_branch_summary.csv`, `pyqg_v8_anova_full_eval.csv` |

---

## Reproducibility & Experimental Controls

* **Environment:** Python 3.10+. Install core dependencies via:
  ```bash
  pip install -r requirements.txt
  ```
* **Fixed random seeds & crossed design:**
  * Synthetic benchmarks: 10 independent heteroscedastic noise realizations crossed with 10 bagging seeds (50 bootstrap subsamples each) for `E-SINDy`, and $3 \times 3$ (noise $\times$ optimizer seed) for `EPDE` with BIC-knee selection (1 equation per run).
  * `pyqg` DNS trajectories: 450-day spin-up on $256\times 256$ coarse-grained to $64\times 64$ (Ross et al. Operator 1); training trajectory `seed=101` (15 days), independent withheld test trajectories `seed=202` and `seed=303` (20 days each).
  * Interior cropping held fixed across all differentiators: 12 points/side (1D), 10 points/side (2D), 9 points/side (3D `pyqg`).
* **Differentiators benchmarked:** `Oracle` (exact analytic / spectral reference), `Gradient`, `Gaussian_FD` / `Adaptive`, `Polynomial` (local Chebyshev/Savitzky–Golay), `Spectral` (FFT), `Inverse` (Tikhonov-regularized Volterra integral operator), `Total_var` (TVR), plus Galerkin weak-form `WSINDy`.
