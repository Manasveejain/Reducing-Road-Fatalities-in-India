# Reducing Road Fatalities in India: Pedestrians and Cyclists

An end-to-end analytics study of road accidents and deaths in India (MoRTH data, 2020 to 2024): where deaths are concentrated, how lethal crashes are in different States, and who is most at risk (pedestrians, cyclists, two-wheeler riders).

## Question and hypotheses

Severity = persons killed per 100 accidents (a proxy for crash lethality and, indirectly, for emergency response and post-crash care).

| ID | Hypothesis | Test |
|---|---|---|
| H1 | Severity differs across zones | One-way ANOVA, Kruskal-Wallis |
| H2 | Accident volume predicts deaths, but relates to severity less obviously | Pearson (log-log), Spearman, entropy-based volume bins |
| H3 | Vulnerable road users (pedestrians, cyclists, two-wheelers) account for most deaths | National road-user table, 2024 |

**Universe:** 36 States/UTs x 5 years (2020 to 2024) = 180 State-year records. Zones (North, Central, East, North-East, West, South) are the analyst's own grouping.

## Repository contents

```
.
├── Road_Fatalities_Topic44.ipynb                     main notebook (run top to bottom)
├── road-accidents-2024-states-road-accidents.csv     input: accidents by State, 2020-2024
├── road-accidents-2024-states-fatalities.csv         input: deaths by State, 2020-2024
├── road-accidents-2024-fatality-road-user.csv        input: deaths by road-user category, 2023-2024
├── dashboard_topic44.png                             output: 6-panel executive dashboard (200 dpi)
├── panel_state_year_clean.csv                        output: cleaned State x year panel
├── state_features.csv                                output: State-level features with clusters
└── README.md
```

## Data

- **Source:** Ministry of Road Transport and Highways (MoRTH), *Road Accidents in India 2024* tables (State-wise accidents, State-wise fatalities, fatalities by road-user category).
- The CSVs are read from the same folder as the notebook. Numbers are stored as text with Indian-style commas (for example `1,72,890`); the notebook converts them.
- Known data feature: Ladakh is counted inside J&K in 2020, so Ladakh 2020 is blank in the source tables.

## How to run

```bash
pip install pandas numpy scipy scikit-learn matplotlib jupyter
jupyter notebook Road_Fatalities_Topic44.ipynb
```

Requires Python 3.10+ and scikit-learn 1.2+ (uses `OneHotEncoder(sparse_output=...)`). In Google Colab, upload the three CSVs first. Running all cells takes under a minute and writes the three output files listed above.

## What the notebook does

| Step | Content |
|---|---|
| 1 Load | CSV parsing and number cleaning; the road-user table is converted to nested JSON and flattened (semi-structured data) |
| 2 Veracity audit | Text numbers, missing cells, blank rankings, zero-accident years, logic checks; State sums vs official totals; reported % changes and ranks vs recomputed; cross-table consistency |
| 3 Integration | Accidents and deaths tables joined on State; zone lookup (JSON, different spellings): de-duplication, fuzzy matching (SequenceMatcher >= 0.80), manual aliases, 1:1 merge, conflict rules |
| 4 Missing values | Mean, median, k-NN and regression compared on hidden 2020 death counts; the winner (regression) fills the real gap, Ladakh 2020 |
| 5 Outliers and binning | Z-score and Tukey IQR; equal-depth binning smoothed by means and by boundaries |
| 6 Redundancy | Pearson r (|r| > 0.90) and chi-square tests with Cramer's V |
| 7 Reduction | PCA, Haar wavelet compression, regression, k-Means, simple vs stratified sampling |
| 8 Transformation | Min-Max, Z-score, Robust and Decimal scaling; entropy-based discretisation of accident volume; OLAP roll-up, drill-down, slice, dice, pivot |
| 9 Pipeline | Leakage-free scikit-learn pipeline predicting high-severity State-years, split by State, group cross-validation |
| 10 Tests and charts | H1 to H3; histogram, ECDF, box and violin plots |
| 11 Dashboard | 6-panel Tufte-style dashboard saved as PNG |
| 12 Findings | Summary of results and recommendations |

## Key results (from the author's run on the real files)

- 177,175 deaths in 2024; State tables reconcile exactly with the official All-India totals in every year.
- Two-wheeler riders (46.2%), pedestrians (20.6%) and cyclists (2.3%) together account for about **69%** of 2024 deaths.
- Uttar Pradesh has the most deaths (24,118 in 2024).
- Regression recovered hidden death counts far better than mean or median fill, so it was used for Ladakh 2020.

Re-run the notebook to confirm all figures before quoting them in your report.

## Limitations

- No State-wise pedestrian or cyclist counts: the pedestrian and cyclist analysis is national only.
- No enforcement, road-design, population or vehicle data, so the effect of policing or infrastructure cannot be tested. Severity is used only as a proxy for emergency response and post-crash care.
- Small States and UTs have very few crashes, so their severity is noisy; flagged outliers are kept, not removed.
- Only 36 States/UTs, so chi-square and zone tests have low power; the classifier is indicative only.
- To extend the study, add State-wise pedestrian and cyclist fatalities and population (per-lakh rates) from MoRTH or data.gov.in.


Lifecycle and exploration (problem, hypotheses, universe, CSV and JSON, veracity audit); preprocessing (imputation, outliers, binning, integration, redundancy, leakage-free pipeline); reduction and transformation (PCA, Haar, numerosity reduction, normalisation, discretisation, OLAP); visualisation (histogram, ECDF, box, violin, stratification, correlation, ANOVA, dashboard).
