# COVID-19, global poverty and country-level recovery

[Read the PDF report](code/COVID_Poverty_Analysis.pdf) · [Explore the R and Quarto analysis](code/COVID_Poverty_Analysis.qmd) · [Reproduce the report](#reproduce-the-report)

How did poverty change between 2019 and 2023, and which countries saw the largest declines? This exploratory study combines poverty and economic indicators with COVID-19 data to compare **40 countries across 10 regions**. Eight visualizations show how country trends vary and how poverty relates to income, inequality, human development and public health.

**Authors** · Jacob Gyamfi, Sangeetha Nair and Gbemileke Olawuyi

## Key findings

**36 of 40 countries** had a lower mean poverty rate in 2023 than in 2019. The overall average hides substantial differences between countries. Mozambique recorded the largest decline in the dataset (11.60 percentage points), while Mali recorded the largest increase (8.78 percentage points).

| Mean poverty rate across records | 2019 | 2020 | 2021 | 2022 | 2023 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Annual mean | 23.85% | 21.33% | 22.73% | 21.65% | 22.00% |

The annual mean fell by 2.52 percentage points in 2020, rose in 2021 and ended 2023 about 1.85 points below its 2019 level. Each record carries equal weight, so countries with more observations contribute more to the mean. These figures describe the included sample and cannot estimate the share of the world's population living in poverty.

> **Reading the report**
> The discussion of Figure 1 describes an initial rise in poverty. The values above were recalculated from the included poverty CSV and show a decline from 2019 to 2020. For country comparisons over time, use Figure 6. It compares annual means for the two endpoint years. Figure 2 uses the first and last rows for each country without sorting by year.

## Guide to the visualizations

| Figure | Visualization | What to look for |
| --- | --- | --- |
| 1 | Poverty trends | Compare individual country trajectories with the overall annual mean. |
| 2 | Ranked bar chart | Identify the 15 largest absolute changes between first and last observations. |
| 3 | Mortality and poverty scatter plot | Examine how reported COVID-19 deaths vary with poverty rates. |
| 4 | Correlation matrix | Compare poverty with GDP per capita, the Gini coefficient, HDI, unemployment, inflation and reported cases. |
| 5 | Regional trellis plot | Compare trends across regions and variation within each region. |
| 6 | Country recovery ranking | Find the largest declines in mean poverty between 2019 and 2023. |
| 7 | Parallel coordinates | Trace each region's 2023 profile across indicators scaled to a common range. |
| 8 | Radar chart | Compare poverty, GDP per capita, human development, unemployment and vaccination in Brazil, Canada, Ghana, India and the United States. |

## Data and methods

Both input files are in the [code directory](code/). The source links below follow the citations in the Quarto document.

| Dataset | Local file | Coverage in the repository |
| --- | --- | --- |
| [Global Poverty and Economic Inequality](https://www.kaggle.com/datasets/hamnamunir/global-poverty-and-economic-inequality-2015-2024) | `global_poverty_economic_inequality.csv` | 10,000 records and 25 columns, with 5,956 records in the study period |
| [Our World in Data COVID-19](https://www.kaggle.com/datasets/thedevastator/global-covid-19-data) | `owid-covid-data.csv` | 320,272 records and 68 columns, from January 1, 2020 through June 25, 2023 |

1. **Prepare the data.** Filter both datasets to 2019–2023 and extract the year from each COVID-19 observation.
2. **Align the records.** Group COVID-19 observations by location and year. Take the maximum reported totals for cases, deaths, people vaccinated and population. Standardize selected country names and join by country and year, retaining all poverty observations.
3. **Measure recovery.** Average poverty rates within each country and year. Subtract the 2019 mean from the 2023 mean. A negative value indicates a decline in poverty, measured in percentage points.
4. **Explore associations.** Calculate Pearson correlations using complete observations for the selected indicators. Compare regional and country profiles with `ggplot2`, `corrplot`, `GGally` and `fmsb`.

### Interpretation and limitations

- **Time coverage.** The 2019 baseline has no matching COVID-19 observations. The 2023 COVID-19 data end in June, so they cover only part of the year.
- **Cumulative counts.** Annual maxima of cumulative cases and deaths include earlier years. Population size also affects comparisons of raw counts between countries.
- **Causality.** The analysis describes associations. It cannot isolate the effect of COVID-19 from changes in economic conditions, policy or other factors.

## Reproduce the report

Use R 4.3 or later, the Quarto CLI and a LaTeX distribution such as TinyTeX. RStudio is optional. To view the results without installing software, open the [existing PDF](code/COVID_Poverty_Analysis.pdf).

### 1. Clone the repository

```sh
git clone https://github.com/nairsangeetha09/data-visualization.git
cd data-visualization
```

### 2. Install the R packages

Run this once in the R console used by Quarto.

```r
install.packages(c(
  "knitr", "rmarkdown", "tidyverse", "GGally", "corrplot", "fmsb",
  "dplyr", "lubridate", "ggplot2", "scales", "countrycode"
))
```

### 3. Render the PDF

**In RStudio**, open [code/COVID_Poverty_Analysis.qmd](code/COVID_Poverty_Analysis.qmd), choose **Session > Set Working Directory > To Source File Location**, then click **Render** to generate the PDF.

**In a terminal**, run these commands from the repository root.

```sh
quarto check knitr
cd code
quarto render COVID_Poverty_Analysis.qmd
```

Quarto writes `COVID_Poverty_Analysis.pdf` in the same directory. Keep both CSVs beside the `.qmd` file because the analysis reads them using relative paths.

If Quarto cannot find a LaTeX installation, run `quarto install tinytex` and retry the render. If it reports a missing R package, use `quarto check knitr` to identify the R installation that needs the package.
