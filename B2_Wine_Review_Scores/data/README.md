# Wine Reviews Dataset (Task B2)

## Overview
- **Dataset Name:** Wine Reviews (WineEnthusiast)
- **Source:** Kaggle (`zynicide/wine-reviews`)
- **Primary File Used:** `winemag-data-130k-v2.csv`
- **Official URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Shape (raw):** ~129,971 reviews × 13 columns (numeric `price`, free-text `description`, categorical metadata `country`, `province`, `variety`, `winery`, `taster_name`, etc.; regression target: `points` in `[80, 100]`)

## How to Download

### Option 1 — Via Kaggle CLI
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```

### Option 2 — Direct Archive Download via `curl`
```bash
curl -4 -L "https://www.kaggle.com/api/v1/datasets/download/zynicide/wine-reviews" -o data/wine_reviews.zip
```
Extracting `wine_reviews.zip` produces `winemag-data-130k-v2.csv` inside `data/`.

> **Note:** Raw dataset files (`wine_reviews.zip`, `winemag-data*`) exceed 50 MB and are excluded from version control via `.gitignore` in accordance with Section 5.7 of the assignment guidelines.

## Citation
ZackThoutt (`zynicide`), "Wine Reviews (WineEnthusiast scraped tasting notes)," Kaggle Dataset, 2017. https://www.kaggle.com/datasets/zynicide/wine-reviews
