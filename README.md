# Data Storytelling & Statistical Validation — ApexPlanet Task 4

**ApexPlanet Software Pvt. Ltd. — Data Analytics Internship (Task 4 Capstone)**  
Synthesizing **Tasks 1, 2, and 3** (`₹139.40M` retail transaction ledger) into an executive data story backed by **hypothesis testing, T-tests, Chi-Square tests, 95% confidence intervals, statistical power analysis, an A/B testing blueprint, and an 18-slide corporate PowerPoint presentation**.

---

## 1. Project Overview
Across Tasks 1–3, we cleaned `1,000` retail orders, normalized them into a 3NF SQLite database, computed KPIs, built monthly retention cohorts, segmented `947` customers using RFM + K-Means (`Silhouette = 0.4336`), and deployed a 7-page Streamlit BI dashboard. **Task 4** bridges descriptive BI and executive decision-making by testing which observed patterns are statistically validated business signals versus random sample variation.

---

## 2. Business Problem
1. **Severe Retention Deficit:** `94.51%` of customers (`895 / 947`) buy only once (`5.49%` repeat customer rate).
2. **Dormant High-Spend Revenue:** `218` `At-Risk / Dormant` accounts hold **`₹44.89M` (`32.20%` of historical revenue)** and have been inactive for ~`290` days.
3. **Category, Geographic & Seasonal Gaps:** `Electronics` captures `36.43%` (`₹50.78M`) vs. `Fashion` (`14.23%`); `Patna` (`₹19.29M`) leads `Gaya` (`₹14.38M`) by `₹4.91M`; `Q3-2025` dips (`₹30.37M`) before rebounding in `Q4-2025` (`₹37.43M`).
4. **Checkout Governance & Decision Risk:** `ORD100050` collided across `9` orders, `13` orders lacked `City` (`₹1.54M`), `20` lacked `Age`, and leadership needed statistical validation before committing promo budgets.

---

## 3. Objectives
- Consolidate and reconcile all findings across Tasks 1, 2, and 3 without fabricating metrics.
- Distill `10` structured business insights and an `11`-section executive data story.
- Formulate and test `11` business hypotheses (`6` T-Tests, `5` Chi-Square tests) at $\alpha = 0.05$ with assumption checks, 95% CIs, effect sizes, and power diagnostics.
- Design a realistic A/B test plan anchored on our `5.49%` repeat baseline (plus a clearly labeled simulated demo).
- Deliver an executive 18-slide PowerPoint deck (`presentation/Task_4_Final_Presentation.pptx`) and a 7–10 minute stakeholder presentation script.

---

## 4. Technologies
- **Python 3.12**, **Pandas**, **NumPy** — Data reconciliation, cohort/RFM joins, aggregation
- **SciPy (`scipy.stats`)** & **Statsmodels** — Welch's & One-Sample T-Tests, Chi-Square Independence, Mann-Whitney U, Shapiro-Wilk, Levene's test, Wilson & $t$ CIs, Power analysis, Two-Proportion $Z$-Test
- **Matplotlib**, **Seaborn**, **Plotly** — 300 DPI statistical & business visuals
- **Jupyter Notebook (`nbformat` / `nbconvert`)** — 9 executed notebooks (`01`–`09`)
- **python-pptx** — Automated 18-slide 16:9 PowerPoint presentation
- **Streamlit** — Interactive Task 4 storytelling & statistical results viewer (`app.py`)
- **Git & GitHub** — Version control and portfolio delivery

---

## 5. Dataset Description
- **Source:** `data/raw/ApexPlanet_DataAnalytics_Dataset.xlsx` (`Sales_Dataset`, `1,000` rows × `12` raw columns)
- **Window:** `2025-01-01` to `2026-01-01` (`995` orders in 2025; `5` orders on `2026-01-01`)
- **Validated Statistical Dataset:** `data/processed/statistical_test_dataset.csv` (`1,000` rows × `37` columns, `0` missing values, `0` exact duplicates, `0` arithmetic mismatches)
- **Products (`6`) & Categories (`5`):** `Electronics` (`Laptop`, `Mobile`), `Education` (`Book`), `Grocery` (`Rice`), `Furniture` (`Chair`), `Fashion` (`Shoes`)
- **Cities (`8` + `Unknown`):** `Patna`, `Kolkata`, `Mumbai`, `Hyderabad`, `Delhi`, `Bengaluru`, `Gaya`, `Pune`, plus `13` `"Unknown"` rows preserved via `City_Was_Missing`.

---

## 6. Analysis Methodology
1. **Cross-Task Audit (Day 1):** Verified `₹139,399,439.65` revenue alignment across Tasks 1–3; standardized `"Unknown"` city handling.
2. **Storytelling & Insights (Days 2–5):** Defined business problem/audience, consolidated metrics, authored 10 structured insights and `business_data_story.md`.
3. **Assumption Testing (Days 6–7):** Shapiro-Wilk (`W=0.9064, p=2.79e-24`) confirmed right-skewed `Total_Sales`; Levene's test verified variances (`p >= 0.24`); group sizes $n \ge 105$ justified CLT + **Welch's T-Test** + **Mann-Whitney U** robustness checks.
4. **Validation & Experimentation (Days 8–12):** Executed 6 T-Tests, 5 Chi-Square tests (`100%` cells $\ge 5$), 95% $t$/Wilson/10k-bootstrap CIs, achieved power analysis, and an A/B blueprint.

---

## 7. KPI Definitions
| KPI | Formula | Verified Value |
| :--- | :--- | :---: |
| **Total Revenue** | $\sum \text{Total\_Sales}$ | **₹139,399,439.65** |
| **Average Order Value (AOV)** | $\text{Total Revenue} / \text{Count Distinct}(\text{Order\_ID})$ | **₹139,399.44** |
| **Repeat Customer Rate** | $(\text{Customers with } \ge 2 \text{ Orders} / \text{Unique Customers}) \times 100$ | **5.49%** (`52 / 947`) |
| **ARPC** | $\text{Total Revenue} / \text{Unique Customers}$ | **₹147,201.10** |
| **Average Basket Size** | $\sum \text{Quantity} / \text{Count Distinct}(\text{Order\_ID})$ | **5.43 units/order** |

*(Conversion Rate and Gross Margin are excluded because web session and COGS columns are absent from the source ledger.)*

---

## 8. Business Insights
- **Retention Bottleneck:** `94.51%` one-time buyers keep ARPC (`₹147.2K`) nearly flat against AOV (`₹139.4K`).
- **Dormant & Recent RFM Pools (`56.68%` of Revenue):** `At-Risk / Dormant` (`218` buyers, `₹44.89M`, `32.20%`) and `Big-Ticket Recent` (`135` buyers, `₹34.13M`, `24.48%`).
- **SKU-Driven Category Leadership:** `Electronics` leads (`36.43%`) because it has `2` SKUs (`Laptop`, `Mobile`), whereas lagging categories have `1` SKU each.
- **Regional & Seasonal Gaps:** `Patna` (`₹19.29M`) beats `Gaya` (`₹14.38M`) by `₹4.91M`; `Bengaluru` leads AOV (`₹153.88K`); `Q3` dips (`₹30.37M`) before `Q4` surges (`₹37.43M`).

---

## 9. Hypothesis Testing
Eleven formal tests (`H-T1`–`H-T6` and `H-C1`–`H-C5`) evaluated at $\alpha = 0.05$:
- Full definitions & plan: [hypothesis_definitions.md](reports/hypothesis_definitions.md) | [hypothesis_testing_plan.md](reports/hypothesis_testing_plan.md)
- A/B blueprint & labeled simulation: [ab_testing_report.md](reports/ab_testing_report.md) (`451` customers/arm required to detect `+5 pp` lift from `5.49%` baseline at `80%` power).

---

## 10. T-Test Results
| ID | Comparison | $n_1 / n_2$ | Mean Diff (₹) | $t$ | $p$-value | Cohen's $d$ | Result ($\alpha=0.05$) |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| **H-T6** | National AOV vs. ₹125K Target (1-Sample) | 1,000 | +14,399.44 | 3.9908 | **0.000071** | 0.1262 | **Reject $H_0$ (Sig.)** |
| **H-T1** | Repeat vs. One-Time Buyer Order Value | 105 / 895 | +16,353.93 | 1.3000 | 0.1960 | 0.1434 | Fail to Reject $H_0$ |
| **H-T2** | Q4-2025 vs. Q3-2025 Order Value | 259 / 237 | +16,348.59 | 1.6126 | 0.1075 | 0.1448 | Fail to Reject $H_0$ |
| **H-T3** | Weekday vs. Weekend Order Value | 712 / 288 | +8,660.65 | 1.0911 | 0.2757 | 0.0759 | Fail to Reject $H_0$ |
| **H-T4** | Electronics vs. Non-Electronics Order Value | 354 / 646 | +6,258.33 | 0.8179 | 0.4137 | 0.0548 | Fail to Reject $H_0$ |
| **H-T5** | Tier-1 Metro vs. Tier-2 City Order Value | 735 / 252 | +8,159.30 | 1.0269 | 0.3050 | 0.0718 | Fail to Reject $H_0$ |

---

## 11. Chi-Square Results
| ID | Categorical Pair | $n$ | $\chi^2$ | DOF | $p$-value | Cramér's $V$ | Min Expected | Conclusion |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **H-C1** | `Gender` × `Category` | 1,000 | 9.0936 | 4 | 0.0588 | 0.0954 | 74.82 | Independent |
| **H-C2** | `City_Tier` × `Category` | 987 | 2.2436 | 4 | 0.6911 | 0.0477 | 38.81 | Independent |
| **H-C3** | `Age_Group` × `Category` | 1,000 | 10.5361 | 16 | 0.8372 | 0.0513 | 24.17 | Independent |
| **H-C4** | `Quarter_2025` × `Sales_Tier` | 995 | 7.9443 | 9 | 0.5398 | 0.0516 | 25.72 | Independent |
| **H-C5** | `Customer_Type` × `Sales_Tier` | 1,000 | 2.2107 | 3 | 0.5298 | 0.0470 | 11.45 | Independent |

*(100% of contingency cells satisfied expected frequency $\ge 5$.)*

---

## 12. Confidence Intervals
- **National AOV:** `₹139,399.44` | 95% $t$-CI: `[₹132,319.00, ₹146,479.88]` | 95% Bootstrap CI: `[₹132,423.00, ₹146,215.13]`
- **Average Basket Size:** `5.43` units | 95% CI: `[5.26, 5.61]`
- **Repeat Customer Rate:** `5.49%` | 95% Wilson CI: **`[4.21%, 7.13%]`**
- **City Extremes:** `Bengaluru` `₹153,882` `[₹131.1K, ₹176.7K]` vs. `Gaya` `₹122,913` `[₹104.4K, ₹141.4K]` (overlapping CIs confirm $p > 0.05$).

---

## 13. Business Recommendations
1. **Immediate (Days 1–30):** Launch an A/B-tested 30-day second-order trigger for `Big-Ticket Recent` (`135` buyers → `~₹3.76M` at 20% conversion) and enforce unique `Order_ID` + mandatory `City` validation in checkout.
2. **Short-Term (Days 31–60):** Deploy win-back incentives for `218` `At-Risk / Dormant` accounts (`~₹3.07M–₹4.53M` at 10% reactivation), create a VIP tier for `52` repeat buyers (`₹16.17M`), and drop unvalidated demographic/weekend promo cuts.
3. **Long-Term (Days 61–90+):** Replicate `Patna`'s playbook in `Gaya`, scale `Pune` (`~₹6.1M` upside), add SKUs in `Fashion` & `Furniture`, run Q3 mid-year campaigns, and instrument `COGS` & funnel telemetry.

---

## 14. Presentation Preview
- **Deck File:** [`presentation/Task_4_Final_Presentation.pptx`](presentation/Task_4_Final_Presentation.pptx) (`18` slides, 16:9 corporate slate/cyan design, embedded 300 DPI charts)
- **Video Walkthrough Script (7–10 min):** [`reports/linkedin_video_script.md`](reports/linkedin_video_script.md)
- **Embedded Charts (`visualizations/` & `assets/charts/`):** Category Revenue, Monthly Trajectory, RFM Segments, City Performance, T-Test 95% CIs, Chi-Square Heatmaps, City AOV CIs, and Simulated A/B Demo.

---

## 15. Installation Instructions
```bash
git clone <your-repo-url>
cd ApexPlanet-Task-4
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

---

## 16. How to Run the Project
```bash
# 1. Run Day 1 cross-task audit & Day 3 consolidation
python scripts/day01_review_previous_tasks.py
python scripts/day03_consolidate_analysis.py

# 2. Run Day 7 data validation & Days 8-11 statistical suite
python scripts/data_validation.py
python scripts/statistical_tests.py
python scripts/day11_ab_testing.py

# 3. Regenerate the 18-slide PowerPoint deck
python scripts/generate_presentation.py

# 4. Run full automated verification suite
python scripts/verify_all_deliverables.py

# 5. (Optional) Launch the interactive Task 4 viewer
streamlit run app.py
```
