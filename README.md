# Salifort Motors — Employee Retention Analysis

Predicting employee attrition for Salifort Motors using tree-based machine learning.
This is the capstone project of the **Google Advanced Data Analytics Certificate**.

> The Salifort Motors scenario and dataset are provided by the course. The analysis,
> modeling decisions, and write-up in this repository are my own work.

**Live case study:** https://ageelalramadhan.github.io/salifort-case-study.html

---

## Business problem

Salifort Motors faces a high rate of employee turnover. Each departure means money
spent again on recruiting, onboarding, and upskilling, plus a loss of institutional
knowledge. Leadership commissioned an analysis of an internal HR survey to understand
why employees leave and to build a model that flags who is at risk before they go.

**Business question:** Which employee attributes most strongly predict that someone
will leave, and can a model reliably identify at-risk employees so HR can intervene
early?

## Dataset

`HR_comma_sep.csv` — 14,999 self-reported employee records, 10 columns (satisfaction
level, last evaluation, number of projects, average monthly hours, tenure, work
accident, left, promotion in last 5 years, department, salary). After removing 3,008
duplicate rows, 11,991 records were used for modeling.

## Approach

The project follows the PACE framework (Plan, Analyze, Construct, Execute):

1. **Plan** — define the business question, stakeholders, and success metric (F1).
2. **Analyze** — clean the data, then explore attrition against each predictor.
3. **Construct** — encode features and build three tuned tree-based models.
4. **Execute** — compare models, select the best, and communicate findings.

Models built and tuned with `GridSearchCV` (4-fold cross-validation):

| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| Decision Tree | 0.983 | 0.969 | 0.930 | 0.949 | 0.974 |
| **Random Forest** | **0.986** | **0.991** | **0.926** | **0.957** | **0.980** |
| XGBoost | 0.985 | 0.981 | 0.926 | 0.953 | 0.986 |

The **Random Forest** was selected for its top F1 score and very high precision.

## Key findings

- **Satisfaction level** is the single strongest predictor of leaving.
- Attrition follows a **U-shape by project count** — high at 6–7 projects (overwork)
  and at 2 projects (disengagement).
- Attrition **peaks at the 4–5 year tenure mark**; no employee with 7+ years left.
- The five dominant drivers are satisfaction, number of projects, tenure, average
  monthly hours, and last evaluation score.

## Recommendations

Rebalance project loads toward 3–4 per employee, monitor working hours, run retention
check-ins around the 4–5 year mark, act on satisfaction scores as they appear, and use
the model to trigger supportive conversations — never to justify dismissal.

## Repository contents

| File | Description |
|---|---|
| `Salifort_Motors_Capstone.ipynb` | Full analysis notebook — EDA, modeling, evaluation |
| `Salifort_PACE_Strategy_Document.docx` | Completed PACE strategy document |
| `Salifort_Executive_Summary.pptx` | One-page executive summary for leadership |
| `HR_comma_sep.csv` | The HR survey dataset |

## Tools

Python · pandas · NumPy · scikit-learn · XGBoost · Matplotlib · Seaborn · Jupyter

## How to run

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
jupyter notebook Salifort_Motors_Capstone.ipynb
```

Keep `HR_comma_sep.csv` in the same folder as the notebook, then run all cells.

---

*Ageel Alramadhan — Data Analytics · Hamburg*
