# Women at work: does Goldin's U-curve hold in the data?
https://nathans06.github.io/women-in-work-goldin-u-curve/group_project_women_at_work_group5.html
Group project in the course *Data Handling: Import, Cleaning and Visualisation* (University of St.Gallen, Fall 2026).
**Group:** Jan Schwenninger, Noah Mounir, Nathan Steiner, Janis Haumüller, Lukas Iten.

**Question.** Claudia Goldin describes a U-shaped relation between economic development and women's labour force participation: as countries get richer, women first work less, then more. Does this pattern hold in international data?

## Data
- **ILO** (via the `Rilostat` package): labour force participation rate of women aged 45 to 54, 1950 to 2025
- **World Bank** (via the `WDI` package): GDP per capita in constant 2015 US$

Both series are also retrieved with our **own API functions** written with `httr2`. The cleaned extracts are stored in `flfp.rds` and `gdp.rds`, so the analysis part runs without downloading.

## What the analysis does
1. **Import** the two series with R packages and select suitable indicators by coverage.
2. **Own API wrappers** for the ILO and World Bank APIs, tested against the package results.
3. **Cleaning and merging** country-year data (inner join, documented loss of observations and possible selection bias).
4. **Visualisation** with `ggplot2` following Tufte's data-ink principles, and tests of the U-curve across countries and over time.

## Main finding
With data for more than 170 countries the U-curve is weak: in 1980, GDP per capita explains only about 3% of the differences in participation. In recent decades the U mostly depends on which countries are in the sample. Following the same 53 countries over time, participation simply rises with income. **Lesson:** check who is in your sample before trusting a pattern.

## How to run
1. Open `women-in-work.Rproj` in RStudio.
2. Install the packages: `install.packages(c("dplyr", "tidyr", "ggplot2", "Rilostat", "WDI", "httr2", "skimr"))`
3. Render `women_in_work.qmd` with Quarto (button *Render*). The output is a self-contained HTML report.

## Tools
R, Quarto, dplyr, tidyr, ggplot2, httr2 (REST APIs), Rilostat, WDI
