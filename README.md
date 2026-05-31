# Healthcare Readmission Analysis
**DSCI 521 — Data Analysis and Interpretation**

## Project Overview
This project investigates whether 30-day hospital readmission can be predicted from patient-level clinical and operational data. Using a healthcare patient journey dataset of 3,000 records, we explore key features, build classification models, and evaluate their performance. The project is intended as a methodology demonstration rather than a clinical tool.

## Team
| Name | Role |
|---|---|
| Leland Weeks | Data preparation & cleaning, model execution, model evaluation, documentation |
| Chakat Srisuvanunta | EDA, visualization, model interpretation, report writeup |

## Repository Contents
```
DSCI-521-Project/
├── README.md
├── notebooks/
│   ├── project-proposal.ipynb              # Phase 1 proposal and initial EDA
│   └── project-report.ipynb                # Phase 2 full analysis, modeling, and results
├── data/
│   └── raw/
│       └── healthcare_patient_journey.csv  # Source dataset (3,000 records, 15 columns)
├── docs/
│   ├── Project_Proposal.docx
│   ├── Project_Report.pdf
│   ├── Project_Report.pptx
│   └── Project_Report.mp4
└── outputs/
    ├── figures/                            # All exported visualizations (PNG)
    └── results/
        └── summary_statistics.xlsx
```


## How to Run
1. Clone or download this repository
2. Install required dependencies:
```bash
pip install pandas numpy matplotlib scikit-learn
```
3. Launch Jupyter:
```bash
jupyter notebook
```
4. Open `project-report.ipynb` and run all cells in order

> **Note:** All cells should be run sequentially from top to bottom. The notebook was developed and tested with Python 3.10+.

---
