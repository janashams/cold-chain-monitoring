> ## ✅ Final implementation (Team S2–02)
> This `main` branch is the **final, complete version** of the project: one notebook, `cold_chain_main.ipynb`, with all roles (R1 Jaslim · R2 Jana · R3 Hamza), every cell explained, results, decision analysis and conclusion.
> Earlier versions are kept for reference on the [`old-versions`](https://github.com/janashams/cold-chain-monitoring/tree/old-versions) branch.

# Cold-Chain Monitoring — Swarm Intelligence Final Project (Team S2–02)

Multi-objective placement of **six monitoring gateways** in a simulated cold-storage environment, optimized with **MOPSO**, **MOGWO**, and a **Random Search** baseline.

- **Team:** S2–02 — Jaslim (R1) · Jana (R2) · Hamza (R3)
- **Assigned seed:** `2610`
- **Stack:** Python 3 · NumPy / SciPy / Matplotlib (CPU only, no deep learning)
- **Objectives (all minimized):** worst-hour unmet demand · exposure risk · deployment effort

---

## Quick start — the main project file is a notebook

The whole project lives in **`cold_chain_main.ipynb`** (no separate `.py` scripts). It regenerates `instance.npz`, runs every algorithm, validates the results and writes `results/` and `figures/`.

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace cold_chain_main.ipynb
```

Or open it in Jupyter / VS Code and choose **Restart & Run All** (about 30 s on a laptop).

## Repository structure

```
.
├── README.md                    # this file
├── requirements.txt             # numpy, scipy, matplotlib, jupyter
├── cold_chain_main.ipynb        # MAIN WORK: all roles, run top to bottom
├── instance.npz                 # generated data (seed 2610), written by the notebook
├── results/
│   ├── mopso_seed_{0..4}.npz    # final archive + full 3000-evaluation history per run
│   ├── mogwo_seed_{0..4}.npz    # same format as MOPSO
│   ├── random_seed_{0..4}.npz   # Random Search baseline, same format
│   ├── runs.csv                 # run-level CSV: method, seed, evaluations, f1/f2/f3, HV, feasible fraction, seconds
│   └── r1_r2_run_summary.csv    # archive size, feasible fraction, runtime, best f1/f2/f3
└── figures/
    ├── risk_and_nodes.png       # demand points over the 40×40 risk raster
    ├── hourly_demand.png        # demand over 24 hours (heatmap + total-demand curve)
    ├── objective_slice.png      # 2-D objective slice (f2)
    ├── objective_slices_all.png # f1/f2/f3 slices with infeasible areas and local-minima counts
    ├── worst_hour_vs_average.png# why the worst hour matters (S2-02 discussion point)
    ├── mogwo_a_schedule.png     # MOGWO a: 2 → 0 over 99 updates
    ├── r2_leader_selection.png  # crowding tournament favours isolated solutions
    ├── r2_integration_seed0_f1_f2.png
    ├── rastrigin_surface.png    # Rastrigin 3-D surface + PSO best
    ├── convergence_hv.png       # median best-so-far HV vs evaluations (3 methods)
    ├── pareto_f1_f2.png / pareto_f1_f3.png / pareto_f2_f3.png
    └── selected_gateway_layout.png # chosen layout, objective values, feasibility, stress effect
```

## Notebook layout and progress by role

| Part | Owner | Content | Status |
|---|---|---|---|
| Intro | — | Project introduction: problem, data modalities, formulation, methods, protocol | ✅ Done |
| 0 | — | Setup, constants (30 agents, 99 updates, 5 seeds, cap 100, V ≤ 1e-9) | ✅ Done |
| 1 | **Jaslim (R1)** | Data generator (seed 2610), objectives f1/f2/f3, data and landscape plots | ✅ Done and verified |
| 2 | **Jana (R2)** | Violation `V`, feasibility, dominance, feasibility-first comparison, crowding distance, shared archive, leader tournaments, unit tests | ✅ Done |
| 3 | **Jaslim (R1)** | MOPSO, now using the shared R2 archive | ✅ Done |
| 4 | **Jana (R2)** | MOGWO | ✅ Done |
| 5 | R1 + R2 | 5 seeds × {MOPSO, MOGWO}, archive validation, run summary, constraint-change demo | ✅ Done |
| 6 | **Hamza (R3)** | Random Search, Rastrigin, HV, convergence/Pareto plots, decision rule, stress test, interpretation | ✅ Done |
| End | Team | Conclusion | ✅ Done |

### R1 — Jaslim: data, objectives and MOPSO (verified)
- Checked line by line against the official assignment PDF: the generator, f1, f2, f3, the constraints and the MOPSO equations all match.
- Added a landscape-validation figure (f1/f2/f3 slices, local-minima counts) and a 24-hour total-demand curve.
- Her standalone code was rerun from scratch and reproduces the same `instance.npz` and the same five MOPSO archives. Her own validation tests all pass.
- **f1** is the worst hour of the demand-weighted unmet fraction. Coverage of a demand point is `exp(-d²/(2·0.12²))`, where `d` is the distance to the nearest gateway. **f2** is the mean bilinearly interpolated risk at the 6 gateways. **f3** is the mean depot distance divided by √2.
- MOPSO uses w = 0.7, c1 = c2 = 1.5, zero initial velocity and velocity clipping to ±0.2. Personal bests are feasibility-first, and each particle picks its leader by crowding tournament. Each run makes exactly 3000 evaluations.
- After integration, MOPSO runs on the shared R2 archive. Its archives match her original results to within 1e-16.

### R2 — Jana: constraints, Pareto utilities, archive and MOGWO
- **Violation:** `V = bounds + Σ max(0, 0.08 − ‖pₖ−pₗ‖) + Σ max(0, 0.09 − ‖pₖ−c_z‖)`. A solution is feasible when `V ≤ 1e-9`. `violation_parts()` shows each term separately.
- **Feasibility-first `compare()`:** a feasible solution beats an infeasible one. Between two infeasible solutions, the lower V wins. Between two feasible solutions, Pareto dominance decides.
- **Crowding distance:** boundary solutions get ∞, so the objective extremes are never pruned.
- **`Archive` (capacity 100):**
  - Accepts only feasible solutions.
  - Rejects duplicate objective vectors and dominated candidates, and removes members the new solution dominates.
  - Above 100 members, it prunes the most crowded solution.
  - `leader()` runs a binary crowding tournament (used by MOPSO). `leaders(k)` returns k distinct tournament winners (α, β, δ for MOGWO).
- **MOGWO:** 30 wolves start from the same positions as MOPSO for each seed. For every wolf, α, β and δ are chosen by tournament: distinct when the archive has at least 3 members, with replacement if it has fewer, and the least-violation candidate if it is empty. Each leader gives an estimate `X_L = L − A·|C·L − x|` with `A = 2a·r1 − a` and `C = 2·r2`. The new position is the clipped average of the three estimates. `a = 2 − 2k/98` falls from 2 to 0 over the 99 updates.
- **Validation (all 10 runs pass):**
  - exactly 3000 evaluations per run;
  - archives are feasible, non-dominated, without duplicates, and their stored objectives match a fresh evaluation;
  - MOPSO and MOGWO start from identical positions.

| Method | Median archive size (IQR) | Median feasible fraction | Runtime per run |
|---|---|---|---|
| MOPSO | 85 (83–94) | 0.413 | ≈ 0.34 s |
| MOGWO | 82 (78–83) | 0.460 | ≈ 0.70 s |

### R3 — Hamza: experiments and decision analysis
- **Random Search:** 3,000 uniform candidates per seed (0–4), inserted into the same shared `Archive`.
- **Rastrigin sanity check:** PSO with 30 particles and 1,500 evaluations reached a best value of **0.0026** at about (0, 0), against a known minimum of 0. The 3-D surface is plotted.
- **Hypervolume:** reference point [1.1, 1.1, 1.1] on the capped final archives. The HV function was checked against an independent Monte Carlo estimate and agrees to within 0.0002.
- **Convergence:** median best-so-far HV at 300, 600, …, 3,000 evaluations. Pairwise Pareto plots for f1/f2, f1/f3 and f2/f3. Everything is saved in `results/runs.csv`.

| Method | Median HV (IQR) | Median archive | Median feasible fraction | Runtime per run |
|---|---|---|---|---|
| **MOGWO** | **0.572** (0.549–0.581) | 82 | 0.460 | ≈ 0.71 s |
| MOPSO | 0.559 (0.536–0.560) | 85 | 0.413 | ≈ 0.34 s |
| Random | 0.525 (0.521–0.543) | 58 | 0.544 | ≈ 0.26 s |

- **Comparison:**
  - MOGWO has the best median HV and stays ahead of MOPSO along the whole median convergence curve.
  - Both swarm methods beat Random Search in 4 of 5 seeds, and Random Search stalls after about 1,500 evaluations.
  - The IQRs overlap, so MOGWO is better on median, not in every seed.
- **Decision:** the risk cap f2 ≤ 0.35 applied to all 15 combined archives leaves 643 of 1,138 solutions. The rule picks the **MOPSO seed 4** layout: f1 = 0.4263, f2 = 0.3446, f3 = 0.2126, and it is feasible (V = 0).
- **Stress test:** with `D[8:12, 0:10] × 1.5`:
  - The chosen layout's f1 rises only to **0.4289**, and its worst hour moves from 7 to 8.
  - **The same layout is still chosen.**
  - The runner-up ranking changes: Random seed 4 moves up to 2nd, and MOGWO seed 3 drops to 3rd.
  - The winner's margin over the new runner-up is only 0.025, so a stronger demand peak could change the decision.

### Still to do as a team
- [x] Notebook with all parts, introduction, interpretation and conclusion (`cold_chain_main.ipynb`)
- [x] requirements.txt · instance.npz · run-level CSV (`results/runs.csv`) · all required figures
- [ ] Final report (≤ 5 pages)
- [ ] Individual contribution summaries (≤ 150 words each: Jaslim, Jana, Hamza)

---

## 1. Understanding the project

A cold-chain system stores or transports products that must remain within controlled temperature conditions, such as food and medicines. In this project, six monitoring gateways must be positioned in a normalized two-dimensional environment representing storage zones.

The team must find gateway positions that provide good service to changing monitoring demand, avoid high-risk locations, and reduce the effort needed to deploy the gateways. These goals can **conflict**: improving coverage may increase risk or deployment distance. Therefore the project uses **multi-objective optimization** rather than combining everything into one weighted score.

Decision vector (coordinates of all six gateways):

```
v = (x₁, y₁, x₂, y₂, …, x₆, y₆)   — 12 values in total, each coordinate between 0 and 1
```

---

## 2. The three objectives

| # | Objective | What it measures | What we want |
|---|-----------|------------------|--------------|
| 1 | **Worst-hour unmet demand** | How much demand is not covered during the worst of the 24 hours, using the 30 demand points. | Minimize — lower means better service during the hardest hour. |
| 2 | **Exposure risk** | Average risk-map value at the six gateway positions. The risk map is 40 × 40 and values are interpolated at gateway coordinates. | Minimize — lower means safer locations. |
| 3 | **Deployment effort** | Average normalized distance of the six gateways from the depot at (0.5, 0.5). | Minimize — lower means less deployment distance. |

> **Important:** All three objectives are minimized. The first objective uses the **worst hour**, not average demand across the day. Do not replace the required formula with a different coverage or averaging method.

---

## 3. Data supplied by the assignment generator

| Data item | Required content |
|-----------|------------------|
| Monitoring locations | 30 spatial demand-point coordinates. |
| Hourly demand | 24-hour demand time series for the 30 points (24 × 30 matrix `D`). |
| Exposure-risk map | 40 × 40 raster `R`, with grid coordinate axis `g`. |
| Depot | Fixed at (0.5, 0.5). |
| Forbidden-zone centers | (0.25, 0.75) and (0.75, 0.25). |

Use the exact Python data generator in the assignment and replace `TEAM_SEED` with **2610**. Save the generated arrays in `instance.npz`. **Do not alter the generator formulas or use a different seed** for the project instance.

---

## 4. Placement constraints and Pareto archive

| Constraint | Required rule |
|------------|---------------|
| Coordinate bounds | Every x and y coordinate must be between 0 and 1. |
| Gateway separation | Every pair of gateways must be at least **0.08** apart. |
| Forbidden zones | Each gateway must be at least **0.09** away from each forbidden-zone center. |
| Feasibility threshold | A candidate is feasible when total violation **V ≤ 10⁻⁹**. |

The implementation must calculate the total constraint violation `V`. Feasible solutions outrank infeasible ones; when comparing infeasible candidates, prefer the lower violation. Only **feasible non-dominated** solutions are stored in the external archive.

A solution **dominates** another if it is no worse in all three objectives and strictly better in at least one. The archive stores non-dominated solutions and removes duplicate objective vectors. Its **maximum capacity is 100**. When it is too large, prune solutions with the smallest **crowding distance** while preserving objective extremes.

---

## 5. Algorithms to implement

### A. MOPSO — Multi-Objective Particle Swarm Optimization
Each particle represents one candidate 12-dimensional gateway arrangement. Particles update their velocities and positions using their own best-known position and a leader selected from the archive.

| Parameter | Required value |
|-----------|----------------|
| Particles | 30 |
| Inertia weight `w` | 0.7 |
| Learning factors `c₁`, `c₂` | 1.5 each |
| Initial velocity | All zeros |
| Velocity clipping | Between −0.2 and 0.2 |
| Leader selection | Crowding-distance tournament: choose 2 random archive candidates. |

### B. MOGWO — Multi-Objective Grey Wolf Optimizer
Imitates grey-wolf hunting behavior. Uses three archive leaders (**alpha, beta, delta**) to guide each wolf's position update. Select the three leaders using crowding-distance tournaments. The parameter `a` decreases linearly from **2 to 0 over 99 updates**. The three leader-based position estimates are **averaged** to produce the new position.

### C. Random Search baseline
Generates candidate gateway positions uniformly and evaluates them without learning from previous candidates. Must evaluate **3,000 candidates per run**. Provides a baseline for judging whether the swarm algorithms add value.

> All methods use an archive capacity of 100 and must follow the same feasibility-first and Pareto rules.

---

## 6. Experimental protocol

Run each of the three methods **five times**, using run seeds 0, 1, 2, 3, 4 → **15 runs** total.

| Method | Evaluation budget per run | Runs |
|--------|---------------------------|------|
| MOPSO | 30 initial + 99 × 30 updates = 3,000 | 5 |
| MOGWO | 30 initial + 99 × 30 updates = 3,000 | 5 |
| Random Search | 3,000 candidates | 5 |

For each run seed, MOPSO and MOGWO must start from **identical initial positions**. Count every evaluated candidate, including infeasible ones. For both swarm methods, 30 initial + 99 updates of 30 must total exactly 3,000 evaluations.

---

## 7. Metrics to report

| Metric | Meaning | Interpretation |
|--------|---------|----------------|
| Final feasible archive size | Number of feasible non-dominated solutions in the final archive. | Shows how many trade-off solutions were retained. |
| Hypervolume (HV) | Pareto quality measure using reference point **[1.1, 1.1, 1.1]**. | Higher is better. |
| Feasible-evaluation fraction | Fraction of all evaluated candidates that are feasible. | Higher means more evaluations satisfied constraints. |
| Wall-clock runtime | Elapsed time for a run. | Lower means faster execution. |

Report the **median and interquartile range** across the five run seeds. Also plot median best-so-far hypervolume at checkpoints **300, 600, 900, …, 3,000** evaluations. Use capped final archives for final hypervolume.

---

## 8. Rastrigin sanity check

Before the cold-chain experiments, test the objective code and optimizer behavior on the 2-D Rastrigin function:

```
F(x, y) = 20 + x² + y² − 10 · [cos(2πx) + cos(2πy)]
```

Use x and y in [−5.12, 5.12], and run **single-objective PSO once** with 30 particles and **1,500 evaluations** (including initialization). The known global minimum is 0 at (0, 0). Report the best value; reaching exactly zero is not required.

---

## 9. Required visual evidence

| Figure | What it should show |
|--------|---------------------|
| Demand points + risk raster | Spatial demand locations over the 40 × 40 risk map. |
| Demand over 24 hours | How demand changes over the 24-hour period. |
| Rastrigin surface | Three-dimensional surface of the sanity-check function. |
| 2-D objective slice | A two-dimensional slice of the optimization landscape. |
| Pairwise Pareto plots | Three scatter plots: f₁/f₂, f₁/f₃, and f₂/f₃. |
| Convergence plot | Median best-so-far HV against evaluation checkpoints. |
| Selected gateway positions | Six positions and forbidden zones, with actual objective values and feasibility checks. |

---

## 10. Final decision and stress test

After building the feasible Pareto archive, apply the decision rule:

1. Keep feasible archived solutions with **f₂ ≤ 0.35**.
2. Among those, select the solution with the **smallest f₁**.
3. If there is a tie in f₁, choose the one with the **smaller f₃**.

If no archived solution meets the risk cap, report that none qualifies and select the solution with the **minimum f₂** instead.

**Stress test:** multiply `D[8:12, 0:10]` by **1.5**. Keep gateway coordinates unchanged and recompute the original archive's f₁ values. Compare the original and stressed decisions and explain the trade-off.

---

## 11. Official team role division

| Member / role | Responsibilities | Main outputs |
|---------------|------------------|--------------|
| **Jaslim** — R1 · Data, formulation & MOPSO | Generate the assigned data; create multimodal visualizations; implement objective functions and the MOPSO update. | Data generator; `instance.npz`; objective functions; MOPSO code; data/landscape plots. |
| **Jana** — R2 · MOGWO & shared utilities | Implement wolf update; feasibility checks; dominance; crowding distance; shared archive. Coordinate archive interface with R1 and R3. | MOGWO code; constraint functions; Pareto utilities; archive. |
| **Hamza** — R3 · Experiments & decision analysis | Implement random search and Rastrigin test; run experiments; calculate metrics; create plots; perform decision and stress analysis. | Experiment runner; CSV; metrics; convergence/Pareto plots; decision and stress-test results. |

> Official S2–02 assignment: R1 is Jaslim, R2 is Jana, R3 is Hamza.

---

## 12. Recommended order of work

| Order | Work | Dependency / handoff |
|-------|------|----------------------|
| 1 | Jaslim generates the data and implements the objective functions. | Share `instance.npz` and the objective-function interface. |
| 2 | Jana implements feasibility, Pareto utilities, and the shared archive. | Agree on function names and data formats with Jaslim and Hamza. |
| 3 | Jaslim and Jana integrate MOPSO and MOGWO with the shared archive. | Test feasibility and archive behavior before full experiments. |
| 4 | Hamza integrates Random Search, Rastrigin, and the experiment runner. | Run all methods with the same required budgets and seeds. |
| 5 | All members review figures, results, report, and README. | Each student writes their own contribution summary. |

---

## 13. Submission checklist

- [ ] Notebook or scripts — Python implementation for data, objectives, constraints, algorithms, and experiments
- [ ] `requirements.txt` — required Python packages
- [ ] `instance.npz` — generated data saved using assigned seed 2610
- [ ] Run-level CSV — method, seed, evaluations, archive f₁/f₂/f₃, HV, feasible fraction, seconds
- [ ] Figures — all visual evidence listed in Section 9
- [ ] Final report — maximum 5 pages
- [ ] README — exact command required to run the project
- [ ] Individual contribution summaries — one per student, max 150 words each

---

## 14. Individual discussion preparation

Each student has the same **five-minute individual discussion**: 2 minutes to explain an equation or algorithm, 2 minutes to make a small live change and interpret the result, and 1 minute to explain their own contribution. Questions may come from any project module, so every member should understand the whole project.

| Student | Suggested preparation |
|---------|------------------------|
| **Jaslim (R1)** | Explain an objective equation or MOPSO particle update; demonstrate one objective evaluation or particle update. |
| **Jana (R2)** | Explain leader selection, feasibility, dominance, crowding distance, or archive; demonstrate leader selection or a constraint change. |
| **Hamza (R3)** | Explain an experiment metric or decision analysis; demonstrate a changed risk cap or demand scenario. |

---

## 15. Key points to remember

- Six gateways and a 12-dimensional decision vector.
- Minimize **all three** objectives: worst-hour unmet demand, exposure risk, deployment effort.
- Use the **exact data generator** with team seed **2610**.
- Enforce every constraint and store only **feasible non-dominated** solutions.
- Compare **MOPSO, MOGWO, and Random Search** fairly over five run seeds and 3,000 evaluations per run.
- Apply the **risk-cap decision rule** and the specified **stress test**.
- All team members must understand the full project and their own contribution.

---

*Source basis: Swarm Intelligence Final Project – Multimodal, Multi-Objective, Fall 2026–2027 (common requirements pp. 1–6, marking rubric p. 7, S2–02 assignment p. 13, cold-chain scenario pp. 14–15).*
