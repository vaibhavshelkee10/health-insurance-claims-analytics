# health-insurance-claims-analytics# Health Insurance Claims Analytics (TPA, India)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vaibhavshelkee10/health-insurance-claims-analytics/blob/main/Health_Insurance_Claims_Analytics.ipynb)
[![View on nbviewer](https://img.shields.io/badge/view-nbviewer-orange)](https://nbviewer.org/github/vaibhavshelkee10/health-insurance-claims-analytics/blob/main/Health_Insurance_Claims_Analytics.ipynb)

End-to-end analytics project on health insurance claims: data quality audit, cleaning,
EDA, statistical testing and a rule-based audit risk score.

## Results at a glance
- **24,000 claims** worth **Rs 432.49 Cr** over 18 months; **Rs 287.11 Cr** approved
- Settlement ratio **88.3%**, rejection rate **11.7%**, payout ratio **69.0%**
- Average turnaround: **7.9 days** cashless vs **23.8 days** reimbursement

## Business problem
A Third Party Administrator (TPA) is judged on how many claims it settles, how fast,
and how well it controls leakage. The claims operations head has no single view of
why claims are rejected, what slows settlement, and which hospitals deserve an audit.

**Who benefits:** claims operations (fewer avoidable rejections, faster turnaround),
insurer partners (lower leakage), members (fewer surprise rejections) and the audit
team (a ranked list of hospitals and claims to investigate first).

## Dataset
Synthetic data (not real insurer data), 3 tables merged:

| File | Rows | Description |
|---|---|---|
| `data/claims.csv` | 24,160 (24,000 after removing 160 duplicates) | One row per claim, Jan 2025 to Jun 2026 |
| `data/members.csv` | 80,000 | Insured members and policy details |
| `data/hospitals.csv` | 160 | Hospital master with type, city tier, network status |

A full data dictionary is in section 2.1 of the notebook.

## Approach
1. Data quality audit: duplicates, missing values, wrong data types, inconsistent
   categories, illogical dates and amounts, broken table links
2. Cleaning with evidence for each decision, plus outlier flagging (keep and flag)
3. Merge the three tables, then feature engineering (turnaround time, length of stay,
   policy tenure, cost index)
4. EDA with charts and a one-line insight for each
5. Statistical tests: chi-square, Mann-Whitney U, logistic regression
6. Rule-based audit risk score validated against a fraud proxy

## Key findings
1. **34.1%** of claims submitted with incomplete documents were rejected vs **9.8%**
   when complete (adjusted odds 4.2x higher), and they took **31.7 vs 12.0 days** to
   settle, suggesting a mandatory document checklist at submission.
2. **40.4%** of claims filed within 30 days of policy start were rejected vs **7.2%** for
   policies older than 2 years, suggesting waiting-period reminders at policy issue
   and renewal.
3. **46.9%** of pre-existing-disease claims inside the 2-year window were rejected vs
   **6.2%** after it, suggesting targeted "what is covered when" messages for members
   with a declared pre-existing disease.
4. **17.0%** of reimbursement claims were rejected vs **8.7%** of cashless claims
   (adjusted for documents, tenure and policy type: 1.7x odds, 95% CI 1.6-1.9),
   suggesting steering members to cashless at network hospitals.
5. Cardiac, orthopaedic, oncology and neurology are **28%** of claims but **60%** of
   claimed money, suggesting package-rate negotiation focused on these four.
6. Infectious disease is **30%** of admissions in July-October vs **13%** in other
   months, suggesting a fast-track for simple low-value claims and extra capacity in
   the monsoon.
7. **21.4%** of the billed amount (**Rs 78.31 Cr**) is deducted on paid claims,
   suggesting members are told their eligible room category at pre-authorisation.
8. **6 nursing homes** flagged for audit hold **Rs 33.36 Cr** of claims at a median cost
   index of **1.8x**, and **71%** of their stays are one day or less, suggesting a
   pre-payment medical audit of these hospitals.
9. High-risk claims (score 2+) are **4.1%** of claims but **14.6%** of claimed money and
   capture **17%** of fraud-proxy rejections (lift **5.7x** vs the Low band), suggesting
   auditors start with the High band. Directional only: the proxy has 143 cases.

![Hospitals with the highest share of high-risk claims](images/hospital_audit_risk.png)

![Rejection rate by policy tenure](images/rejection_by_policy_tenure.png)

## Recommendations
1. Add a mandatory document checklist at claim submission (Finding 1).
2. Send waiting-period and pre-existing-disease reminders at policy issue and renewal
   (Findings 2 and 3).
3. Audit the flagged nursing homes and review High-band claims before payment
   (Findings 8 and 9).

The notebook (section 19) lists 7 recommendations, each tied to a finding.

## Repository structure
| Path | Purpose |
|---|---|
| `Health_Insurance_Claims_Analytics.ipynb` | Full analysis notebook (run in Google Colab) |
| `data/` | Synthetic input data: `claims.csv`, `members.csv`, `hospitals.csv` |
| `images/` | Chart screenshots used in this README |
| `README.md` | Project summary |

## How to run
1. Click the **Open In Colab** badge above.
2. Download the 3 CSV files from the `data/` folder of this repository (open each file,
   then click the download icon).
3. Run the load cell and upload the 3 CSV files when prompted.
4. Click **Runtime > Run all**.

The notebook runs without errors or warnings. The 3 interactive Plotly charts display
in Colab but may not display in GitHub's notebook preview.

## Limitations
- Synthetic data: patterns were designed, so findings demonstrate the method, not
  real-world facts.
- The risk score uses equal weights and is validated only on a small fraud proxy
  (143 cases). Two of its rules are amount-based, so the High band's share of money
  is partly built in.
- The SLA targets and the 2-year pre-existing disease window are project assumptions,
  not regulatory timelines.
- Observational data: results show association, not cause.
- Recent months are affected by pending claims (646), which makes the latest turnaround
  times look better than they are.

## Possible extensions
- Incurred Claim Ratio and claim frequency per member-year
- Rejection-prediction model and an Isolation Forest comparison with the rule-based score
- Power BI or Tableau dashboard on the cleaned table

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, statsmodels

## Author
[GitHub](https://github.com/vaibhavshelkee10)
