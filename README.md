<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=12,20,24&amp;height=180&amp;section=header&amp;text=CreditRisk%20AI&amp;fontSize=52&amp;fontColor=ffffff&amp;desc=Project%2005%20%2F%2060&amp;descAlignY=75" alt="CreditRisk AI — Project 05" width="100%" />

# 🏦 CreditRisk AI
### Intelligent Credit Risk Assessment System
**PROJECT 05 / 60 · DATA SCIENCE & ML ENGINEERING · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-ML-3776AB?style=for-the-badge) ![Gradio](https://img.shields.io/badge/Gradio-12_Tabs-F59E0B?style=for-the-badge) ![FastAPI](https://img.shields.io/badge/FastAPI-12_Endpoints-009688?style=for-the-badge)

![Data](https://img.shields.io/badge/Synthetic_Applications-50%2C000-7C3AED?style=for-the-badge) ![AUC](https://img.shields.io/badge/Test_ROC_AUC-79.07%25-2563EB?style=for-the-badge) ![Recall](https://img.shields.io/badge/Recall-86.00%25-D97706?style=for-the-badge) ![Tests](https://img.shields.io/badge/API_Tests-39%2F39-16A34A?style=for-the-badge)

![Government career](https://img.shields.io/badge/Former_Service-Govt_of_India-FF9933?style=for-the-badge) ![Ordnance Factories](https://img.shields.io/badge/Former_Service-Ordnance_Factories-138808?style=for-the-badge)

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Government Service — Historical Professional Background**

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**

Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST, Pursuing**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)

</div>

> Independent personal portfolio project. Former service is biographical; no government affiliation or endorsement is implied.



## 🟣 Executive overview
CreditRisk AI combines calibrated default probability, financial risk estimates, explainability and authenticated decision-support APIs. Five ML algorithms were evaluated; Logistic Regression was selected on validation ROC-AUC. All data are synthetic.

| 🟣 Model | 🟠 Independent test | 🟢 Automated API tests | 🔵 Reference parity |
|---|---:|---:|---:|
| Logistic Regression | 10,000 | 39/39 PASS | 10,000/10,000 |

[Full recruiter report](CreditRisk_Full_Report.html) · [Testing evidence](api_evidence/test_results.csv) · [Original screenshots](#original-work-proof)

## 🟠 Business requirements
Estimate probability of default (PD), segment exposure, calculate illustrative expected credit loss (ECL), and prioritize human review. Provide batch processing, scenario analysis, explainability, audit analytics and authenticated REST services. No automated approval or denial.

## 🔵 Architecture
```mermaid
flowchart TD
 A[Synthetic applications] --> B[Feature engineering and preprocessing]
 B --> C[Train five models]
 C --> D[Validation ROC-AUC selection]
 D --> E[Sigmoid calibration and threshold selection]
 E --> F[Independent test and saved model]
 F --> G[Gradio 12 tabs]
 F --> H[FastAPI 12 endpoints]
 H --> I[Automated tests and JSON evidence]
```
## Data and methodology
50,000 synthetic IID applications; 27.926% defaults. Seed 42. Stratified split: 30,000 train, 5,000 validation, 5,000 calibration, 10,000 test. StandardScaler and one-hot encoding fitted on training data. Ten raw inputs: monthly income, loan amount, term, annual rate, existing monthly debt, credit score, late payments, utilization, savings, employment. Derived features: EMI, debt-to-income ratio (DTI), loan-to-annual-income ratio. Audit group and outcome excluded from features. Select by validation ROC-AUC, calibrate frozen model with sigmoid on calibration data; choose threshold on same calibration partition using assumed FN:FP cost 5:1. Independent test not used for selection.

## 🟣 Model comparison
| model               |   validation_auc |   validation_ap |   training_seconds |
|:--------------------|-----------------:|----------------:|-------------------:|
| Logistic Regression |         0.798544 |        0.645899 |           0.138284 |
| CatBoost            |         0.797970 |        0.643212 |           3.257499 |
| XGBoost             |         0.797952 |        0.643224 |           1.251258 |
| LightGBM            |         0.795069 |        0.639944 |           0.859589 |
| Random Forest       |         0.793300 |        0.636221 |          14.341379 |

## 🟢 Independent test results
ROC-AUC 0.790659; AP 0.631791; Brier 0.153514; accuracy 60.65%; precision 40.40%; recall 86.00%; F1 54.97%. Threshold 0.17. TN 3663, FP 3544, FN 391, TP 2402. High false-positive burden: 49.17% of non-defaults flagged. Model selection is not evidence of superiority on real data.

![ROC](charts/roc.png)

## Business scenarios (recorded API outputs)
| scenario   |     pd | risk_tier   |   monthly_emi |    dti |   illustrative_ecl |
|:-----------|-------:|:------------|--------------:|-------:|-------------------:|
| Baseline   | 0.1098 | Medium      |     8666.3321 | 0.2872 |         12351.7124 |
| Modified   | 0.0726 | Low         |     6933.0657 | 0.1326 |          6534.2532 |

PD falls from 10.98% to 7.26% in the modified scenario (33.87% relative reduction); not causal evidence. ECL example: 17% × 45% × ₹500,000 = ₹38,250. EAD approximated by loan principal; LGD fixed at 45% for predictions. Review threshold is separate from risk tiers (10%, 25%, 50%).

| risk_tier   |   applications |   mean_pd |     exposure |   illustrative_ecl |
|:------------|---------------:|----------:|-------------:|-------------------:|
| Low         |           2250 |      0.06 | 284254207.73 |         7855901.56 |
| Medium      |           3407 |      0.17 | 493710649.06 |        37906667.75 |
| High        |           2799 |      0.36 | 473036841.46 |        76952048.99 |
| Critical    |           1544 |      0.68 | 400680280.26 |       130586018.10 |

## Explainability and audit
Exact linear interventional SHAP in uncalibrated logit space using training reference mean; not calibrated probability contributions. Global permutation importance is distinct from SHAP. Random synthetic groups A/B are excluded from model inputs; audit is illustrative only. Threshold grid 0.05–0.95, cost = 5×FN + FP; test cost 5,499 assumed units.

## Application and API
Gradio: 12 tabs including reports and history. Eleven original screenshots supplied; reports ZIP is evidence for export, not a screenshot of tab 11. FastAPI: 12 business endpoints; OpenAPI/Swagger also available. X-API-Key required for business endpoints; health and schema public. History is in-memory shared demo state. Do not use real applicant data.

| Method | Path |
|---|---|
| GET | `/health` |
| POST | `/predict` |
| POST | `/predict/batch` |
| POST | `/what-if` |
| POST | `/explain` |
| POST | `/ecl` |
| GET | `/metrics` |
| GET | `/models` |
| GET | `/portfolio` |
| GET | `/fairness` |
| POST | `/threshold` |
| GET | `/history` |

## Reproduce in Google Colab (CPU)
Place the supplied ZIP and scripts in `/content`. Use trusted model artifacts only (joblib deserialization executes code).
```bash
pip install numpy==2.4.6 pandas==2.2.3 scikit-learn==1.6.1 joblib==1.6.0 xgboost==3.4.1 catboost==1.2.10 lightgbm==4.6.0 matplotlib gradio==6.5.1 fastapi uvicorn httpx 'pydantic>=2,<3'
```
Optional retraining: `python CreditRisk_Phase1.py`. Existing ZIP is sufficient for inference. In Colab run `%run /content/CreditRisk_Phase2_Colourful.py` for UI. Run `python CreditRisk_Phase3.py --test-only` for automated tests and reports, or `%run /content/CreditRisk_Phase3.py` for tests and Swagger server. Set a private `CREDITRISK_API_KEY` environment variable or use generated key; never commit it. Rotate exposed keys. No manual Swagger tests required.

## Verified testing evidence
39/39 tests passed (16 functional including OpenAPI, 16 validation, 7 authentication). 10,000 reference predictions, max absolute error 3.33e-16. Mean 28.13 ms, p95 37.30 ms, 20 sequential in-process requests excluding network. Tests are not load, penetration or production certification. See `api_evidence/test_results.csv` and recorded JSON responses.

## Repository contents
- Phase 1, 2 and 3 scripts and original trained-model ZIP
- `charts/`: eight original evaluation charts
- `screenshots/`: eleven original Gradio screenshots
- `api_evidence/`: automated test results and response JSONs
- `CreditRisk_Full_Report.html`: standalone recruiter report

## Original work proof

<details><summary>Executive dashboard</summary>

![Executive dashboard](screenshots/Project-5.1.png)

</details>

<details><summary>Individual assessment</summary>

![Individual assessment](screenshots/Project-5.2.png)

</details>

<details><summary>Batch assessment</summary>

![Batch assessment](screenshots/Project-5.3.png)

</details>

<details><summary>Risk segmentation</summary>

![Risk segmentation](screenshots/Project-5.4.png)

</details>

<details><summary>Expected credit loss</summary>

![Expected credit loss](screenshots/Project-5.5.png)

</details>

<details><summary>What-if analysis</summary>

![What-if analysis](screenshots/Project-5.6.png)

</details>

<details><summary>Explainable AI</summary>

![Explainable AI](screenshots/Project-5.7.png)

</details>

<details><summary>Model comparison</summary>

![Model comparison](screenshots/Project-5.8.png)

</details>

<details><summary>Portfolio and fairness</summary>

![Portfolio and fairness](screenshots/Project-5.9.png)

</details>

<details><summary>Threshold optimization</summary>

![Threshold optimization](screenshots/Project-5.10.png)

</details>

<details><summary>Prediction history</summary>

![Prediction history](screenshots/Project-5.11.png)

</details>

## Limitations and future work
Synthetic labels generated from assumed risk mechanism; no real lending validation, temporal holdout, external validation, drift or regulatory certification. Random audit groups cannot establish real-world fairness. ECL is not IFRS 9 compliant. Cost ratio assumed. High false-positive rate requires human review. SHAP is noncausal. Public Gradio link and shared history unsuitable for confidential data. Future work: authorized real data, temporal validation, independent calibration/threshold sets, fairness governance, private deployment, monitoring, persistent audit logs, load/security tests, compact full-width UI. No claim of bank deployment or realized financial savings.
