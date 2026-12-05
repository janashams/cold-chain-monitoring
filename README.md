# Cold-Chain Monitoring — Swarm Intelligence Final Project (Team S2–02)

Multi-objective placement of **six monitoring gateways** in a simulated cold-storage environment, optimized with **MOPSO**, **MOGWO**, and a **Random Search** baseline.

- **Team:** S2–02 — Jaslim (R1) · Jana (R2) · Hamza (R3)
- **Assigned seed:** `2610`
- **Stack:** Python 3 · NumPy / SciPy / Matplotlib (CPU only, no deep learning)
- **Objectives (all minimized):** worst-hour unmet demand · exposure risk · deployment effort

---

## Quick start

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Generate the project instance (seed 2610)
python src/generate_data.py          # writes instance.npz

# 3. Run all experiments (3 methods × 5 seeds = 15 runs)
python src/run_experiments.py        # writes results/runs.csv + figures/

# 4. Rastrigin sanity check
python src/rastrigin_check.py
```

> Replace the commands above with your actual entry points. The README **must** document the exact command required to run the project (submission requirement).

## Suggested repository structure

```
.
├── README.md                 # this file
├── requirements.txt          # pinned Python packages
├── instance.npz              # generated data (seed 2610)
├── src/
│   ├── generate_data.py      # R1 — data generator + instance.npz
│   ├── objectives.py         # R1 — f1, f2, f3
│   ├── constraints.py        # R2 — feasibility / violation V
│   ├── pareto.py             # R2 — dominance, crowding distance, archive
│   ├── mopso.py              # R1 — MOPSO update
│   ├── mogwo.py              # R2 — MOGWO wolf update
│   ├── random_search.py      # R3 — baseline
│   ├── rastrigin_check.py    # R3 — single-objective PSO sanity check
│   └── run_experiments.py    # R3 — protocol, metrics, plots
├── results/
│   └── runs.csv              # method, seed, evals, f1/f2/f3, HV, feasible fraction, seconds
├── figures/                  # all required visual evidence (Section 9)
└── report/
    └── report.pdf            # final report (≤ 5 pages)
```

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
