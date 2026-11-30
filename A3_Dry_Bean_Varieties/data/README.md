# Dry Bean Dataset (Task A3)

## Overview
- **Dataset Name:** Dry Bean Dataset
- **Source:** UCI Machine Learning Repository (ID: 602)
- **Official URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Shape:** 13,611 samples × 16 numeric shape/dimensional features + 1 target column (`Class`)
- **Classes (7):** `DERMASON`, `SIRA`, `SEKER`, `HOROZ`, `CALI`, `BARBUNYA`, `BOMBAY`
- **Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0)

## How to Download

### Option 1 — Via `ucimlrepo` in Python (Recommended)
```bash
pip install ucimlrepo
```
```python
from ucimlrepo import fetch_ucirepo

dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
```

### Option 2 — Direct Archive Download (UCI / Official Koklu Mirror)
Download the official archive into this `data/` directory and extract:
```bash
curl -4 -L "https://www.kaggle.com/api/v1/datasets/download/muratkokludataset/dry-bean-dataset" -o data/dry_bean_dataset.zip
```
(Or from UCI: `https://archive.ics.uci.edu/dataset/602/dry+bean+dataset`.)

Extracting produces `Dry_Bean_Dataset/Dry_Bean_Dataset.arff` and `Dry_Bean_Dataset/Dry_Bean_Dataset.xlsx`, which can also be converted to `data/Dry_Bean_Dataset.csv` for fast loading via `pandas.read_csv`.

> **Note:** Raw data files (`Dry_Bean_Dataset.csv`, `dry_bean_dataset.zip`, `Dry_Bean_Dataset/`) are excluded from version control via `.gitignore` in accordance with the assignment guidelines.

## Citation
Koklu, M., & Ozkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. *Computers and Electronics in Agriculture*, 174, 105507. https://doi.org/10.1016/j.compag.2020.105507
