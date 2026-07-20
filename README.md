# Pima Indians Diabetes — Polynomial Feature Interaction

Endocrinology Screening: Degree-2 interaction feature expansion with L2 regularization on the Pima Indians Diabetes dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`HistGradientBoosting`)

| Model | Metrics |
|---|---|
| LogisticRegression | accuracy=0.7208, f1=0.7214 |
| RandomForest | accuracy=0.7597, f1=0.7555 |
| ExtraTrees | accuracy=0.7208, f1=0.7158 |
| HistGradientBoosting | accuracy=0.7727, f1=0.7732 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-07-15`) represent a synthetic retrospective demonstration timeline.
