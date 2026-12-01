# COVID-19 Exploratory Data Analysis

Exploratory analysis of global COVID-19 data (cases, deaths and vaccination) using Python, with a focus on Brazil and cross-country comparisons.

![Brazil: new cases and deaths per million](images/brazil_cases_deaths.png)

## Objective

Explore the Our World in Data COVID-19 dataset to understand how the pandemic evolved in Brazil, which countries had the highest cumulative mortality, and how mortality relates to vaccination coverage and GDP per capita.

## Data

- **Source:** [Our World in Data – COVID-19 dataset](https://ourworldindata.org/coronavirus), which builds on the WHO COVID-19 Dashboard and other sources documented in [`data/COVID_19.meta`](data/COVID_19.meta).
- **Accessed:** 2026-11-27
- **Scope:** 2020-01-01 to 2022-12-31, countries and territories only (aggregates such as "World" and continents are excluded using the `continent` column).
- **Size:** about 630,000 rows and 61 columns. The raw CSV (about 185 MB) exceeds GitHub's 100 MB limit, so the repository includes a gzip-compressed copy (`data/COVID_19.csv.gz`) that `pandas` reads directly.

## Methodology

1. Data inspection: dimensions, data types, descriptive statistics and missing values.
2. Cleaning: date conversion, sorting, and filtering to countries and territories within the analysis period.
3. Visualization: Brazil's 7-day moving averages, a top-15 ranking of cumulative deaths per million, and scatter plots of deaths vs. vaccination and vs. GDP per capita.
4. Correlation analysis (Pearson and Spearman), interpreted with their limitations in mind.

## Key findings

- In Brazil, the smoothed daily peak of new cases was on **2022-02-05**, while the peak of new deaths was on **2021-04-14**.
- Through 2022-12-31, **Peru** has the highest cumulative mortality per million (about 6,500); 13 of the top 15 countries are European.
- Full vaccination vs. deaths per million: weak positive correlation (Pearson 0.20, Spearman 0.26, n = 211). GDP per capita vs. deaths per million: stronger positive correlation (Pearson 0.51 with log GDP, Spearman 0.65, n = 196).
- These are **associations, not causal effects**. Wealthier countries tend to have older populations, more testing and better-quality records, which this analysis does not control for.

![Vaccination and GDP vs. deaths per million](images/vaccination_gdp_vs_deaths.png)

## Limitations

- The date of the last vaccination record varies across countries (166 of 211 have Q4 2022 data).
- Gibraltar shows 110% full vaccination, an effect of computing over an estimated population.
- Figures are reported by national authorities and may include underreporting and retroactive revisions.

## Tools

Python · pandas · NumPy · matplotlib · seaborn · Jupyter Notebook

## Repository structure

```
covid-19-exploratory-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── COVID_19.csv.gz
│   └── COVID_19.meta
├── images/
│   ├── brazil_cases_deaths.png
│   └── vaccination_gdp_vs_deaths.png
└── notebooks/
    └── covid_analysis.ipynb
```

## How to run

```bash
git clone https://github.com/YOUR-USERNAME/covid-19-exploratory-analysis.git
cd covid-19-exploratory-analysis
pip install -r requirements.txt
jupyter notebook notebooks/covid_analysis.ipynb
```

## Author

**Jeferson Paixão de Melo** – Data Science student (Anhanguera), looking for internship opportunities in data.
