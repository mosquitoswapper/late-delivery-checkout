# How Much Can We Predict at Checkout?

Code and results for the paper *How Much Can We Predict at Checkout? Leakage-Free Late Delivery Prediction with Geospatial and Time-Aware Features under Temporal Validation*.

The notebook predicts, at the moment a customer pays, whether an order on the Olist marketplace will arrive after the promised date. It uses only information that is available at checkout, trains on 2017 orders, tunes on January and February 2018, and tests on March to August 2018. The same pipeline is also run under a random split and a leaky protocol so the gap between them can be measured.

## Main results (temporal test, March to August 2018)

| Features | Model | ROC-AUC | PR-AUC | Recall in top 10% |
|---|---|---|---|---|
| Checkout + Geo | Logistic Regression | 0.712 | 0.146 | 0.264 |
| Checkout + Geo | Random Forest | 0.706 | 0.152 | 0.259 |
| Checkout + Geo | XGBoost | 0.710 | 0.155 | 0.263 |
| Checkout + Geo | LightGBM | 0.707 | 0.150 | 0.252 |

| Protocol | ROC-AUC |
|---|---|
| Random split with post-checkout features (leaky) | 0.861 |
| Random split, checkout features only | 0.814 |
| Temporal split, Checkout + Geo (this work) | 0.712 |

Full tables are in `results/` and all figures are in `figures/`.

## Repository structure

```
notebook/late_delivery_prediction.ipynb   full experiment, from raw data to SHAP
results/                                  CSV tables and summary.json produced by the notebook
figures/                                  figures used in the paper (300 dpi)
data/                                     place the dataset here (see data/README.md)
requirements.txt                          library versions used for the reported run
```

## How to run

**Google Colab (recommended).** Open the notebook in Colab and choose Runtime > Run all. The first cell installs the pinned library versions. If Colab asks to restart the session after that cell, restart and run all again. If no local data is found, the Olist dataset is downloaded from Kaggle automatically and the city coordinates are read from the public IBGE list. A full run takes about 15 to 20 minutes.

**Local machine.**

```bash
pip install -r requirements.txt
# optional: put the Olist CSV files in data/ (see data/README.md)
jupyter notebook notebook/late_delivery_prediction.ipynb
```

The notebook writes its tables to `results/` and figures to `figures/` next to the notebook.

## Reproducibility

All random processes use `SEED = 42`. Re-running the notebook in Colab with the pinned versions gives the numbers reported in the paper. On other hardware the third decimal of some scores can differ, because small floating-point differences between processors can change which hyperparameter setting is selected. The conclusions do not depend on these differences.

## Data sources

- Olist, *Brazilian E-Commerce Public Dataset*, Kaggle: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- Municipality coordinates from IBGE, compiled in https://github.com/kelvins/Municipios-Brasileiros

The raw data are not included in this repository. Please follow the license terms of each source.
