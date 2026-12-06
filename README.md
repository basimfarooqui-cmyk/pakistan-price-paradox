# Pakistan's Price Paradox: Why Doesn't Life Get Cheaper When Inflation Falls?

## Research Question
During Pakistan's 2018–2025 inflation and disinflation cycle (specifically the post-May 2023 disinflation period), did essential food prices in the SPI basket fall below their peak levels or merely rise more slowly, and how does this price behaviour differ between perishable foods (such as tomatoes, onions, and chicken) and non-perishable staples (such as wheat flour, sugar, and cooking oil)?

## Description
This project studies whether food prices fell or only rose more slowly after inflation peaked. It uses monthly CPI data (January 2018 to December 2025) to date the disinflation cycle, and monthly SPI average prices for 32 food items (March 2023 to December 2025) to compare perishable foods with non-perishable staples.

## Headline Result
21 of 32 SPI food items were more expensive in December 2025 than in May 2023, even though CPI inflation fell from 38.0% to 0.3%. See `07_final_report.md` for the full findings.

## Folder Structure
- `data/raw`: original PBS files (CPI PDF, and monthly SPI CSV/Excel files in `data/raw/SPI`)
- `data/processed`: cleaned datasets (`cpi_monthly_clean.csv`, and the final `spi_2023_2025_clean.csv`)
- `scripts`: SPI cleaning notebooks (02 to 06)
- `03_analysis.ipynb`: peak-to-end analysis and charts
- `outputs`: `peak_to_end_table.csv`, `group_summary.csv`
- `figures`: `fig1_peak_to_end.png`, `fig2_indexed_trends.png`, `fig3_growth_pre_vs_post.png`
- `project_charter.md`: project plan
- `02-data-source-and-dictionary.md`: SPI data source and data dictionary
- `03_data_quality_log.md`: cleaning steps and quality checks
- `05_gen_AI_use_log.md`: GenAI use and verification log
- `06_weekly_progress_log.md`: weekly progress log
- `07_final_report.md`: final report
- `08_presentation_plan.md`: 5-minute presentation plan
- `SOURCES.md`: list of sources

## Data Sources
- Monthly CPI: Pakistan Bureau of Statistics, [Historical indices and growth rates 2015-16](https://www.pbs.gov.pk/wp-content/uploads/2020/07/indices_and_growth_rates_historical-1.pdf)
- Monthly SPI average prices: Pakistan Bureau of Statistics ([pbs.gov.pk](https://www.pbs.gov.pk/)), March 2023 to December 2025

## CPI Cleaning Steps
1. Selected national CPI index and year-on-year inflation.
2. Kept January 2018 to December 2025 (96 months).
3. Created `cpi_monthly_clean.csv` using Excel and Jupyter.
4. Compared all values with the PBS PDF.

Year-on-year inflation for January to June 2018 could not be independently recalculated because the PDF has no monthly index for January to June 2017.

## SPI Cleaning Summary
Each monthly PBS report covers 51 items. We kept the 32 food items, removed the 19 non-food items, and combined the monthly files into `data/processed/spi_2023_2025_clean.csv` (1,088 observations, 34 months). Perishable and Staple labels are our own classification, not an official PBS one. Details are in `02-data-source-and-dictionary.md` and `03_data_quality_log.md`.

## Disinflation Dates
- Peak: May 2023 (38.0%)
- Disinflation period: June 2023 to April 2025
- Lowest point: April 2025 (0.3%)

The decline was not continuous. Disinflation means slower price rises, not necessarily lower prices.

## How to Reproduce
Requires Python 3 with pandas, numpy, matplotlib, seaborn and Jupyter. Open `03_analysis.ipynb` from the repository root and run Restart & Run All. It reads `data/processed/spi_2023_2025_clean.csv` and rewrites the files in `outputs/` and `figures/`.

## Team Members
- Member 1: Muhammad Basim Farooqui (GitHub, CPI data, charter, README)
- Member 2: Muhammad Umer Khan (SPI data and cleaning)
- Member 3: Hammad Hamza (analysis and charts)
- Member 4: Haniya Ismail (report, logs and slides)
