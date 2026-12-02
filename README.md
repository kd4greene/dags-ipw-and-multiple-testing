# Confounders, Colliders & False Discoveries: Causal DAGs, IPW and Mahalanobis Matching

Which variables should you control for, and what goes wrong when you pick badly? This project uses **causal DAGs** to reason about adjustment, then measures the damage of getting it wrong in simulation.

📓 [Notebook](notebooks/02_dags_treatment_effects_ipw_mahalanobis.ipynb)

## Findings
- **Omitted-variable bias:** leaving out one confounder inflated a true effect of 3.0 to **3.81**
- **The multiple-testing trap:** 1,000 regressions on pure noise produced a p-value as small as **0.0002**, which is a "significant" finding with no effect behind it
- **IPW vs. matching:** inverse-probability weighting estimated an ATE of **2.27**, while Mahalanobis matching gave **3.44**. Checking common support explains why estimators that should agree don't.
- DAG structures built and analyzed: confounders, colliders, mediators, and feedback loops

**Why it matters:** these are the same mistakes that produce misleading findings in policy evaluation and A/B testing.

**Skills:** causal DAGs · inverse-probability weighting · Mahalanobis matching · common support · multiple-testing correction

> Re-running needs three synthetic datasets that aren't included (`homework_6.1.csv`, `homework_8.1.csv`, `homework_8.2.csv`); saved outputs are preserved.

<sub>Built for Experimental Design & Causality (DX702), M.S. in Data Science and Artificial Intelligence, Boston University, Summer 2026.</sub>
