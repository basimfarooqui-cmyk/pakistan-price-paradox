# Data Source and Dictionary

## Data Source

The data was collected from the Pakistan Bureau of Statistics (PBS), using its official monthly Sensitive Price Indicator (SPI) price reports.

Source: https://www.pbs.gov.pk/price-statistics/

## Raw Data Files

- SPI_Oct_2025.xlsx
- SPI_Nov_2025.xlsx
- SPI_Dec_2025.xlsx

The October report also contains September 2025 prices, allowing us to cover four months using three Excel files.

## Dataset Coverage

- Period: September to December 2025
- Frequency: Monthly
- Currency: Pakistani Rupees (PKR)
- Food items: 32
- Total observations: 128

## Data Dictionary

| Variable | Description | Data Type |
|---|---|---|
| Month | Month of price observation in YYYY-MM format | String |
| Item | Name of the food item | String |
| Unit | Measurement unit or package size | String |
| Category | Perishable or Staple | String |
| Average_Price | Published monthly average price in PKR | Numeric |

## Food Classification

Food items were divided into two categories:

- Perishable: Items with a relatively short shelf life, such as tomatoes, onions, chicken and fresh milk.
- Staple: Relatively shelf-stable food items, such as wheat flour, sugar, rice and cooking oil.

This classification was developed for the purpose of our project and is not an official PBS classification.

## Processed Dataset

The cleaned dataset is saved as:

`data/processed/spi_monthly_clean.csv`

## Data Limitations

Due to limited historical data availability, the SPI dataset covers September to December 2025 rather than the full original study period. Published monthly average prices were used instead of calculating monthly averages from weekly observations. The dataset cannot independently establish whether food prices declined below their 2023 peaks.