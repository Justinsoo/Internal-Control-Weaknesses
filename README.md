# Internal Control Weaknesses, Restatements, Earnings Management, and Analyst Forecasts

**Course:** ACCT 3112 Accounting Data Management and Analytics — Final Project  
**Group:** Group 32  
**Live report:** https://<username>.github.io/<repo-name>/  
**Repository:** https://github.com/<username>/<repo-name>

## Research question

This project asks whether two public audit-related signals — a Section 404 **material weakness (MW)** in internal control over financial reporting, and a subsequent **financial statement restatement** — are associated with:

1. **Lower-quality earnings**, measured by absolute discretionary accruals;
2. **Greater difficulty for sell-side analysts**, measured by forecast error and forecast dispersion;
3. **Different subsequent stock returns**, measured as market-adjusted buy-and-hold returns; and
4. Whether a **material weakness can be predicted** using only information available before the SOX 404 report is released.

## Data

The data are accessed through **WRDS** and merged at the firm-year level. The raw licensed data are **not** included in this repository.

- **Audit Analytics:** SOX 404 internal control reports and non-reliance restatement records.
- **Compustat North America:** annual fundamentals (`comp.funda`) and company header information (`comp.company`) for CIK and SIC codes.
- **CRSP:** monthly stock returns (`crsp.msf`), value-weighted market returns (`crsp.msi`), the CRSP/Compustat Merged link table, and share-code and delisting files.
- **I/B/E/S:** summary consensus annual EPS forecasts (`ibes.statsum_epsus`), prices, and the WRDS CRSP–I/B/E/S link table.

The final panel covers **52,441 U.S. firm-years (7,843 firms)** for fiscal years **2008–2022**, after excluding financial firms (SIC 6000–6999), regulated utilities (SIC 4900–4999), firms with total assets below USD 10 million, and firm-years without an Audit Analytics SOX 404 report.

## Methods

- **Discretionary accruals:** residuals from a performance-adjusted modified Jones model, estimated separately by two-digit SIC industry and fiscal year with at least 15 observations.
- **Panel regressions:** OLS with fiscal-year and two-digit SIC industry fixed effects, and standard errors clustered by firm. Robustness checks use two-way clustering by firm and year.
- **Analyst tests:** forecast error and dispersion regressions using the last I/B/E/S consensus before the annual earnings announcement, controlling for size, profitability, loss, leverage, market-to-book, analyst following, and return volatility.
- **Return tests:** buy-and-hold market-adjusted returns from month +4 to +15 after fiscal year-end, controlling for size, book-to-market, and momentum.
- **Prediction:** logit and LASSO logistic models trained on fiscal years up to 2016 and tested out-of-sample on 2017–2022, using only prior-year accounting information and prior MW status.
- **Data-quality checks:** uniqueness checks after every merge, match-rate reporting, and explicit inequality joins for time-valid identifiers.

## Main findings

- Absolute discretionary accruals are **0.0158 higher** for MW firm-years (p < 0.001) and **0.0221 higher** for fiscal years later restated (p = 0.052).
- Analyst forecast errors are **significantly larger for MW firms** (p < 0.001), but **not significantly different for restated years** (p = 0.801).
- MW firms earn market-adjusted returns that are **11.46 percentage points lower** over the twelve months after the SOX 404 report (p < 0.001).
- A logit model using only pre-report information predicts later ineffective-ICFR conclusions with an out-of-sample **AUC of 0.843**.

**Important limitation:** the restatement results are based on very few events. Only **5 restatement records** were available, and only **3 restated firm-years** enter the regressions. These results are therefore **inconclusive** and should not be interpreted as reliable evidence for or against the restatement hypotheses.

## Files

- `internal_control_weakness.Rmd` — full R Markdown source code.
- `index.html` — knitted HTML report.
- `references.bib` — bibliography used by the Rmd.
- `README.md` — this file.

Raw data, cached `.rds` files, and WRDS extracts are **not** included because they are licensed or derived from licensed data.

## How to reproduce

1. Install R and the required packages used in the Rmd: `tidyverse`, `lubridate`, `broom`, `lmtest`, `sandwich`, `stargazer`, `kableExtra`, `pROC`, `DBI`, `RPostgres`, `glmnet`, `caret`, and `rmarkdown`.
2. Set WRDS credentials as environment variables:
   ```r
   Sys.setenv(WRDS_USER = "your_wrds_username")
   Sys.setenv(WRDS_PASS = "your_wrds_password")
