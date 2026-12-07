# Pakistan's Price Paradox: Why Doesn't Life Get Cheaper When Inflation Falls?

## Research Question

During Pakistan's 2018-2025 inflation and disinflation cycle (mainly the period after May 2023), did essential food prices in the SPI basket fall below their peak levels, or did they just rise more slowly? Does this behaviour differ between perishable foods (tomatoes, onions, chicken) and non-perishable staples (wheat flour, sugar, cooking oil)?

## Objective

To find out whether food prices actually fell or only rose more slowly, and to compare perishable foods with staples.

## Study Period

- Monthly CPI: January 2018 to December 2025
- Monthly SPI food prices: March 2023 to December 2025

Item-level SPI data is not available in our files before March 2023.

## Disinflation Dates

- Peak: May 2023 (38.0%)
- Disinflation period: June 2023 to April 2025
- Lowest point: April 2025 (0.3%)

## Data Sources

- Monthly CPI (national index and year-on-year inflation): Pakistan Bureau of Statistics
- Monthly SPI average prices for 32 food items: Pakistan Bureau of Statistics

## Methods and Definitions

- Peak (per item): the highest monthly average price between March 2023 and December 2025.
- Peak-to-end %: (December 2025 price / peak price - 1) x 100. An item that is 5% or more below its peak is counted as "fell below peak".
- May 2023-to-end %: the change from the May 2023 price to the December 2025 price.
- Smoothed comparison: the same peak-to-end comparison using 12-month rolling averages, to reduce the effect of seasonal spikes.
- Perishable vs staple: this is our own classification, not an official PBS one (see 02-data-source-and-dictionary.md).
- All prices are nominal (not adjusted for inflation), and items are compared without expenditure weights.

## Team Roles

- Muhammad Basim Farooqui: GitHub, CPI data, disinflation dates, charter and README
- Muhammad Umer Khan: SPI data and cleaning
- Hammad Hamza: analysis and charts
- Haniya Ismail: report, logs and slides
