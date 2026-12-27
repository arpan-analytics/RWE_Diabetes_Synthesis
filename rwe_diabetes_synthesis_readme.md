# Real-World Evidence (RWE) Synthesis: SGLT2i vs. GLP-1RA in Type 2 Diabetes

An interactive, three-page Power BI portfolio dashboard (`RWE_Diabetes_Synthesis_Portfolio.pbix`) synthesising real-world comparative effectiveness and safety data for **SGLT2 inhibitors (SGLT2i)** versus **GLP-1 receptor agonists (GLP-1RA)** in Type 2 Diabetes Mellitus.

---

## Project Objective

Published systematic reviews and meta-analyses contain rich observational data, but static tables make it difficult for clinical and HEOR (Health Economics and Outcomes Research) stakeholders to explore subgroup trends or test study-quality assumptions. 

This project transforms extracted literature data into an interactive, decision-ready analytical tool that allows users to:
- Explore comparative treatment effect sizes and statistical precision.
- Evaluate the impact of study quality through dynamic sensitivity analyses.
- Identify under-researched clinical outcomes and subpopulations.
- Trace every aggregated metric back to its original PubMed source.

---

## Dashboard Architecture

The Power BI report is organised into three focused analytical pages:

1. **Evidence Gap Map**
   - Visualises the volume and distribution of real-world evidence across clinical outcomes and patient subpopulations.
   - Highlights well-established therapeutic areas alongside critical research gaps.

2. **Forest Plots (95% Confidence Intervals)**
   - Displays comparative effect sizes (e.g., Hazard Ratios / Risk Ratios) with 95% confidence intervals across included observational studies.
   - Enables rapid visual assessment of treatment favourability (SGLT2i vs. GLP-1RA) and statistical precision.

3. **Study Audit & PubMed Traceability**
   - Provides a transparent, filterable audit trail of all underlying studies.
   - Links dashboard figures directly back to source PubMed Central records for verification and governance.

---

## Data Sources & Methodology

- **Source Literature:** Observational study data extracted from PubMed Central systematic reviews (`PMC12417164` and `PMC12686040`).
- **Data Preparation:** Raw extracted tables were cleaned, standardised, and validated in Microsoft Excel before ingestion into Power BI via Power Query.
- **Data Modelling:** Architected using a **Star Schema** (separating Fact tables for study outcomes from Dimension tables for studies, outcomes, subpopulations, and bias assessments) to ensure optimal DAX performance and clean cross-filtering.

---

## Key DAX Measures

Custom DAX calculations were engineered to handle clinical epidemiology requirements dynamically:

- **Patient Cohort Deduplication:** Prevents double-counting of patient populations across overlapping study reports and multiple outcome endpoints.
- **Sample-Weighted Effect Sizes:** Aggregates comparative treatment effects weighted by study sample size for more accurate summary estimates.
- **Risk-of-Bias Sensitivity Analysis:** Dynamically recalculates summary metrics when filtering out high-risk-of-bias studies to test the robustness of clinical conclusions.

---

## How to Use

1. Clone or download this repository.
2. Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
3. Open `RWE_Diabetes_Synthesis_Portfolio.pbix`.
4. Use the page navigation tabs and interactive slicers (e.g., Outcome, Risk of Bias, Subpopulation) to explore the evidence synthesis.

---

## Repository Structure

```text
├── RWE_Diabetes_Synthesis_Portfolio.pbix   # Main Power BI Desktop dashboard file
├── README.md                               # Project documentation
└── assets/                                 # (Optional) Dashboard screenshots for preview
```

---

## Tech Stack & Competencies

- **BI & Visualisation:** Power BI Desktop
- **Data Modelling & Logic:** Star Schema, DAX, Power Query (M)
- **Data Cleaning:** Microsoft Excel
- **Domain Expertise:** Real-World Evidence (RWE), Systematic Review Synthesis, Clinical Epidemiology, HEOR

---

## Disclaimer

*This dashboard is a portfolio project built for educational and demonstration purposes using publicly available systematic review data. It is not intended to provide medical advice or replace clinical judgement.*