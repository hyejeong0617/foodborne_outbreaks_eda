# Foodborne Disease Outbreak Analysis

**CDC foodborne outbreak surveillance (1998–2015) · Exploratory Data Analysis · SQL · Entity Normalisation · Streamlit**

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://cdcfoodborneoutbreakseda.streamlit.app/)
[![Notebook validation](https://github.com/hyejeong0617/foodborne_outbreaks_eda/actions/workflows/validate_outbreak_notebooks.yml/badge.svg)](https://github.com/hyejeong0617/foodborne_outbreaks_eda/actions/workflows/validate_outbreak_notebooks.yml)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)

**[Explore the interactive dashboard](https://cdcfoodborneoutbreakseda.streamlit.app/)** · **[Notebook validation workflow](https://github.com/hyejeong0617/foodborne_outbreaks_eda/actions/workflows/validate_outbreak_notebooks.yml)** · **[View the data source](https://www.kaggle.com/datasets/cdc/foodborne-diseases)**

## At a glance

**Research question:** What changes when foodborne disease surveillance is viewed through *outbreak frequency*, *illness burden*, and *reported clinical severity* rather than any single ranking?

This project analyses **18,839 distinct source records** in the available CDC FDOSS-derived dataset (1998–2015). It combines pandas-based cleaning, domain-informed grouping of free-text food/pathogen labels, exploratory analysis, SQLite queries, and a four-section Streamlit data story.

The goal is not to predict individual illness or assign causal risk. It is to show how careful data preparation, denominator selection, and appropriate visualisation affect the interpretation of public-health surveillance patterns.

| Portfolio evidence | What the project demonstrates |
|---|---|
| Data integrity | Source-record reconciliation; explicit handling of unknown categories and missing clinical outcomes |
| Scientific analysis | Temporal trends, pathogen burden, food–pathogen associations, and differences across outbreak settings |
| SQL | SQLite aggregation, multi-column grouping, and outcome-specific ratio calculations (Q1–Q12) |
| Communication | A focused, interactive Streamlit dashboard with accessible light styling and contextual interpretation |
| Reproducibility | Local NB1→NB2 reconstruction matched the canonical dataset across 18,839 records and 12 columns; NB3/NB4 were also re-executed |

## Explore the dashboard

**[Launch the dashboard](https://cdcfoodborneoutbreakseda.streamlit.app/)**

The final portfolio interface is organised around four questions. The year filter updates the visible metrics and figures; selected secondary analyses are available in expandable sections.

| Section | Question | Visual evidence |
|---|---|---|
| **01 · The big picture** | What do 18 years of reported outbreaks reveal? | Annual outbreak counts; optional monthly seasonality |
| **02 · Pathogen burden** | Which pathogens contribute the greatest reported disease burden? | Ranking by illnesses or hospitalisations; hospitalization ratios for selected pathogens |
| **03 · Food & pathogen links** | Which identified food vehicles and pathogens are reported together? | Food frequency; leading food–pathogen combinations by events or illnesses |
| **04 · Where outbreaks happen** | How does the observed burden differ by venue? | Mean illnesses per outbreak; optional hospitalization ratios by setting |

Rather than crowding each view with every analysis, the dashboard foregrounds one question and a small number of interpretable figures. **The deeper EDA and SQL work remains in the notebooks.**

## Selected findings & interpretation

- **Trend and seasonality:** Reported outbreak counts change considerably across 1998–2015; monthly summaries offer a second view. Changes in reporting do **not**, by themselves, establish changes in individual exposure or incidence.
- **Frequency versus severity:** In the full-period dashboard, **Norovirus** leads the ranking by reported illnesses. Switching to hospitalizations changes the ranking and therefore the public-health question being asked.
- **Food–pathogen combinations:** Grouped foods and pathogens allow repeated reporting patterns to be compared. A frequently reported pair is an *association in surveillance records*, not proof that a particular ingredient caused the outbreak.
- **Setting differences:** Reported outbreak size varies across venues; **Prison/Jail** stands out for average illnesses per event in the full-period view. This descriptive pattern does not establish the reason for that difference.

All rankings are recalculated from the selected data range. The dashboard deliberately avoids fixed historical percentages that can become misleading when definitions or denominators change.

## Data integrity

The canonical dataset, `data/cleaned_data_grouped.csv`, contains **18,839 distinct source records** across **12 columns**. Categorical unknowns and missing clinical outcomes are retained explicitly so that descriptive analyses do not treat unreported outcomes as observed zeros.

| Canonical-data check | Verified value |
|---|---:|
| Distinct source records used for analysis | **18,839** |
| Missing `Hospitalizations` values | **3,560** |
| Missing `Fatalities` values | **3,538** |
| Missing values in `Food_grouped`, `Species_grouped`, `primary_location` | **0** (unknown categories are represented explicitly) |

**Outcome-specific rates:** A hospitalization ratio uses illnesses from events with a recorded hospitalization outcome and a positive illness count; a fatality ratio applies the analogous rule to fatality reporting. Counts that are missing remain `NaN` in the data. These are **descriptive reported-outcome ratios**, not unbiased population estimates of clinical risk. Different degrees of missing reporting may affect comparisons between groups.

Other limitations include unknown/ambiguous food vehicles, surveillance underreporting, unequal reporting practices across years and jurisdictions, free-text categorisation, and the inability to infer causal mechanisms from the observed associations.

## How the analysis was built

1. **Audit and cleaning** — inspect source records, duplicates, missing values, and column types. Preserve distinctions between *unknown*, *missing*, and observed zero.
2. **Entity normalisation** — use RapidFuzz and domain-informed manual mappings to consolidate free-text food and pathogen labels; extract a primary venue label for comparisons. Grouping mixed dishes is an analytical convention, **not confirmation of a contaminated ingredient**.
3. **Exploratory analysis** — examine event counts, disease burden, category rankings, seasonality, and setting-level outcomes in `NB3_EDA.ipynb`.
4. **SQL analysis** — use SQLite for annual and monthly outbreak counts, geographic and setting distributions, food/pathogen frequencies, illness and hospitalization burden, outcome-specific clinical ratios, and food–pathogen combinations (Q1–Q12) in `NB4_SQL_Analysis.ipynb`.
5. **Communication** — implement the distilled analysis as a four-section, year-filtered Streamlit data story in `dashboard.py`.

### Repository map

| File | Purpose |
|---|---|
| [`data/outbreaks.csv`](data/outbreaks.csv) | CDC-derived raw source |
| [`data/cleaned_data_grouped.csv`](data/cleaned_data_grouped.csv) | Current canonical input to dashboard and validated notebooks |
| [`NB1_Data_Cleaning.ipynb`](NB1_Data_Cleaning.ipynb) | Data cleaning from original source records; preserves missing clinical outcomes |
| [`NB2_Entity_Normalisation.ipynb`](NB2_Entity_Normalisation.ipynb) | Food, pathogen, and location grouping; local reconstruction checked against canonical data |
| [`NB3_EDA.ipynb`](NB3_EDA.ipynb) | Current EDA notebook (validated execution) |
| [`NB4_SQL_Analysis.ipynb`](NB4_SQL_Analysis.ipynb) | SQL analysis Q1–Q12 (re-executed locally) |
| [`dashboard.py`](dashboard.py) | Final four-section Streamlit dashboard |
| [`.streamlit/config.toml`](.streamlit/config.toml) | Light theme |
| [`validate_outbreak_notebooks.yml`](.github/workflows/validate_outbreak_notebooks.yml) | CI dataset assertions and notebook execution |

## Reproducibility

The full preprocessing pipeline was checked by re-executing **NB1 (data cleaning)** and **NB2 (entity normalisation)** from the original source CSV in a local validation folder. The regenerated `cleaned_data_grouped.csv` matched the canonical file in **all 18,839 records and 12 columns**, including the missing clinical outcomes and food, pathogen, and location groupings.

- **NB1 → NB2:** local reconstruction matched the canonical CSV at the cell-value level.
- **NB3 (EDA):** re-executed against the canonical dataset; numerical summaries were reviewed and updated to match calculated outputs.
- **NB4 (SQL):** re-executed against the canonical dataset; the final notebook includes **Q1–Q12** and their supporting visualisations and summary.
- **GitHub Actions:** the [notebook validation workflow](.github/workflows/validate_outbreak_notebooks.yml) checks core dataset assertions and executes NB3 and NB4. This workflow does not itself perform the NB1→NB2 reconstruction comparison.

These checks support reproducibility in the tested local environment; they do not establish cross-environment equivalence, validate every scientific interpretation, or test all deployed dashboard interactions.

### Run locally

```bash
git clone https://github.com/hyejeong0617/foodborne_outbreaks_eda.git
cd foodborne_outbreaks_eda
python -m pip install -r requirements.txt
streamlit run dashboard.py
```

For automated notebook execution, see [the GitHub Actions workflow](.github/workflows/validate_outbreak_notebooks.yml). Run the workflow again after changing data or notebooks; a successful run validates execution and dataset assertions, not the scientific interpretation of every finding.

## Tools and contributions

**Tools:** Python, pandas, NumPy, RapidFuzz, SQLite, SQL, matplotlib, seaborn, Plotly, Streamlit, GitHub Actions.

**My contribution:** research framing, food-safety interpretation, analytical choices about category grouping and denominators, EDA/SQL analysis, dashboard development, and evidence-based documentation. The project connects food microbiology domain knowledge with transparent, reproducible scientific data analysis.

**Data attribution:** CDC foodborne disease outbreak surveillance data distributed through [Kaggle's CDC Foodborne Diseases dataset](https://www.kaggle.com/datasets/cdc/foodborne-diseases). This is a retrospective analysis of historical records, not official CDC advice or a real-time surveillance tool.

## Related work

- [RASFF Risk Predictor](https://github.com/hyejeong0617/rasff_risk_predictor) — regulatory notification analysis and machine learning
- [Aeromonas Growth Predictor](https://github.com/hyejeong0617/aeromonas-growth-predictor) — predictive microbiology and ML
- [Aeromonas AMR Genomics](https://github.com/hyejeong0617/amr_genomics_aeromonas) — genomics and antimicrobial resistance

---

**Hyejeong Lee** · PhD in Biotechnology · Scientific Data Science & Applied AI  
[GitHub](https://github.com/hyejeong0617) · [LinkedIn](https://www.linkedin.com/in/hyejeong-lee-75887465/)
