# What Makes a Country Happy?

An R and Quarto analysis of how income, social support, unemployment and region relate to national happiness, using data from the World Happiness Report 2026. Completed as an individual course project for AMA2203 (Introductory R) at PolyU.

## Research questions

1. After accounting for income and social support, is unemployment still related to a country’s happiness?
2. Does average happiness differ between world regions?

## Data

| Source | Method | Variables |
|---|---|---|
| [Wikipedia: World Happiness Report](https://en.wikipedia.org/wiki/World_Happiness_Report) | Web scraping (`rvest`) | Happiness score, GDP factor, social support |
| [World Bank World Development Indicators](https://api.worldbank.org/v2/) | API (`jsonlite`) | GDP per capita (PPP), unemployment rate, region |

World Bank values are averaged over 2023–2025 to match the report.

## Methods

- Cleaning and joining two sources with inconsistent country names
- Exploratory visualisation with `ggplot2`
- Multiple linear regression with model comparison and diagnostics
- One-way ANOVA with Tukey’s HSD

## Repository structure

```
analysis.qmd    Main analysis (renders to analysis.html)
raw_data/       Saved copies of the source data
clean_data/     Cleaned and merged datasets
*.Rproj         RStudio project file
```

## How to run

1. Open the `.Rproj` file in RStudio.
2. Install the packages: `install.packages(c("tidyverse", "broom", "janitor"))`
3. Render `analysis.qmd` (requires [Quarto](https://quarto.org)).

The data is read live from the sources, with the copies in `raw_data/` as a fallback if they can’t be reached. Live sources change, so results may differ from the original run.

## Limitations

The data is cross-sectional, so the results show associations, not causes. Countries with missing data are left out of the models.

## Author

Arham Kajani, BSc (Hons) Applied Mathematics and Finance Analytics, PolyU
