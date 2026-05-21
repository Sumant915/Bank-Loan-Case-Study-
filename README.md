# Bank Loan Case Study

A polished exploratory data analysis (EDA) project for a real-world bank loan dataset. The analysis explores borrower behavior, handles missing values, identifies outliers, and visualizes key trends using Python data science tools.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Key Findings](#key-findings)
- [Dataset Summary](#dataset-summary)
- [Repository Structure](#repository-structure)
- [Setup Instructions](#setup-instructions)
- [Dependencies](#dependencies)
- [Notes](#notes)
- [Future Work](#future-work)

---

## Project Overview

This repository contains an exploratory data analysis of bank loan application data. The goal is to understand borrower profiles, clean the dataset, and generate insights through charts and statistical summaries.

## Key Findings

- The dataset includes more than **50,000 loan applications**.
- There are **122 features** describing applicant demographics, loan terms, and application history.
- Missing values are present in several columns and require careful handling.
- Visual analysis highlights patterns in loan amounts, annuities, income groups, and borrower occupations.

## Dataset Summary

- Total rows: ~50,000
- Total columns: 122
- Primary files:
  - `Raw Data/application_data.csv`
  - `Raw Data/columns_description.csv`
  - `Raw Data/previous_application.csv`

## Repository Structure

- `NoteBook/bank_loan_case_study (1).ipynb` — main analysis notebook
- `Raw Data/application_data.csv` — loan application records
- `Raw Data/columns_description.csv` — metadata and column descriptions
- `Raw Data/previous_application.csv` — prior application history
- `requirements.txt` — Python dependency list

## Setup Instructions

1. Clone or download the repository.
2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open the notebook:
   - `NoteBook/bank_loan_case_study (1).ipynb`

## Dependencies

- Python 3.8+
- pandas
- numpy
- matplotlib
- seaborn
- jupyter
- notebook

## Notes

- The notebook currently uses local file paths for data loading. Update the paths if files are relocated.
- This project focuses on exploratory analysis and visualization rather than production model deployment.
- Revisit the notebook to ensure data cleaning steps are correct and reproducible.

## Future Work

- Add feature engineering and predictive modeling for loan approval or default risk.
- Organize the notebook into well-defined sections for data profiling, preprocessing, and visualization.
- Add interactive dashboards or summary reports.
- Include reproducible scripts for data ingestion and analysis.
