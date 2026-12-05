# Do Cancer Survivors Eat More Fruits and Vegetables? Evidence From U.S. Adults Aged 40 and Older, BRFSS 2025

## Project Description
This repository contains the code and analytic dataset for my ADA final project. Using the 2025 Behavioral Risk Factor Surveillance System (BRFSS), it examines whether a history of cancer (melanoma or any other cancer, excluding non-melanoma skin cancer) is associated with eating fruits and vegetables 5 or more times per day among U.S. adults aged 40 and older, and whether this association differs by sex.

**Main finding:** adults with a cancer history were no more likely than adults without cancer to eat fruits and vegetables 5 or more times per day (adjusted OR 1.02, 95% CI 0.99–1.06; n = 191,404), and the association did not differ by sex (interaction p = 0.32).

## Data Source
- **Behavioral Risk Factor Surveillance System (BRFSS), 2025**, Centers for Disease Control and Prevention (CDC): <https://www.cdc.gov/brfss/annual_data/annual_2025.html>
- BRFSS is a publicly available, de-identified, state-based telephone survey of U.S. adults.
- The raw 2025 file (`LLCP2025XPT.zip`) is too large for this repository. `data_cleaning.Rmd` downloads it from CDC automatically.

## Files Included
- `data_cleaning.Rmd`: downloads the 2025 BRFSS file, keeps the needed variables, recodes them, applies the inclusion/exclusion criteria, prints the Figure 1 flow table and saves the analytic dataset
- `analysis.Rmd`: descriptive statistics, logistic regression, effect modification test, assumption checks and sensitivity analyses
- `brfss2025_fv_cancer_analytic.rds`: main analytic dataset (n = 191,404), created by `data_cleaning.Rmd`
- `brfss2025_fv_cancer_with_skin.rds`: the same adults plus those whose only cancer was non-melanoma skin cancer (n = 206,624), used only for one sensitivity analysis
- `README.md`: this file

## Inclusion and Exclusion
| Step | n remaining |
| --- | --- |
| All respondents, BRFSS 2025 | 356,158 |
| Aged 40 or older | 267,468 |
| Valid cancer history | 265,189 |
| Valid fruit/vegetable data (CDC flags) | 222,940 |
| Complete covariates | 206,624 |
| Excluding non-melanoma skin cancer only (14,893) or unclear cancer type (327) | **191,404** |

## Key Variables
| Exposure | `cancer` | History of melanoma or any other cancer (yes) vs never told any cancer (no); BRFSS `CHCOCNC1`, `CHCSCNC1` |
| Outcome | `fv5` | Eats fruits and vegetables 5 or more times per day (`_FRUTSU1` + `_VEGESU1` ≥ 5/day, i.e. ≥ 35 times/week) |
| Effect modifier | `sex` | Male, female |
| Confounders (always adjusted) | `age_cat`, `sex`, `race` | Age group (40–49 to 80+), sex, race/ethnicity |
| Candidate confounders | `smoking`, `bmi`, `educ`, `income`, `phys_act`, `heavy_drink` | Tested with the 10% change-in-estimate rule; none retained |

## What the Code Does
**`data_cleaning.Rmd`**
- Downloads and reads the 2025 BRFSS SAS transport file
- Recodes the exposure, outcome and covariates
- Applies the exclusions one at a time, including the non-melanoma skin cancer exclusion
- Makes Figure 1 (flow chart) with DiagrammeR and saves it as `Figure 1.pdf`
- Saves `brfss2025_fv_cancer_analytic.rds` (n = 191,404) and `brfss2025_fv_cancer_with_skin.rds` (n = 206,624)

**`analysis.Rmd`**
- Table 1 (table1 package): n (%) overall and by cancer history, with chi-square tests; saved as `Table 1.docx`
- Unadjusted and adjusted logistic regression (`glm`): odds ratios with 95% CIs
- Confounder selection with the 10% change-in-estimate rule
- Effect modification by sex: interaction term, likelihood ratio test, sex-stratified models
- Assumption checks: VIF, Cook's distance, Hosmer–Lemeshow test, model fit statistics
- Sensitivity analyses: fully adjusted model, linear model of times per week, and including non-melanoma skin cancer

The analysis does not apply BRFSS survey weights, so results describe the study sample.

## How to Run the Code
1. Download or clone this repository.
2. Open `analysis.Rmd` in RStudio and set the working directory to the repository folder (Session > Set Working Directory > To Source File Location).
3. Run all chunks or click **Knit**. It reads `brfss2025_fv_cancer_analytic.rds` (and `brfss2025_fv_cancer_with_skin.rds` for one sensitivity analysis).
4. To rebuild the dataset from the raw data, run `data_cleaning.Rmd` first (needs an internet connection to download from CDC).

**Software:** R 4.6.1. Packages: pacman, haven, tidyverse, DiagrammeR, DiagrammeRsvg, rsvg, table1, flextable, officer, car, lmtest, blorr, broom.

## Author
- Name: Meron Teshome
- Course: Advanced Data Analysis (ADA)
- Date: December 2026
