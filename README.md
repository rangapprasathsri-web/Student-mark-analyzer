# Student Mark Analyzer

Small `pandas` data analysis notebook that loads student subject marks from CSV, computes per-student totals and averages, identifies the class topper and subject averages, assigns `Pass`/`Fail` status (`Average >= 60`), and exports a report CSV.

---

## Tech Stack

- **Language & Libraries:** Python, `pandas`, Jupyter Notebook

---

## Repository Layout

```text
Student-mark-analyzer/
├── Data.csv.txt                # Input dataset (Name, Math, Science, English; 5 rows + header)
├── Pythoncode.ipynb            # Analysis notebook generating totals, averages, topper, & Pass/Fail status
└── student_analysis_report.csv # Exported output report
```

---

## How to Run

> **Path note:** `Pythoncode.ipynb` reads from the hardcoded Windows path `D:\AI_PROJECTS\Mark analyzer\Data.csv.txt`. Update it to `Data.csv.txt` before re-running on another machine or OS.

```bash
pip install pandas jupyter
jupyter notebook Pythoncode.ipynb
```

Running the notebook regenerates `student_analysis_report.csv` in the repository root.
