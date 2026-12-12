# Team Task Division and Contribution Record

**Project:** Loan Approval Prediction  
**Repository owner / team lead:** M Haseeb

The percentages below are the agreed planned workload. The instructor can verify actual activity through each member's own GitHub commits and pull requests. Do not claim work that a member has not completed.

## Allocation

| Member | Share | Role | Assigned work |
|---|---:|---|---|
| **M Haseeb** | **40%** | Team lead and integration | Create/manage repository; maintain README and project structure; perform EDA and visualizations; coordinate tasks; review PRs; integrate modules; run the complete notebook and prepare final presentation/report. |
| **Amna Khalid** | **30%** | Data preparation | Audit dataset columns and data quality; document missing values and duplicates; prepare/validate preprocessing steps; document categorical/numerical features and feature engineering; test data-loading paths and write data-preparation notes. |
| **Rayyan Azhar** | **30%** | Model development and testing | Implement/organize Logistic Regression and Random Forest training; evaluate models with accuracy, precision, recall, F1 and confusion matrix; test new-applicant prediction flow; document results and limitations. |

## Detailed task checklist

### M Haseeb — 40%
- [ ] Create the GitHub repository and add team members as collaborators.
- [ ] Add project README, folder structure, requirements, and task division.
- [ ] Complete/document EDA: distributions, missing-value visualization, duplicates, outliers, correlations, and feature relationships.
- [ ] Coordinate integration of Amna's and Rayyan's work.
- [ ] Review pull requests and resolve integration issues.
- [ ] Run the full project from a clean setup.
- [ ] Prepare final report/presentation and explain the complete workflow.

### Amna Khalid — 30%
- [ ] Inspect `train.csv` and `loan_approval_expanded.csv`; document their purpose and columns.
- [ ] Check missing values, duplicates, invalid values, and data types.
- [ ] Document the preprocessing pipeline: median/mode imputation, scaling, and one-hot encoding.
- [ ] Validate feature engineering (`TotalIncome`, `EMI`, and log transformations).
- [ ] Test that the notebook loads the datasets from the documented paths.
- [ ] Commit data-preparation notes/code on branch `amna-data-preparation`.
- [ ] Open a Pull Request to `main`.

### Rayyan Azhar — 30%
- [ ] Organize the Logistic Regression and Random Forest model code.
- [ ] Verify the stratified 80/20 train-test split.
- [ ] Calculate and document accuracy, precision, recall, F1-score, and confusion matrices.
- [ ] Test predictions for new applicant records.
- [ ] Check that input fields and preprocessing match the training pipeline.
- [ ] Document model comparison and limitations.
- [ ] Commit model/testing work on branch `rayyan-model-testing`.
- [ ] Open a Pull Request to `main`.

## GitHub evidence expected
Each member should:
1. Sign in with their own GitHub account.
2. Work on their own branch.
3. Make commits as the work is completed (not all at the end).
4. Push the branch and create a Pull Request.
5. Add a short, truthful PR description of what they personally changed.

Suggested branch names:
- `haseeb-team-lead-eda-integration`
- `amna-data-preparation`
- `rayyan-model-testing`

Suggested commit messages:
- Haseeb: `Add EDA analysis and repository documentation`
- Amna: `Document dataset quality and preprocessing`
- Rayyan: `Evaluate Logistic Regression and Random Forest`

## Weekly progress log

| Date | Member | Work completed | Commit / PR link | Reviewed by |
|---|---|---|---|---|
| YYYY-MM-DD | M Haseeb | Add actual completed work | Paste commit/PR URL | — |
| YYYY-MM-DD | Amna Khalid | Add actual completed work | Paste commit/PR URL | M Haseeb |
| YYYY-MM-DD | Rayyan Azhar | Add actual completed work | Paste commit/PR URL | M Haseeb |

Update this table honestly after each contribution. A task assignment is not the same as a completed contribution.
