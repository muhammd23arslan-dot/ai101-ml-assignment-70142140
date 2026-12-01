# XSum Dataset — BBC News Abstractive Summarisation (Task C2)

## Overview
- **Dataset Name:** XSum (Extreme Summarisation)
- **Source:** Hugging Face (`EdinburghNLP/xsum`)
- **Official URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Full Size:** 226,711 BBC news articles (`204,045` train / `11,332` validation / `11,334` test) paired with single-sentence abstractive journalist summaries
- **Assignment Subset (`SEED = 42`):** `20,000` train / `1,000` validation / `1,000` test articles sampled from the official splits

## How to Download

### Option 1 — Via Hugging Face `datasets` in Python
```python
from datasets import load_dataset

xsum = load_dataset("EdinburghNLP/xsum")
```

### Option 2 — Official Hugging Face Parquet Mirror
Download the official `refs/convert/parquet` files from `https://huggingface.co/datasets/EdinburghNLP/xsum/tree/refs%2Fconvert%2Fparquet/default` and sample `20,000 / 1,000 / 1,000` with `random_state=42`.

> **Note:** Raw full-dataset `.parquet` files exceed 50 MB and are excluded via `.gitignore`. Deterministic `20k / 1k / 1k` split files are saved inside `data/splits/` (`train.csv.gz`, `validation.csv`, `test.csv` — all well below 50 MB) for out-of-the-box notebook execution.

## Citation
Narayan, S., Cohen, S. B., & Lapata, M. (2018). Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization. *Proceedings of EMNLP 2018*, pp. 1797–1807. https://aclanthology.org/D18-1206/
