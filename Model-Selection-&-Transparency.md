*Table X. Discernment-Driven Model-Selection Rubric*

| Step | Action / Notes | Artefact Produced |
|------|----------------|-------------------|
| 1 | **Define benchmark task** – metric, data splits | Benchmark memo |
| 2 | **Train interpretable baseline** (logistic, tree, GAM, etc.) | Baseline model |
| 3 | **Record baseline performance** (e.g., AUC = 0.812) | Performance sheet |
| 4 | **Train black-box contender** (NN, XGB, etc.) | Black-box model |
| 5 | **Compare metrics** – compute Δ | Delta worksheet |
| 6 | **Apply 2 % rule** → if Δ ≤ 2 %, keep interpretable; else add safeguards | Decision log |
| 7 | **Safeguards** – SHAP, bias audit, changelog | Explainability package |
| 8 | **UX presentation** – show salient factors only | User-facing explainer |
| 9 | **Documentation** – model card + “What We Don’t Know” appendix | Model card |
