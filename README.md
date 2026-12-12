# Loan Approval Prediction

**Course:** Programming for AI  
**Project:** Loan Approval Prediction  
**Team Lead:** M Haseeb  
**Team Members:** Amna Khalid, Rayyan Azhar

## Project overview
This project explores loan applicant data and builds machine-learning classifiers to estimate whether a loan application is likely to be approved. The notebook includes exploratory data analysis (EDA), preprocessing, feature engineering, model training/evaluation, and prediction for a new applicant.

## Dataset files
- `data/train.csv` — labelled dataset (614 rows; includes `Loan_Status`, where Y/N is the target).
- `data/loan_approval_expanded.csv` — expanded, unlabelled dataset used for exploratory analysis (1,167 rows).
- `data/new_applicants_template.csv` — empty output template. The notebook can generate `new_applicants.csv` and `new_applicants.xlsx` when new applicant predictions are saved.

Do not commit real applicants' personal or financial information. Generated prediction files are ignored by Git.

## Notebook
Open `notebooks/loan_approval_prediction.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.

**Important:** The notebook paths have been updated to read `../data/train.csv` and `../data/loan_approval_expanded.csv` when the notebook is opened from the `notebooks/` folder.

## Setup
```bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd loan-approval-prediction
py -m pip install -r requirements.txt
```

Then open the notebook:
```bash
jupyter notebook
```

## Main workflow
1. Load and inspect the expanded dataset.
2. Explore column distributions, missing values, duplicates, outliers, and relationships.
3. Load labelled training data and separate features from `Loan_Status`.
4. Create `TotalIncome` and `EMI` features.
5. Split data using a stratified 80/20 train-test split.
6. Impute missing values, scale numeric features, and one-hot encode categorical features.
7. Train Logistic Regression and Random Forest models.
8. Evaluate with accuracy, precision, recall, F1-score, and confusion matrices.
9. Enter new applicant details and compare model predictions.

## Team contribution plan
See [`docs/TASK_DIVISION.md`](docs/TASK_DIVISION.md). The agreed allocation is:
- M Haseeb — 40% (team lead)
- Amna Khalid — 30%
- Rayyan Azhar — 30%

Percentages are planned workload allocations, not automatic proof of completed work. The GitHub history should show the actual contributions.

## GitHub contribution rules
- Each member must use their own GitHub account.
- Each member works on their assigned branch and pushes their own commits.
- Use descriptive commit messages, e.g. `Add EDA missing-value analysis`.
- Open a Pull Request (PR) to `main`; the team lead reviews and merges it.
- Do not share GitHub passwords or commit on behalf of another member.
- Update the task checklist in `docs/TASK_DIVISION.md` as work is completed.

## Limitations and responsible use
This is an academic prediction project, not a real lending decision system. Model predictions can be wrong and may reflect bias in the data. Do not use this project to make real financial or eligibility decisions.
