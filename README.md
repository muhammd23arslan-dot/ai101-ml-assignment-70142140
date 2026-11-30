# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) | Fall 2026  
**Department:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais, AI Architect  

---

## Student Information

| Field | Details |
| :--- | :--- |
| **Student Name** | Muhammad Arslan |
| **Roll Number** | `70142140` |
| **GitHub Repository** | https://github.com/muhammd23arslan-dot/ai101-ml-assignment-70142140 |

---

## Tasks Attempted & Deliverables

| Pool | Task ID & Title | Dataset | Primary Metric | Best Test Result | Notebook | Two-Column Report |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A (Numerical)** | **A3** — Dry Bean Variety Recognition | UCI Dry Bean (ID 602; 13,543 unique × 16 features, 7 classes) | Macro-F1 | **0.9350** (RBF-SVM, Val winner) / **0.9358** (Tuned MLP) | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70142140_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70142140_A3_Report.pdf) |
| **Pool B (Numerical + Text)** | *In progress* | — | — | — | — | — |
| **Pool C (Seq2Seq)** | *In progress* | — | — | — | — | — |

---

## Repository Structure

```text
ai101-ml-assignment-70142140/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
└── A3_Dry_Bean_Varieties/
    ├── A3_notebook.ipynb               # Executed top-to-bottom with all inline outputs & plots
    ├── report/
    |   ├── 70142140_A3_Report.pdf      # 2-page IEEE double-column report
    |   └── source/
    |       └── A3_Report.tex           # LaTeX source of the report
    ├── figures/                        # High-resolution 300-DPI EDA & evaluation figures
    └── data/
        ├── README.md                   # Dataset citation & download instructions
        └── splits/                     # Stratified 70/15/15 CSV splits (SEED = 42)
            ├── train.csv               # 9,480 rows (70%)
            ├── validation.csv          # 2,031 rows (15%)
            └── test.csv                # 2,032 rows (15%)
```

---

## How to Reproduce & Run

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/muhammd23arslan-dot/ai101-ml-assignment-70142140.git
   cd ai101-ml-assignment-70142140
   pip install -r requirements.txt
   ```

2. **Run Task A3 (`A3_Dry_Bean_Varieties/A3_notebook.ipynb`):**
   * The exact deduplicated, stratified 70/15/15 splits (`train.csv`, `validation.csv`, `test.csv`) generated with `SEED = 42` are included inside `A3_Dry_Bean_Varieties/data/splits/` so the notebook runs end-to-end out of the box with identical metrics.
   * Instructions for downloading the raw UCI Dry Bean dataset (`id=602`) are provided in [A3_Dry_Bean_Varieties/data/README.md](A3_Dry_Bean_Varieties/data/README.md).
   * Launch Jupyter and execute all cells from top to bottom:
     ```bash
     cd A3_Dry_Bean_Varieties
     jupyter notebook A3_notebook.ipynb
     ```

---

## AI Use Disclosure
See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and the **AI Use Disclosure** section at the end of each task report.
