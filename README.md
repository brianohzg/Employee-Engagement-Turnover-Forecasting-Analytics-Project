# Employee-Engagement-Turnover-Forecasting-Analytics-Project
A real-world people-analytics project on a multinational organisation's HR data, completed in the Business Analytics Practice semester of my Master's programme. It combines statistical testing, driver regression, machine-learning classification, time-series forecasting and text analytics (including a large language model) to find where voluntary turnover risk sits, why engagement fell, and what HR should do before the next engagement survey.

---

## Disclaimer
This project was developed using company-sponsored data as part of an academic practice module.
- **No confidential data is shared.** The original dataset, full report and presentation cannot be published due to confidentiality agreements.
- **The sponsoring organisation is anonymised.** Its name, brands, business-line names and internal codes have been removed or replaced with generic descriptions.
- **Team members are not named.** This was a five-person group project. This README describes the overall project and highlights my own contribution.
- **Charts are redacted.** Charts are taken from the project report. Any chart showing logos, brand names or internal region and business-line codes was removed or relabelled.
- **Figures are for illustration.** Numbers are reported at an aggregated level only and some are rounded. They should not be used to infer anything about any individual, team or organisation.
- **Findings are associations, not causal proof.** See [Limitations](#limitations) before drawing conclusions.

## Data Privacy Note
To comply with the organisation's data governance standards:
- **Anonymisation:** Employee identifiers were masked before analysis. No row-level data leaves the project environment.
- **Redaction:** Company names, brand names, logos and proprietary metrics were removed or replaced with generalised placeholders.
- **Comment handling:** Free-text survey comments were analysed only within the project environment and are not published here. Only aggregated topic statistics are shown.
- **Aggregated outputs only:** Only aggregated statistics, model metrics and methodology are shown here. No individual risk scores are published.
- **Ethical model use:** The turnover-risk model was designed only to prompt supportive check-ins. It must never feed ratings, promotion or termination decisions.

---

## Competency Showcase
This project demonstrated:
- **Technical skills:** Hypothesis testing (paired, Welch and independent t-tests, ANOVA, chi-square, non-parametric tests), multiple linear regression, logistic regression, decision tree, random forest, neural network (MLP), cross-validation and hyper-parameter tuning, class-imbalance handling (SMOTE, balanced class weights), time-series forecasting (moving average, exponential smoothing, Holt, ARIMA), text analytics (TF-IDF, NMF topic modelling, text classification, LLM-based tagging), leakage-free data design, and scenario forecasting.
- **Tools:** Python (pandas, scikit-learn, statsmodels, pmdarima), Excel, a large language model (Claude) for comment classification, Word, PowerPoint.
- **Business impact:** Retention-risk targeting, workforce planning forecasts, HR action planning with owners and KPIs, ethical AI guardrails, and data storytelling for senior stakeholders.

### Note
To keep this README readable, it does not cover every material, step and document in the actual project. Other work completed includes:
- Project proposal with SMART business objectives and technical acceptance criteria
- Gantt chart, burndown tracking and effort estimates (53 person-days over five weeks)
- Project risk register with mitigations
- Data-quality framework and data dictionary
- Full project report (80+ pages) with statistical appendices
- Presentation slides for the sponsoring organisation's HR team

**Project schedule (4 phases, 53 person-days):**

  <img width="900" alt="Project Gantt chart" src="images/project_gantt.png" />

---

## Repository Structure
```
.
├── images/      # Redacted charts from the project report
├── prompts/
│   └── llm_prompt_v4_2026_comments.md     # LLM topic and sentiment classification prompt (genericised)
├── notebooks/
│   ├── Turnover_ARIMA_Forecasting.ipynb   # Time-series data prep, ARIMA selection and 2027 forecast
│   ├── classification/                    # 12 notebooks: cohort, model training, evaluation, calibration, business value
│   └── text_analytics/
│       └── Text_Analytics_NMF_and_LLM_Tagging.ipynb   # Text cleaning, NMF themes, TF-IDF vs LLM, human audit, topics vs leaving
└── README.md
```
The dataset, full report and slides are not included for confidentiality reasons.

## Overview
The organisation is a multinational consultancy with roughly 10,000 regular employees across several regions and business lines. Its people are its product, so every voluntary exit puts client relationships and project knowledge at risk.

The project joined three data sources (a monthly workforce and turnover extract, a 2024 engagement survey and a 2026 engagement survey) into one leakage-free analytical dataset. It then used five analytical methods to answer one question with a fixed deadline: **where should limited retention budget and manager time go before the next engagement survey in January 2027?**

## Business Problem
- **High voluntary turnover:** 16.4% over the rolling 12 months to August 2026, or about 140 voluntary exits a month.
- **Uneven risk:** Exits are not spread evenly across regions, business lines or career stages, so a uniform retention programme wastes budget.
- **Falling engagement, cause unclear:** For the same 3,761 employees, the engagement score fell from 71.0 to 66.3 between surveys.
- **Lost visibility:** The 2026 survey kept only 6 of the 24 driver questions, and the response rate fell from 80.5% to 49.0%.
- **No forward view:** HR had no early estimate of the next engagement score or of 2027 turnover for hiring and retention planning.

## Business Objectives
Each objective was tied to a technical method and a pass bar that was fixed **before** results were read.

| # | Business Objective | Technical Approach | Technical Pass Bar |
| --- | --- | --- | --- |
| 1 | Locate turnover risk | Compare exit rates by group, then adjust with logistic regression | Odds-ratio 95% CI excludes 1 |
| 2 | Explain the engagement decline | Test the drop, model its drivers, read the comments | Driver model adjusted R² ≥ 0.5 |
| 3 | Target limited resources | Score each employee's exit risk and rank segments | AUC ≥ 0.65 and top-20% lift ≥ 1.5 |
| 4 | Forecast 2027 | Test forecast methods on held-out months and build score scenarios | Lowest hold-out error, beats naive forecast |

## Technical Approach & Deliverables

| Deliverable | What It Does | Business Value |
| --- | --- | --- |
| Integrated, leakage-free dataset | Cleans and joins workforce data, two survey waves and comments on employee ID. Fixes tenure and age at a 31 Aug 2025 snapshot to prevent target leakage. | A reliable, re-runnable foundation for every downstream analysis. |
| Engagement analysis | Paired and group hypothesis tests, plus driver regressions, including a regression on change scores. | Moves HR from intuition to evidence on what drove the engagement fall. |
| Turnover risk model | Four classifiers compared with cross-validation, then current employees scored with a calibrated ensemble. | A ranked short list that finds 1.7× the leavers of a random list. |
| 2027 turnover forecast | Five forecasting methods and two benchmarks tested on hold-out months, with ARIMA selected and refitted. | A 2027 exit forecast with 80% and 95% ranges for workforce planning. |
| Text analytics insights | 5,800+ comments tagged by topic and tone with an LLM, validated against a human coder, plus NMF theme discovery. | Surfaces issues the shortened survey no longer measures. |
| HR action plan | Prioritised actions with owners, KPIs, monitoring triggers and ethical guardrails. | Turns analysis into accountable action before the next survey. |

## Tools & Methods
- **Python (pandas, scikit-learn, statsmodels, pmdarima, matplotlib):** Data integration, statistical testing, regression, classification (scikit-learn), ARIMA forecasting, TF-IDF and NMF text modelling, and a scripted pipeline that re-runs on new HR snapshots
- **Excel:** Transparent forecasting workings (moving average, exponential smoothing, Holt, trend regression) and error calculations
- **Large language model (Claude):** Prompt-engineered comment classification into topics and tone, returning a verbatim evidence phrase
- **NLTK:** Snowball stemming for the TF-IDF text pipeline
- **MS Word:** Project proposal and full report
- **MS PowerPoint:** Stakeholder presentation

## Dataset
- **Dataset not shared due to confidentiality.**
- **Description:** An organisation-sourced HR dataset of about 13,800 employee records with 100+ columns. It covers employee demographics and organisation fields, monthly turnover from Jan 2025 to Aug 2026, two engagement survey waves (Sep 2024: 24 drivers, 80.5% response; Jan 2026: 6 drivers, 49.0% response), performance ratings and free-text comments.
- **Data preparation:**
  - Standardised inconsistent formats and labels (2,639 rows)
  - Treated rehires as leavers, and imputed and flagged invalid ages
  - Aligned the six driver questions common to both survey waves
  - Recomputed tenure and age at a fixed snapshot date to prevent target leakage
  - Coded comments and masked names for privacy
- **Analytics-ready outputs:**
  - 10,293-employee model cohort at 31 Aug 2025 (15.4% left voluntarily within 12 months)
  - 3,761 paired respondents across both survey waves
  - 5,823 usable comments
  - 19 monthly turnover rates

## Analytical Methods and Steps

### 1. Exploratory Analysis & Logistic Regression: Where is the risk?
- Exit rates were compared across tenure, age, region and business line with chi-square tests (p < 0.001).
- **Career stage drives the gap:** 19.8% exit rate at 0–1 year tenure compared with 3.6% at 20+ years, and 23.0% for ages 25–29 compared with 8.0% for ages 55–59.
- A logistic regression held these factors constant. One region (OR 1.31) and one core business line (OR 1.17) stayed significantly riskier.
- **Masked risk:** Managers leave at a raw rate close to professionals, yet carry 2.5× the odds once age and tenure are held constant.

### 2. Hypothesis Testing & Driver Regression: Why did engagement fall?
- **Paired t-test:** Engagement fell 4.7 points (t = −14.0, p < 0.001, 95% CI −5.3 to −4.0). Welch's t-test was used wherever Levene's test rejected equal variances.
- **Six-driver multiple linear regression:** R² of 0.64 (2024) and 0.68 (2026), with all drivers p < 0.001 and all VIF < 2.6.
- **Change-score regression:** Driver changes explain 2.1 of the 4.7-point fall. **Growth (−0.65) and Leadership (−0.58)** contribute the most.
- **Interaction tests:** Leadership matters more in some regions (slope 0.21 compared with 0.13, p < 0.001).
- **Early warning:** Voluntary leavers already scored 5.2 points below stayers a year before they left.

  <img width="850" alt="Driver effects on engagement and decomposition of the 4.7-point drop" src="images/engagement_driver_effects.png" />

- **Assumption checks:** residuals vs fitted and Normal Q-Q plot for the 2026 driver model.

  <img width="700" alt="Regression residual checks" src="images/regression_residual_checks.png" />

### 3. Classification: Who is at risk?

**Notebooks** ([notebooks/classification](notebooks/classification), Python: scikit-learn, SciPy, pandas, matplotlib; outputs cleared, business-line names genericised):

| Notebook | What It Does |
| --- | --- |
| [01_Cohort_and_Feature_Encoding](notebooks/classification/01_Cohort_and_Feature_Encoding.ipynb) | Builds the leakage-free 31 Aug 2025 snapshot cohort and encodes the 19 inputs |
| [02_Model_Training_and_Tuning](notebooks/classification/02_Model_Training_and_Tuning.ipynb) | Stratified split, 5-fold CV tuning of logistic regression, decision tree, random forest and MLP (SMOTE inside folds) |
| [03_Confusion_Matrices](notebooks/classification/03_Confusion_Matrices.ipynb) | Test-set confusion matrices, recall and precision at a 0.5 cut-off |
| [04_Logistic_Odds_Ratios](notebooks/classification/04_Logistic_Odds_Ratios.ipynb) | Explanatory logistic model: adjusted odds ratios with 95% CIs |
| [05_Random_Forest_Importance](notebooks/classification/05_Random_Forest_Importance.ipynb) | Permutation importance (drop in AUC when each feature is shuffled) |
| [06_Shortlist_Lift](notebooks/classification/06_Shortlist_Lift.ipynb) | Gains and lift of the risk-ranked short list against a random list |
| [07_Current_Workforce_Projection](notebooks/classification/07_Current_Workforce_Projection.ipynb) | Refits and scores the current workforce to estimate expected exits by segment |
| [08_Model_Targets_and_Business_Value](notebooks/classification/08_Model_Targets_and_Business_Value.ipynb) | Checks pass bars (AUC, recall, precision, lift) and estimates exits prevented and manager hours saved |
| [09_Forward_Temporal_Validation](notebooks/classification/09_Forward_Temporal_Validation.ipynb) | Out-of-time check: trains on Sep 2025 to Feb 2026 outcomes and tests on Mar to Aug 2026 |
| [10_PR_AUC_and_Average_Precision](notebooks/classification/10_PR_AUC_and_Average_Precision.ipynb) | Precision-recall curves and average precision under class imbalance |
| [11_Probability_Calibration](notebooks/classification/11_Probability_Calibration.ipynb) | Calibration curve, Brier score, calibration intercept and slope, subgroup checks |
| [12_Paired_Model_Comparison](notebooks/classification/12_Paired_Model_Comparison.ipynb) | Paired bootstrap comparison of model AUCs on the same employees |

- **Leakage-free snapshot design:** Predictors come from the 2024 survey, 2024 rating and organisation fields at 31 Aug 2025. The outcome is voluntary exit over the next 12 months.
- **Evaluation protocol:** Stratified 70/30 split (7,205 train / 3,088 test). Hyper-parameters were chosen on 5-fold CV AUC, encoding, scaling and SMOTE were learned inside folds only, and the test set was used once.

| Model | Over-fitting Control | Final Setting | Test Recall | Test Precision |
| --- | --- | --- | --- | --- |
| Random forest | Bagging, leaf-size limit, balanced weights | 300 trees, min leaf 20 | 63% | 24% |
| Logistic regression | L2 penalty, balanced weights | L2, C = 1 | 66% | 22% |
| Neural network (MLP) | L2, early stopping, SMOTE in training folds | 16 units, α = 0.01 | 49% | 23% |
| Decision tree | Depth cap, min leaf size, balanced weights | Depth 4, min leaf 50 | 73% | 20% |

**Model comparison (5-fold CV AUC) and hold-out ROC curves:**

  <img width="850" alt="Model comparison and ROC curves" src="images/model_comparison_roc.png" />

**Confusion matrices on the test set (0.5 cut-off):**

  <img width="800" alt="Confusion matrices" src="images/confusion_matrices.png" />

- Random forest ranked best, but three models were statistically tied at AUC 0.67–0.69 (Hanley–McNeil margin about ±0.03).
- **Honest AUC:** An earlier draft scored far higher only because of tenure and age leakage. That was caught, fixed and documented.
- Final scoring averages calibrated logistic regression and random forest probabilities.

**Gains curve and probability calibration:**

  <img width="450" alt="Hold-out gains curve" src="images/gains_curve.png" />
  <img width="450" alt="Calibration curve" src="images/calibration_curve.png" />

### 4. Time-Series Forecasting: How many will leave in 2027? *(my lead area)*
- File: [Turnover_ARIMA_Forecasting.ipynb](notebooks/Turnover_ARIMA_Forecasting.ipynb) (Python: pandas, statsmodels, pmdarima, matplotlib). Outputs are cleared and the dataset path is a placeholder.
- **Pipeline:** inclusion and exclusion rules for leavers, monthly series built from month-end active flags (rehires counted once), a breakdown scorecard (Poisson noise, chi-square rate test and dispersion index) to choose the business-line split, an ARIMA order grid with degenerate models flagged, and 5,000 simulated paths for the 2027 annual rate.
- **Series diagnostics:** No significant trend (slope −0.023 points a month, p = 0.26). The series is stationary (ADF p = 0.012, KPSS p > 0.10) and has no significant autocorrelation, but it shows a recurring **June–August peak**.

  <img width="750" alt="ACF and PACF of the monthly turnover rate" src="images/acf_pacf.png" />
- **Method selection under a data constraint:** With only 19 months of data, seasonal decomposition, seasonal dummies, Holt-Winters and SARIMA could not be estimated reliably. Instead, five methods plus naive and seasonal-naive benchmarks were tested on a blind hold-out: trained Feb 2025 to Apr 2026, tested May to Aug 2026.

| Method | MAD | MAPD (%) | MSE | RMSE |
| --- | --- | --- | --- | --- |
| ARIMA | 0.308 | 18.6 | 0.122 | 0.350 |
| Moving average (6 months) | 0.308 | 17.0 | 0.173 | 0.416 |
| Moving average (4 months) | 0.310 | 16.9 | 0.184 | 0.429 |
| Linear trend regression | 0.376 | 20.7 | 0.257 | 0.507 |
| Simple exponential smoothing (= naive) | 0.469 | 27.4 | 0.319 | 0.565 |
| Holt's trend | 0.612 | 36.2 | 0.516 | 0.719 |
| *Seasonal naive (benchmark only)* | *0.176* | *11.5* | *0.035* | *0.187* |

  <img width="800" alt="Forecast methods against actual rate on hold-out months" src="images/forecast_method_holdout.png" />

- **Final model:** ARIMA(0,0,1) refitted on all 19 months, chosen on AIC (12.2 compared with 16.0). Residuals passed Ljung-Box (p = 0.61 at 3 lags, 0.82 at 6 lags).

  <img width="800" alt="ARIMA residual diagnostics" src="images/arima_residuals.png" />
- A top-down business-line split (MAD 0.386) beat bottom-up (0.393) and was selected.
- **Monitoring:** A monthly alert line at 1.91% signals that the turnover level has shifted.

**ARIMA(0,0,1) forecast to December 2027 with 80% and 95% prediction intervals:**

  <img width="850" alt="ARIMA forecast to December 2027" src="images/arima_forecast_2027.png" />

### 5. Text Analytics: What are employees actually saying?
- File: [Text_Analytics_NMF_and_LLM_Tagging.ipynb](notebooks/text_analytics/Text_Analytics_NMF_and_LLM_Tagging.ipynb) (Python: scikit-learn, NLTK, statsmodels, SciPy). Outputs are cleared and the organisation, brands and internal systems are genericised.
- Prompt: [llm_prompt_v4_2026_comments.md](prompts/llm_prompt_v4_2026_comments.md), covering sentiment with confidence, 20 topic definitions, and a confidence score and verbatim evidence phrase for each topic.
- **Seven-step workflow:** data preparation, text cleaning (contraction expansion, a custom stopword list that keeps negations, stemming), NMF theme discovery with a stability check, TF-IDF vs LLM classifier selection on a dev and test split with bootstrap intervals, validation (blind human audit with Cohen's kappa, fairness by group, a survey-score sanity check), 2024 vs 2026 topic comparison, and topic links to voluntary exit with adjusted odds ratios and Benjamini–Hochberg correction.
- **Two-branch pipeline:** NMF on TF-IDF discovers new themes, and supervised tagging enables comparison across years.

  <img width="600" alt="Text analytics workflow" src="images/text_analytics_workflow.png" />
- **Theme discovery:** Five stable NMF themes (stability ≥ 0.84) fall outside the organisation's existing 20-topic taxonomy: too many emails and reporting, outdated processes and red tape, silos between group companies, layers of management, and a compressed-work-week scheme.

  <img width="900" alt="NMF themes in 2024 comments" src="images/nmf_themes.png" />
- **Classifier selection:** A TF-IDF logistic-regression classifier was compared with a prompted LLM. The LLM was chosen because it transfers across question wordings, needs no labelled data and agrees far better with a blind human coder (Cohen's κ 0.78 compared with 0.55). Final metrics: precision 0.72, recall 0.67, F1 0.70.
- **Fairness and validity checks:** 7 of 8 topics are valid, with similar F1 for women and men.

  <img width="750" alt="F1 by topic: LLM vs TF-IDF classifier" src="images/llm_vs_tfidf_f1.png" />

**Topic prevalence, 2024 vs 2026, and which topics were linked to leaving:**

  <img width="750" alt="Topic prevalence 2024 vs 2026" src="images/topic_prevalence.png" />
  <img width="750" alt="Odds of leaving by comment topic" src="images/topic_turnover_odds.png" />

## Results & Recommendations

### Key Insights
1. **Turnover is a steady level, not a rising trend.** It is stationary at about 1.46% a month, and voluntary turnover is forecast at **about 17.5% in 2027** (80% range 15.4% to 19.6%), or roughly 1,700 to 1,800 exits.
2. **Risk sits with early-career staff** in one region and one core business line. Five early-career segments make up 39% of staff but 52% of expected exits.
3. **Growth and Leadership drive the measurable engagement fall.** The January 2027 engagement score is projected at **about 65** (range 64–67.5).
4. **Two issues sit outside the survey.** Total rewards became the top comment topic (+8.5 pp), and staff who raised culture and brand-integration concerns had 1.5× the odds of leaving.
5. **Engagement warns for groups, not individuals.** Survey drivers and comment topics add almost nothing to ranking an individual once career stage is known.

### Business Impact
| Impact | Estimate |
| --- | --- |
| Leavers found by the risk-ranked list | 1.7× those found by a random list of the same size |
| Exits prevented by acting on the riskiest 10% | About 58, compared with about 30 for a random 10%* |
| Manager time saved for the same result | About 920 hours (about 115 working days) |
| Additional saving compared with a random list | About S$280k for every S$10k cost per exit* |

\*Planning assumptions (a one-fifth cut in exit probability and the cost per exit), not trial results.

### Recommended Action Plan
| Priority | Action | Owner | How We Will Know |
| --- | --- | --- | --- |
| 1 | **Career growth & pathing:** career-path and mobility conversations for staff with under 4 years' tenure in the highest-risk segments | HR + line managers | Growth score, internal moves, segment exits compared with forecast |
| 2 | **Leadership & communication:** visible two-way transformation updates in the highest-risk region and business line | Business and regional leaders | Leadership and Communication scores in the next survey |
| 3 | **Pay & workload review** for early-career staff | Total Rewards + business-line heads | New pay and workload items, comment share |
| 4 | **Redesign the next survey:** keep the 6 drivers, reinstate Belonging and Intent to Stay, add pay, workload and integration items | HR survey team | Repeated items, response rate by group |
| 5 | **Model-assisted early support:** each quarter, give line managers their own team's top-20% list as a prompt for supportive check-ins | HR Analytics + line managers | Hit rate against actual exits, fairness by gender, region and seniority |
| 6 | **Monitor exits** against the ARIMA baseline and review if exits exceed forecast for two consecutive months | HR Analytics | Monthly exits compared with forecast |

**Ethical guardrail:** About 3 in 4 people on the top-20% list will stay. Scores must never feed ratings, promotion or termination decisions. Access is limited to HR and the direct manager, and employees are told how the list is used.

## My Contribution
This was a five-person team project. I led:
- **Time-series forecasting (Section 4 above):** method selection under a 19-month data constraint, hold-out evaluation in Excel and Python, ARIMA modelling and diagnostics, the top-down vs bottom-up business-line forecast, and the 2027 turnover outlook with alert thresholds.
- **Outcomes and integrated conclusions:** synthesising the five analytical strands into one evidence-ranked view.
- **HR recommendations:** the prioritised action plan, owners, KPIs, monitoring triggers and ethical-use guardrails.
- **Project timeline and effort estimates:** the Gantt chart, burndown and effort-by-phase tracking.

## Limitations
These limitations should be considered when interpreting the findings:

| Limitation | Next Step |
| --- | --- |
| Association, not causation | Pilot the actions with a comparison group to measure the effect on exits |
| Only 6 of 24 drivers asked in 2026 | Restore Belonging, Intent to Stay and a larger driver set |
| Survey response fell from 80.5% to 49.0% | Investigate the decline and weight results to the invited population |
| Modest AUC (~0.69) from one cohort | Add pay, manager and at-hire data, and test a competing-risks survival model |
| Only 19 months of turnover history | Re-test seasonal ARIMA once 24+ months are available |
| Single human coder for text validation | Add a second blind coder to measure inter-coder agreement |

## Lessons Learnt
- Check the measurement date of every feature. Leakage inflated our first classification AUC.
- Set acceptance criteria before modelling, not after reading the results.
- Validate LLM output against a blind human coder, not only against existing labels.

## Modules Applied
| Module | Techniques Applied |
| --- | --- |
| Statistics in Action: Driving Data Insights | t-tests (paired, Welch), Wilcoxon, Mann-Whitney, McNemar, ANOVA with Tukey, Kruskal-Wallis, chi-square and Fisher tests, Cramér's V, Cohen's d, Cronbach's alpha, Holm correction |
| Data Analytics Process and Best Practices II | Data-quality framework, leakage-free snapshot design, missingness handling, reproducible scripted pipeline, project planning and risk management |
| Predictive Analytics: Insights of Trends and Irregularities | Multiple linear and logistic regression, decision tree, random forest, MLP neural network, cross-validation, gains and lift, time-series forecasting with hold-out testing, scenario forecasting |
| Text Analytics | Text preprocessing, TF-IDF, NMF topic modelling, supervised text classification, LLM prompt-based tagging, Cohen's kappa audit, fairness checks |

---
                                                       Thank you for reading!
