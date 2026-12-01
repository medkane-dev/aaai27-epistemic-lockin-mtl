# Multi-Task Consolidation as Epistemic Lock-In: Representational Attrition, Combinatorial Attrition, and the Exploration–Exploitation Pareto Frontier

**Status:** Private Research Repository (AAAI-27 Workshop Submission — Keep Private During Double-Blind Review)

## Overview
Shared multi-task AI architectures can sustain near-ceiling behavioral competence on routine operational tasks while silently eroding the latent representational capacity needed for future compositional discovery (**epistemic lock-in**). We derive a closed-form linear allocation threshold `λ* = α₂² / (α₁² + α₂²)`, evaluate a 10-seed nonlinear multi-task benchmark (`r = 16`, `q = 0`), and introduce unit-scaled **Orthogonal Subspace Regularization (`OSR-MTL`, `s = 1`)** to mitigate representational and combinatorial attrition.

## Key Quantitative Findings (`10` Matched-Budget Seeds, `r = 16`, `q = 0`)

| Method | Routine `R²` (`↑`) | Compositional Discovery `R²` (`↑`) | Latent Subspace Retention (`↑`) | Final `erank` (`↑`) | Gradient Conflict (`%`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Scalarization (`λ = 0.10`) | `0.923 ± 0.027` | `0.689 ± 0.060` | `0.341 ± 0.038` | `13.35 ± 0.56` | `75.4%` |
| Scalarization (`λ = 0.50`, `Y0`) | `0.986 ± 0.003` | `0.295 ± 0.124` | `0.258 ± 0.018` | `12.21 ± 0.40` | `71.6%` |
| Scalarization (`λ = 0.90`) | `0.994 ± 0.001` | **`0.000 ± 0.000`** | `0.164 ± 0.018` | `10.38 ± 0.31` | `59.2%` |
| PCGrad (Yu et al. 2020) | `0.986 ± 0.002` | `0.379 ± 0.095` | `0.272 ± 0.049` | `12.37 ± 0.36` | `72.2%` |
| MGDA (Sener & Koltun 2018) | `0.907 ± 0.061` | `0.642 ± 0.078` | `0.361 ± 0.025` | `13.32 ± 0.56` | `74.8%` |
| OSR-A: Norm + Proj Only (`YA`) | `0.989 ± 0.002` | `0.467 ± 0.096` | `0.301 ± 0.035` | `12.58 ± 0.39` | `74.5%` |
| OSR-B: Orth Reg Only (`YB`) | `0.987 ± 0.003` | `0.514 ± 0.077` | `0.364 ± 0.028` | `13.54 ± 0.24` | `72.8%` |
| **OSR-MTL (`s = 1`, Primary, `YAB`)** | **`0.989 ± 0.002`** | **`0.669 ± 0.065`** | **`0.385 ± 0.030`** | **`13.71 ± 0.23`** | `73.4%` |

### 1. 2×2 Factorial Ablation & Multi-Task Baseline Comparison
![MTL Ablation Comparison](charts/01_mtl_ablation_comparison.png)

### 2. Pareto Hypervolume Expansion & Early 25%-Training Lock-In Diagnostics
- **Pareto Hypervolume:** `OSR-MTL (s = 1)` expands primary Pareto HV by **`+15.6%`** (`0.7698` vs. `0.6659`, Wilcoxon `p = 1.95 × 10⁻³`) and latent subspace-retention HV by **`+45.8%`** (`0.4969` vs. `0.3408`, Wilcoxon `p = 1.95 × 10⁻³`), positive across all 10/10 matched seeds.
- **Early Diagnostic:** Early discovery-subspace retention at 25% of training correlates strongly with final discovery `R²` (`ρ_s = 0.816`, 95% seed-clustered bootstrap CI `[0.738, 0.873]`), outperforming effective rank (`ρ_s = 0.722`).

![Pareto HV and Early Diagnostics](charts/02_pareto_hv_and_diagnostics.png)
