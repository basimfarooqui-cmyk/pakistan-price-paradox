# Data Quality Log

## Project Title
Pakistan's Price Paradox: Why Doesn't Life Get Cheaper When Inflation Falls?

## Data Collection

For this project, we collected monthly food price data from the Pakistan Bureau of Statistics (PBS), covering March 2023 to December 2025.

Some reports were available in Excel format, while others were available as PDFs. We converted the PDF reports into CSV files so that they could be easily imported and cleaned using Python in Jupyter Notebook.

Each monthly report contained 51 essential items. Since our project focuses on food prices, we only kept the 32 food items relevant to our research.

## Data Cleaning Process

| Step | Task | Action Taken |
|---|---|---|
| 1 | File formats | Converted PDF reports into CSV files and imported Excel files |
| 2 | Column selection | Kept only the relevant item names, units and monthly average prices |
| 3 | Month identification | Added the correct month to each observation |
| 4 | Extra spaces | Removed unnecessary spaces from item names and units |
| 5 | Data types | Converted prices into numeric values |
| 6 | Missing values | Checked the datasets for missing values |
| 7 | Duplicates | Checked for duplicate records and removed them where necessary |
| 8 | Non-food items | Removed 19 non-food items from each month |
| 9 | Food classification | Divided the 32 food items into staples and perishables |
| 10 | Consistency | Used the same food classification across all three years |
| 11 | Monthly coverage | Checked that each month contained 32 food items |
| 12 | Measurement units | Checked that measurement units remained consistent |
| 13 | Invalid prices | Checked for zero and negative prices |
| 14 | Combining datasets | Combined all four cleaned datasets into one |
| 15 | Final export | Saved the final dataset as a CSV file |

## Recovery of Monthly Prices

Separate reports were not available for some months. However, PBS monthly reports also contain prices from the previous month.

We used these columns to obtain prices for the following months:

- February 2024: March 2024 report
- April 2025: May 2025 report
- June 2025: July 2025 report
- September 2025: October 2025 report

These prices were taken directly from the published reports. No prices were estimated or manually calculated to fill missing months.

We decided not to include January and February 2023. Therefore, our final dataset starts from March 2023.

## Cleaning Summary

| Period | Raw Observations | Cleaned Observations |
|---|---:|---:|
| March to December 2023 | 510 | 320 |
| January to December 2024 | 612 | 384 |
| January to August 2025 | 408 | 256 |
| September to December 2025 | 204 | 128 |
| Total | 1734 | 1088 |

Before filtering out non-food items, the dataset contained 1,734 monthly observations. After removing 646 non-food observations, we were left with 1,088 observations relevant to our research.

## Final Data Quality Checks

After combining all four datasets, we performed another round of checks to make sure the data was consistent and ready for analysis.

| Quality Check | Result |
|---|---|
| Total observations | 1088 |
| Total columns | 5 |
| Unique food items | 32 |
| Total months | 34 |
| Food items per month | 32 |
| Missing values | 0 |
| Duplicate monthly item records | 0 |
| Zero or negative prices | 0 |
| Inconsistent measurement units | 0 |
| Inconsistent food classifications | 0 |
| Staple observations | 578 |
| Perishable observations | 510 |

## Tools Used

- Python
- Pandas
- Jupyter Notebook
- GitHub Desktop

We used Pandas for importing, cleaning, filtering and combining the datasets. Jupyter Notebook was used for writing and running the Python code, while GitHub Desktop was used to upload and manage our work.

## Cleaning Notebooks

We kept separate notebooks for each stage of the cleaning process so that the work could be easily reviewed and reproduced.

- 02-spi-data-cleaning.ipynb
- 03-spi-cleaning-jan-aug-2025.ipynb
- 04-spi-cleaning-2024.ipynb
- 05-spi-cleaning-2023.ipynb
- 06-spi-combine-dataset.ipynb

The raw CSV and Excel files are stored in the data/raw/spi folder, while the cleaned datasets are stored in the data/processed folder.

## Final Output

File: data/processed/spi_2023_2025_clean.csv

The final dataset contains 1,088 observations of 32 food items over 34 months. It covers March 2023 to December 2025 and is ready for further analysis.

The next stage of the project will focus on comparing food price movements with inflation and examining how the prices of staples and perishables changed over time.