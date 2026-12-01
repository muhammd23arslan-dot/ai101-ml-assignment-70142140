# AI-101 Machine Learning Assignment — Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) | Fall 2026  
**Department:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais, AI Architect  

---

## Student Information

| Field | Details |
| :--- | :--- |
| **Student Name** | Muhammad Arslan Majeed |
| **Roll Number** | `70142140` |
| **Section** | `C` |
| **GitHub Repository** | https://github.com/muhammd23arslan-dot/ai101-ml-assignment-70142140 |
| **Bonus Attempted** | No (3 Graded Tasks — 1 per Pool) |

---

## Graded Tasks Attempted & Deliverables

| Pool | Task ID & Title | Dataset | Primary Metric | Best Test Result | Executed Notebook | Two-Column Report |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A (Numerical)** | **A3** — Dry Bean Variety Recognition | UCI Dry Bean (ID 602; 13,543 unique × 16 features, 7 classes) | Macro-F1 | **0.9350** (RBF-SVM, Val winner) / **0.9358** (Tuned MLP) | [A3_notebook.ipynb](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70142140_A3_Report.pdf](A3_Dry_Bean_Varieties/report/70142140_A3_Report.pdf) |
| **Pool B (Numerical + Text)** | **B2** — Wine Critic Score Prediction | Kaggle Wine Reviews (`winemag-data-130k-v2.csv`; 119,955 unique reviews) | MAE, RMSE, R² | **MAE 1.1449**, **RMSE 1.4698**, **R² 0.7746** (Tuned LightGBM, Combined) | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70142140_B2_Report.pdf](B2_Wine_Review_Scores/report/70142140_B2_Report.pdf) |
| **Pool C (Seq2Seq)** | **C2** — BBC News Abstractive Summarisation | Hugging Face XSum (`EdinburghNLP/xsum`; 20k / 1k / 1k subset) | ROUGE-1 / 2 / L | **25.11 / 5.77 / 19.07** (`t5-small` 3-Ep Fine-Tuned, Beam `k=4`) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70142140_C2_Report.pdf](C2_News_Summarisation/report/70142140_C2_Report.pdf) |

---

## Repository Structure

```text
ai101-ml-assignment-70142140/
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
├── .gitignore
├── A3_Dry_Bean_Varieties/
|   ├── A3_notebook.ipynb               # Executed top-to-bottom with all inline outputs & plots
|   ├── report/
|   |   ├── 70142140_A3_Report.pdf      # 2-page IEEE double-column report
|   |   └── source/A3_Report.tex
|   ├── figures/
|   └── data/
|       ├── README.md
|       └── splits/{train,validation,test}.csv
├── B2_Wine_Review_Scores/
|   ├── B2_notebook.ipynb               # Executed top-to-bottom with all inline outputs & plots
|   ├── report/
|   |   ├── 70142140_B2_Report.pdf      # 2-page IEEE double-column report
|   |   └── source/B2_Report.tex
|   ├── figures/
|   └── data/
|       ├── README.md
|       └── splits/{train,validation,test}.csv
└── C2_News_Summarisation/
    ├── C2_notebook.ipynb               # Executed top-to-bottom with all inline outputs & plots
    ├── report/
    |   ├── 70142140_C2_Report.pdf      # 2-page IEEE double-column report
    |   └── source/C2_Report.tex
    ├── figures/
    └── data/
        ├── README.md
        └── splits/{train.csv.gz,validation.csv,test.csv}
```

---

## How to Reproduce & Run

1. **Clone the repository and install dependencies:**
   ```bash
   git clone https://github.com/muhammd23arslan-dot/ai101-ml-assignment-70142140.git
   cd ai101-ml-assignment-70142140
   pip install -r requirements.txt
   ```

2. **Execute any task notebook (`A3`, `B2`, or `C2`):**
   * Exact deterministic split files (`SEED = 42`) are saved inside each task's `data/splits/` directory (all individual files `< 30 MB`), so every notebook runs out-of-the-box without requiring manual dataset re-downloading; full raw dataset download instructions are documented in each task's `data/README.md`.
   * Open Jupyter inside any task directory and run all cells from top to bottom:
     ```bash
     jupyter notebook A3_Dry_Bean_Varieties/A3_notebook.ipynb
     jupyter notebook B2_Wine_Review_Scores/B2_notebook.ipynb
     jupyter notebook C2_News_Summarisation/C2_notebook.ipynb
     ```

---

## AI Use Disclosure
See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and the **AI Use Disclosure** section at the end of each task report.
