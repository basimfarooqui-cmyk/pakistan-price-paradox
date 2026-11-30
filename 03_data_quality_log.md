# Data Quality Log

## Initial Data Inspection

Three monthly SPI Excel reports were collected from the Pakistan Bureau of Statistics. The datasets were inspected using Pandas to understand their structure, dimensions, missing values and data types.

## Data Cleaning

| Issue | Action Taken |
|---|---|
| Unnecessary headings | Removed report titles and heading rows |
| Unnecessary columns | Retained item names, units and monthly average prices |
| Non-food items | Removed items unrelated to food prices |
| Inconsistent formatting | Removed unnecessary spaces from text values |
| Price data types | Converted average prices into numeric values |
| Duplicate observations | Checked for and removed identical rows |
| Food classification | Classified food items as Perishable or Staple |
| Separate monthly datasets | Combined observations into one dataset |

## Final Dataset

- Months covered: 4
- Food items per month: 32
- Total observations: 128
- Total variables: 5

## Quality Checks

The cleaning notebook includes checks for:

- Missing values
- Duplicate rows
- Duplicate monthly item observations
- Invalid or non-positive prices
- Monthly data coverage
- Food category counts

## Methodological Limitations

Historical weekly SPI item prices were not available in a consolidated downloadable format during data collection. Therefore, the project uses available published monthly SPI prices for September to December 2025.

Monthly averages were obtained directly from PBS rather than calculated from weekly observations.

The limited observation period should be considered when interpreting the results and comparing them with historical CPI trends.

## Reproducibility

The original Excel files, Python cleaning notebook and processed CSV are stored in the GitHub repository so that the data cleaning process can be reproduced.