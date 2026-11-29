# Pakistan's Price Paradox: Why Doesn't Life Get Cheaper When Inflation Falls?

## Research Question
During Pakistan's 2018–2025 inflation and disinflation cycle (specifically the post-May 2023 disinflation period), did essential food prices in the SPI basket fall below their peak levels or merely rise more slowly, and how does this price behaviour differ between perishable foods (such as tomatoes, onions, and chicken) and non-perishable staples (such as wheat flour, sugar, and cooking oil)?

## Description
This project studies whether food prices fell or only rose more slowly after inflation peaked.

## Folder Structure
- data/raw: original data files
- data/processed: cleaned data files
- scripts: code files, if needed
- 01_project_charter.md: project plan

## Data Source
Pakistan Bureau of Statistics: [Historical indices and growth rates 2015-16](https://www.pbs.gov.pk/wp-content/uploads/2020/07/indices_and_growth_rates_historical-1.pdf)

## CPI Cleaning Steps
1. Selected national CPI index and year-on-year inflation.
2. Kept January 2018 to December 2025 (96 months).
3. Created cpi_monthly_clean.csv using excel and jupyter
4. Compared all values with the PBS PDF.

Year-on-year inflation for January to June 2018 could not be independently recalculated because the PDF has no monthly index for January to June 2017.

## Disinflation Dates
- Peak: May 2023 (38.0%)
- Disinflation period: June 2023 to April 2025
- Lowest point: April 2025 (0.3%)

The decline was not continuous. Disinflation means slower price rises, not necessarily lower prices.

## Team Members
- Member 1: Muhammad Basim Farooqui
- Member 2: NAME
- Member 3: NAME
- Member 4: NAME
