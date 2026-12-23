# Data Science Fundamentals: End-to-End Exploratory Data Analysis and Statistical Insights

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Data](https://img.shields.io/badge/data-synthetic-orange)](#dataset-description)

A reproducible, end-to-end Python data-science portfolio project that explores student performance records, demonstrates practical cleaning and descriptive statistics, and produces interpretable visualizations. It is designed to be beginner-friendly while following professional habits: modular code, immutable raw input, reproducible generation, validation, documentation, and version control.

> **Important:** This repository uses entirely synthetic data generated for demonstration. No real student information is included. The generated patterns are illustrative and must not be treated as evidence about real students or institutions.

## Project overview

The project simulates a student performance analysis workflow from data collection through conclusions. A seeded generator creates 1,200 student records and deliberately injects a small number of missing values, duplicates, category inconsistencies, and invalid values. Cleaning is explicit and auditable; the original CSV remains untouched. Analysis then summarizes distributions, departments, and associations, and exports seven Matplotlib/Seaborn charts.

## Business problem

An education analytics team may want to understand how assessment outcomes vary across student groups and how measured variables co-vary. This project demonstrates how an analyst can organize and validate tabular data, summarize it transparently, and communicate exploratory findings. Because this dataset is synthetic and scores are partly constructed from the input signals, it is a workflow demonstration—not a decision tool or causal study.

## Objectives

- Practice Python fundamentals: variables, data types, operators, lists, dictionaries, functions, conditions, and loops.
- Use NumPy and Pandas to create, inspect, transform, and summarize tabular data.
- Distinguish numerical and categorical variables; identify and address missing, duplicate, inconsistent, and invalid records.
- Calculate mean, median, mode, minimum, maximum, range, sample variance, standard deviation, and correlations.
- Perform exploratory data analysis and produce clearly labeled Matplotlib/Seaborn charts.
- Communicate the limits of descriptive and correlational analysis.
- Apply reproducibility, documentation, modular design, testing, and Git-ready project organization.

## Technologies

Python 3.10+, Pandas, NumPy, Matplotlib, Seaborn, Python `statistics`, Jupyter Notebook, pytest, Git, and GitHub.

## Dataset description

`data/raw/student_performance_raw.csv` contains 1,203 rows because three exact duplicate records are intentionally appended. After exact duplicate removal, the clean dataset contains 1,200 unique synthetic student IDs and these 10 fields:

| Column | Type | Description |
|---|---|---|
| `student_id` | string | Synthetic identifier (not a real-world identity) |
| `student_name` | string | Synthetic display label; use IDs in analysis |
| `age` | integer | Simulated age, years |
| `gender` | category | Simulated category |
| `department` | category | Simulated academic department |
| `attendance_pct` | numeric | Attendance percentage |
| `assignment_score` | numeric | Assignment score on 0–100 scale |
| `exam_score` | numeric | Exam score on 0–100 scale |
| `final_score` | numeric | Composite simulated score on 0–100 scale |
| `study_hours_per_week` | numeric | Simulated weekly study hours |

The generator uses a fixed random seed (`2025`). It intentionally injects nulls, three duplicated rows, inconsistent category capitalization/spacing, and out-of-range values so the cleaning workflow can be demonstrated. Numeric nulls are imputed using department medians and then global medians; categorical nulls use the mode. The choices are intentionally simple and documented, not universally optimal. Run the generator to reproduce the same raw data.

## Workflow

1. **Collect:** generate deterministic synthetic records and load them with Pandas.
2. **Explore:** inspect first/last rows, shape, dtypes, descriptive statistics, and variable types.
3. **Clean:** copy the input; remove exact duplicates; normalize category labels; convert invalid ranges to missing; impute missing measurements and categories; validate the result.
4. **Analyze:** compute requested summary statistics, department summaries, score extremes, and Pearson correlations.
5. **Visualize:** save a score histogram, department mean chart, attendance and study-hours scatter plots, gender comparison, correlation heatmap, and department box plots.
6. **Communicate:** produce a markdown report with computed results, charts, and explicit limitations.

## Repository structure

```text
student-performance-analysis/
├── data/
│   ├── raw/student_performance_raw.csv
│   └── processed/student_performance_clean.csv
├── notebooks/student_performance_analysis.ipynb
├── src/
│   ├── data_generation.py
│   ├── data_cleaning.py
│   ├── statistical_analysis.py
│   ├── visualization.py
│   └── run_analysis.py
├── tests/test_pipeline.py
├── reports/
│   ├── figures/
│   ├── analysis_summary.md
│   ├── data_quality_summary.json
│   ├── department_summary.csv
│   └── descriptive_statistics.csv
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation

```bash
git clone https://github.com/<your-username>/student-performance-analysis.git
cd student-performance-analysis
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## How to run

Run the complete pipeline from the repository root:

```bash
python -m src.run_analysis
```

This deterministically regenerates raw data, writes cleaned data separately, creates figures and analysis tables, and refreshes `reports/analysis_summary.md`. The raw file is never overwritten by the cleaning function. To explore interactively, open `notebooks/student_performance_analysis.ipynb` in Jupyter Lab or Notebook. Run checks with `pytest -q`.

## Key findings from the reproducible synthetic run

The generated output reports a cleaned sample of 1,200 records. The observed highest department mean and the correlations for attendance and study time are computed from the run and can be reviewed in [`reports/analysis_summary.md`](reports/analysis_summary.md), [`reports/department_summary.csv`](reports/department_summary.csv), and [`reports/descriptive_statistics.csv`](reports/descriptive_statistics.csv). These figures describe only the synthetic dataset. The generator deliberately incorporates score relationships, so the correlations are expected by construction; they do not establish that attendance or study hours cause higher scores.

## Visualizations

All figures are generated from the cleaned dataset and embedded in the analysis report. Selected examples:

![Final score distribution](reports/figures/score_distribution.png)

![Average final score by department](reports/figures/department_average_scores.png)

![Attendance and final score](reports/figures/attendance_vs_final_score.png)

![Study hours and final score](reports/figures/study_hours_vs_performance.png)

![Final score spread by department](reports/figures/department_score_boxplots.png)

See `reports/figures/` for the gender comparison and correlation heatmap as well.

## Limitations and future improvements

- The data are synthetic, cross-sectional, and generated from assumed relationships; findings do not generalize to real student populations.
- Median/mode imputation can distort distributions and relationships. A real analysis should compare defensible strategies and report sensitivity.
- The project does not estimate uncertainty, conduct significance tests, or fit predictive models; descriptive differences are not tested effects.
- Potential improvements include using an appropriately licensed public dataset, adding a data dictionary and formal schema checks, adding uncertainty intervals and robust statistics, stratifying analyses by course/semester, protecting privacy, and validating any model on held-out data with fairness and leakage checks.

## Code quality and version control

Functions are documented and modular; data generation uses a fixed seed; the cleaning API copies inputs and refuses source/destination overwrite; calculations are deterministic; and automated tests exercise quality and input invariants. For your own publication, replace the clone URL with your repository URL, inspect the generated artifacts, and commit changes with clear messages (for example, `feat: add reproducible student performance EDA`).

## License

Released under the MIT License; see [`LICENSE`](LICENSE).
