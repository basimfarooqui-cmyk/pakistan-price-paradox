# Data Source and Dictionary

## Project Title
Pakistan's Price Paradox: Why Doesn't Life Get Cheaper When Inflation Falls?

## Data Source

- Source: Pakistan Bureau of Statistics (PBS)
- Website: https://www.pbs.gov.pk/
- Dataset: Sensitive Price Indicator (SPI)
- Frequency: Monthly
- Geographic Coverage: Pakistan
- Time Period: March 2023 to December 2025
- Currency: Pakistani Rupees (PKR)
- Original File Formats: PDF and Excel
- Processed File Format: CSV

For this project, we collected data from the monthly price reports published by the Pakistan Bureau of Statistics. Each report contains the average monthly prices of 51 essential items. Since our research focuses on food prices, we kept 32 food items and removed the remaining 19 non-food items.

## Dataset Coverage

| Year | Period | Months | Observations |
|---|---|---:|---:|
| 2023 | March to December | 10 | 320 |
| 2024 | January to December | 12 | 384 |
| 2025 | January to December | 12 | 384 |
| Total | March 2023 to December 2025 | 34 | 1088 |

The final dataset covers 34 months. January and February 2023 were not included, while both 2024 and 2025 have complete monthly coverage.

## Data Dictionary

| Variable | Data Type | Description |
|---|---|---|
| Month | String | Month for which the price was recorded (YYYY-MM) |
| Item | String | Name of the food item |
| Unit | String | Unit in which the item is measured |
| Category | String | Whether the item is a Staple or Perishable |
| Average_Price | Float | Published national average price for the month in PKR per specified unit |

## Food Classification

We divided the 32 food items into two categories:

- Staple: 17 food items
- Perishable: 15 food items

Staples include everyday food items such as wheat flour, rice, sugar, pulses and cooking oil. Perishables include items such as milk, eggs, chicken, meat, onions and tomatoes.

The purpose of this classification is to compare how prices of different types of food changed over time.

This is our own classification for the project and not an official classification used by PBS. We kept the same categories throughout all three years to make the comparison consistent.

## Processed Datasets

The data for each period was cleaned separately before being combined into one final dataset.

| File | Coverage | Observations |
|---|---|---:|
| spi_monthly_clean.csv | September to December 2025 | 128 |
| spi_jan_aug_2025_clean.csv | January to August 2025 | 256 |
| spi_2024_clean.csv | January to December 2024 | 384 |
| spi_2023_clean.csv | March to December 2023 | 320 |
| spi_2023_2025_clean.csv | Complete combined dataset | 1088 |

## Final Dataset

File: data/processed/spi_2023_2025_clean.csv

After cleaning and combining all four datasets, we have a total of 1,088 observations covering 32 food items over 34 months.

- Total observations: 1088
- Total columns: 5
- Unique food items: 32
- Total months: 34
- Staple observations: 578
- Perishable observations: 510

This combined dataset will be used for further analysis of food price movements and their comparison with inflation.

## Limitations

There are a few limitations to our dataset that need to be considered during the analysis.

- January and February 2023 are not included in the dataset.
- We used national average prices rather than prices for individual cities.
- The data contains published monthly average prices instead of weekly observations.
- Our analysis is limited to food items and does not include other essential goods.
- Although the CPI data covers 2018 to 2025, our SPI food price data only covers March 2023 to December 2025.
- All prices are recorded in their original monetary value and have not been adjusted for inflation.
- Food items have different measurement units, such as kilograms, litres and dozens. Therefore, directly averaging their raw prices would not give a fair comparison between the two categories.