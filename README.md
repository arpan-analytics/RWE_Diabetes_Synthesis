# RWE_Diabetes_Synthesis
Project Objective:  To transform published observational data from systematic reviews into a decision-ready analytical tool that allows clinical stakeholders to explore treatment effect sizes, evaluate study quality, and identify research gaps without manually parsing dense literature tables. 
Technical Implementation

    Data Sourcing & Preparation: Extracted observational study data from PubMed Central systematic reviews (PMC12417164 and PMC12686040) and standardised the datasets in Microsoft Excel.

    Data Modelling: Structured the analytical layer in Power BI Desktop using a Star Schema (Fact and Dimension tables) for clean filtering and query performance.

    Custom DAX Measures: Engineered domain-specific DAX calculations for:

        Patient cohort deduplication across overlapping study reports

        Sample-weighted effect size aggregation

        Risk-of-bias sensitivity analysis to test the robustness of findings

Tech Stack

    BI & Visualisation: Power BI Desktop

    Query & Calculations: DAX, Power Query

    Data Cleaning: Microsoft Excel

    Domain Standards: Real-World Evidence (RWE), Systematic Review Synthesis, Clinical Epidemiology
