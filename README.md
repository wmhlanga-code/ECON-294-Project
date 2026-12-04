# How Does Industry Affect Corporate Financial Strategy?

An R project for an economics class. It looks at how companies in different industries make investment and capital allocation decisions, using nine South African companies listed on the Johannesburg Stock Exchange (JSE):

| Industry | Main company | Peers |
|---|---|---|
| Telecoms | MTN | Vodacom, Telkom |
| Banking | Standard Bank | FirstRand, Absa |
| Food retail | Shoprite | Pick n Pay, SPAR |

The data covers five financial years per company (roughly 2021 to 2026), giving 45 company-years.

## Files

| File | What it is |
|---|---|
| `industry_capital_allocation.qmd` | The report. Render it to produce the HTML report. |
| `build_data.R` | Combines the raw data files into `panel.csv` and calculates the analysis variables. |
| `panel.csv` | The final dataset, and the only file the report reads. One row per company per year. |
| `raw_cf.csv` | Cash-flow figures: profit, operating cash flow, capex, dividends, buybacks, debt raised or repaid. |
| `raw_ratios.csv` | Ratios: return on equity, net debt to EBITDA, payout ratio and others. |
| `balance_sheet.csv` | Total assets, total equity, total debt and cash. |
| `revenue.csv` | Revenue for the three banks and Pick n Pay. |
| `equity_issued.csv` | New shares issued each year. |
| `verify/` | Saved copies of the source figures and `compare.py`, a script that checks every number in the dataset against them. |

All amounts are in millions of South African rand.

## How to run it

1. Download or clone this repository. Keep all the files in one folder with their names unchanged.
2. Open RStudio and install the packages, if you don't have them yet:

```r
   install.packages(c("dplyr", "tidyr", "readr", "ggplot2", "scales", "knitr", "ggrepel"))
```

3. Set the working directory to the project folder (Session → Set Working Directory → To Source File Location).
4. Open `industry_capital_allocation.qmd` and click **Render**. The report opens as an HTML file.

If you change any of the raw CSV files, run `build_data.R` first to rebuild `panel.csv`, then render again.

## What the analysis does

1. **Where the money goes:** splits each company's spending into investment, dividends, buybacks and debt repayment (Figure 1).
2. **Industry vs. dividends:** compares investment with dividend payouts, and measures how much of each is explained by industry using R-squared (Figure 2, Table 1).
3. **Clustering:** uses PCA and k-means to test whether companies group by industry from their numbers alone (Figure 3).
4. **Capital structure:** tests Modigliani–Miller, trade-off theory and pecking-order theory using leverage and cash shortfalls (Figures 4a and 4b).

## Key variables

| Variable | Meaning |
|---|---|
| `capex_int` | Capital expenditure ÷ revenue |
| `payout_ni` | Dividends paid ÷ net income (profitable years only) |
| `roa` | Net income ÷ total assets |
| `leverage` | Total assets ÷ total equity |
| `def_rev` | Cash shortfall (capex + dividends + buybacks − operating cash flow) ÷ revenue |
| `ddebt_rev` | Net debt issued ÷ revenue |

## Data source

All figures were taken from [StockAnalysis.com](https://stockanalysis.com) (cash-flow statement, balance sheet, ratios and income statement pages for each company), which republishes standardised data from S&P Global Market Intelligence. The pages were accessed on 3 December 2026. Full links are in the report's References.

## Notes

- FirstRand's FY2022 dividend is missing from the source, so it is left blank.
- Pick n Pay had negative equity in FY2024, so its leverage for that year is left out.
- Non-bank revenue is calculated as free cash flow ÷ free-cash-flow margin.
- AI assistance (Claude, by Anthropic) was used for data extraction, R code and drafting. See Appendix A of the report.

**Author:** Wethu Mhlanga, Macalester College, December 2026
