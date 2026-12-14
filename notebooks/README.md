# Notebook workflow

Run these notebooks in order. They were authored for Google Colab and use Google Drive paths.

1. **01 — Dataset audit:** inspect the IBM HR Analytics dataset, its columns, distributions and data quality.
2. **02 — Preprocessing:** clean and prepare the IBM dataset for modelling.
3. **03 — Model development:** train and evaluate Logistic Regression, Decision Tree, Random Forest, XGBoost and a neural network; the notebook includes imbalance handling and hyperparameter tuning.
4. **04 — Explainability:** generate LIME explanations and examine local fidelity and explanation consistency; develop counterfactual explanations.
5. **05 — Final XAI and fairness analysis:** consolidate model, explanation and fairness analyses, including group comparisons and additional diagnostics.
6. **06 — Saudi external validation:** harmonize common features, evaluate models on the external dataset, and examine cross-context performance and fairness.

Later notebooks expect intermediate datasets and result files from earlier steps. The notebooks are not fully self-contained. Run sequentially and review all assumptions before interpreting results.

The public-ready copies have their saved cell outputs cleared. This avoids publishing employee-level data previews and makes it necessary to rerun the notebooks to regenerate outputs.
