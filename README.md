# COVID-19 and global poverty

[Read the PDF report](code/COVID_Poverty_Analysis.pdf) · [Explore the Quarto source](code/COVID_Poverty_Analysis.qmd)

Jacob Gyamfi, Sangeetha Nair and Gbemileke Olawuyi

This project compares country-level poverty trends from 2019 to 2023. It examines how changes in poverty relate to COVID-19 cases, income inequality, GDP per capita, human development and unemployment.

## Reproduce the report

Use R 4.3 or later, Quarto and a LaTeX distribution such as TinyTeX. Install the R packages in the R console.

```r
install.packages(c(
  "knitr", "rmarkdown", "tidyverse", "GGally", "corrplot", "fmsb",
  "dplyr", "lubridate", "ggplot2", "scales", "countrycode"
))
```

Run these commands in a terminal from the repository root.

```sh
cd code
quarto render COVID_Poverty_Analysis.qmd
```

The report reads both CSV files from the directory containing the Quarto document.

| File | Contents |
| --- | --- |
| `global_poverty_economic_inequality.csv` | Annual country-level poverty and socioeconomic indicators |
| `owid-covid-data.csv` | Our World in Data COVID-19 observations by location and date |
