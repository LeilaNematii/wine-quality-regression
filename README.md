# Wine Quality Regression Case Study

This project uses the red wine quality dataset to study which physicochemical variables are most strongly associated with higher wine ratings.

The emphasis is on **explanatory modeling**, not leaderboard-style prediction. The goal is to choose variables carefully, apply justified transformations, and interpret coefficient estimates with appropriate uncertainty.

## Why This Project Matters

This case study demonstrates skills that are useful in analytics and decision-science work:

- framing a research question as an inference problem
- selecting and transforming variables based on data behavior
- checking multicollinearity before fitting a model
- interpreting coefficients, confidence intervals, and hold-out metrics responsibly
- communicating limits instead of overstating predictive power

## Research Question

Which chemical properties are most strongly associated with higher perceived red wine quality?

## Key Results

- `alcohol` showed the strongest positive association with wine quality
- `sulphates` were also positively associated with higher ratings
- `volatile acidity` had a strong negative association
- `citric acid` was not significant after controlling for the selected predictors

Hold-out performance:
- train `R^2` ≈ `0.326`
- test `R^2` ≈ `0.418`
- test `RMSE` ≈ `0.642`

## Repository Structure

```text
wine-quality-regression/
├── data/
│   ├── README.md
│   └── raw/
│       └── winequality-red.csv
├── notebooks/
│   └── wine-quality-regression.ipynb
└── requirements.txt
```

## Quick Start

Create an environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Then open:
- `notebooks/wine-quality-regression.ipynb`

## Notes

- The notebook keeps the original statistical workflow while presenting it under cleaner portfolio naming.
- This analysis is intentionally framed as explanatory rather than predictive.
- Before publishing publicly, confirm whether redistributing the dataset file is acceptable for the source dataset.
