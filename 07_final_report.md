# Final Report: Pakistan's Price Paradox — Why Doesn't Life Get Cheaper When Inflation Falls?

**Team:** Pakistan Price Paradox (`basimfarooqui-cmyk/pakistan-price-paradox`)  
**Dataset:** Pakistan Bureau of Statistics (PBS) Monthly CPI (Jan 2018 – Dec 2025) & Monthly SPI Food Prices (Mar 2023 – Dec 2025)  
**Status:** Final Empirical Analysis (Reproducibility Verified)

## Executive summary
Between May 2023 and April 2025, Pakistan experienced a dramatic macroeconomic disinflation cycle as headline CPI inflation fell from a peak of **38.0%** to a trough of **0.3%**. Yet everyday food affordability remained under pressure. Using a cleaned longitudinal dataset of 32 essential food items from the Pakistan Bureau of Statistics (PBS) Sensitive Price Indicator (SPI) covering March 2023 through December 2025, we compared item-level peak-to-end price changes against net price changes since May 2023 across perishable foods and non-perishable staples. Our empirical results confirm Pakistan's price paradox: **21 out of 32 SPI food items (65.6%) ended December 2025 at higher nominal prices than during the May 2023 inflation peak**. Steep peak-to-end declines were concentrated in volatile seasonal produce (such as tomatoes and onions), whereas non-perishable staples, dairy, and meat proteins exhibited strong downward price stickiness.

## Research question
During Pakistan's 2018–2025 inflation and disinflation cycle—specifically the post-May 2023 disinflation period (June 2023 to April 2025, tracked through December 2025)—did essential food prices in the SPI basket fall below their peak levels or merely rise more slowly, and how does this price behavior differ between perishable foods (such as tomatoes, onions, and chicken) and non-perishable staples (such as wheat flour, sugar, and cooking oil)?

## Data and method
We combined two official Pakistan Bureau of Statistics (PBS) datasets:
1. **Monthly Headline CPI (`data/processed/cpi_monthly_clean.csv`):** Spans January 2018 to December 2025 to establish macroeconomic inflation phases—identifying the **May 2023 peak (38.0%)** and the **April 2025 lowest point (0.3%)**.
2. **Monthly SPI Food Prices (`data/processed/spi_2023_2025_clean.csv`):** Harmonizes 34 monthly PBS SPI releases (March 2023 – December 2025) from legacy CSV files and 2025 `.xlsx` workbooks (`scripts/02`–`06`). During data cleaning, we standardized item descriptions and measurement units (PKR per kg, liter, dozen, or standard retail pack), removed non-food utilities and apparel, and verified completeness across **32 core food items**.

In `03_analysis.ipynb`, we classified items into **Perishables** (13 items: fresh produce, meat, eggs, fresh and powdered milk, plain bread), **Staples** (17 items: wheat flour, rice, pulses, sugar, gur, cooking oil/ghee, tea, chilies powder, salt), and **Other food** (2 prepared items: cooked daal, loose curd). For each item, we computed:
- **Peak-to-End % Change:** Percentage change from each item's highest observed monthly price (2023–2025) to December 2025, alongside a 12-month rolling average (`peak_to_end_smoothed_pct`) to filter short-lived seasonal spikes.
- **May 2023-to-End % Change:** Net cumulative price change from the May 2023 inflation peak to December 2025.
- **Indexed Trajectories (`May 2023 = 100`):** Pre-peak acceleration versus post-peak price persistence.

## Predictive scope note
In line with our descriptive research question, we did not build a predictive forecasting or classification model. Because our harmonized SPI panel spans 34 monthly observations across 32 aggregate food items without exogenous weather, input-cost, or supply-chain predictors, splitting the data into train/test sets would yield unreliable out-of-sample estimates. Accordingly, our analysis focuses on descriptive, diagnostic, and prescriptive analytics.

## Key findings
- **Disinflation is not deflation:** Even as headline CPI inflation dropped by 37.7 percentage points from May 2023 (38.0%) to April 2025 (0.3%), **21 of 32 SPI food items (65.6%) were more expensive in December 2025 than in May 2023**. Only 11 items (34.4%) recorded net nominal price declines relative to May 2023.
- **Perishables vs. Non-Perishable Staples (`outputs/group_summary.csv`):**
  - **Perishables (13 items):** Recorded a mean peak-to-end change of **-22.9%** (median **-13.0%**), but smoothing with a 12-month rolling average shrinks the median decline to just **-2.4%**. More importantly, their mean net price change from May 2023 to December 2025 was **+25.2%**. Animal proteins and dairy closed December 2025 at all-time highs: Powdered Milk NIDO (**+56.3%** vs. May 2023, PKR 1,132.0), Beef with Bone (**+54.1%**, PKR 1,159.0), Mutton (**+31.9%**, PKR 2,104.0), and Fresh Milk (**+19.5%**, PKR 203.1).
  - **Staples (17 items):** Exhibited pronounced downward price stickiness, with a mean peak-to-end change of **-12.2%** (median **-9.1%**; **-6.1%** smoothed) and a mean net increase of **+11.3%** above May 2023 levels. Major staples rose substantially above May 2023 prices—including Chilies Powder (**+54.5%**), Sugar Refined (**+42.6%**, PKR 171.0 vs. PKR 119.9), Gur (**+37.8%**), Pulse Moong (**+34.8%**), and Salt (**+28.1%**). Meaningful net nominal relief relative to May 2023 occurred in only a small subset of items: Wheat Flour Bag (**-18.9%**, falling from PKR 2,696.4 to PKR 2,186.2), Lipton Tea (**-18.0%**), Cooking Oil 5L Tin (**-8.6%**), Mustard Oil (**-4.9%**), and Vegetable Ghee (**-1.5% to -2.2%**).
- **The seasonality illusion:** While 21 items fell by 5% or more from their individual 2023–2025 peaks, the steepest declines reflected transient harvest or weather shocks rather than structural deflation. Tomatoes dropped **-71.0%** from their October 2025 spike (PKR 264.6 to PKR 76.7) yet remained **+81.5%** above May 2023 (PKR 42.3), and Onions dropped **-55.0%** from their March 2024 peak (PKR 221.6 to PKR 99.6) yet remained **+76.9%** above May 2023 (PKR 56.3).

## Interpretation
These findings resolve Pakistan's price paradox by distinguishing **disinflation** (a slowdown in the rate at which prices rise) from **deflation** (an actual fall in retail price levels). When headline CPI fell from 38.0% to 0.3%, food prices stopped surging rapidly, but they stabilized on a permanently higher plateau rather than reverting to 2023 levels. Temporary supply disruptions in perishable crops create sharp spikes whose subsequent normalization looks like price relief on peak-to-end metrics, even though baseline prices remain 77–82% higher than in May 2023. Meanwhile, staples, meat, and dairy exhibit asymmetric upward price stickiness—higher energy, transport, and input costs pass through into retail prices rapidly, while nominal prices rarely adjust downward once established. Because this analysis is descriptive, it documents empirical price trajectories without establishing causal supply-and-demand elasticities.

## Limitations
1. **Unweighted basket comparison:** Official PBS SPI indices weight items by household expenditure shares across income quintiles; our analysis evaluates unweighted average retail prices across 32 food items to isolate item-level price stickiness.
2. **SPI window truncation:** While our CPI reference series begins in January 2018, the harmonized monthly SPI item panel begins in March 2023, so pre-2023 item-level prices are outside the observation window.
3. **National urban aggregation:** PBS SPI monthly prices represent national averages across 17 urban centers and do not capture regional or rural retail price dispersion.
4. **Descriptive scope:** The study identifies empirical group patterns and price stickiness rather than causal econometric attribution.

## Conclusion and prescriptive recommendations
Macroeconomic disinflation between May 2023 and April 2025 curbed the speed of inflation in Pakistan without restoring household food purchasing power: two-thirds of essential SPI food items ended 2025 above their May 2023 prices, with persistent upward ratcheting in staples, meat, and dairy. Based directly on our empirical findings, we recommend two targeted actions:

1. **Dampen seasonal perishable spikes (linked to the +25.2% mean perishable rise and -71.0% tomato / -55.0% onion spike reversals):**
   * **What:** Expand decentralized cold-chain storage and farm-to-market logistics to smooth seasonal supply gluts and shortages.
   * **Who:** Provincial agriculture departments and agricultural market committees.
   * **Where:** Wholesale produce markets supplying Pakistan's 17 major urban SPI centers.
   * **How will we know:** Track monthly PBS SPI produce series to verify that raw peak-to-end volatility converges closer to the 12-month smoothed trend (`-2.4%` median).

2. **Counter downward price stickiness in staples and dairy (linked to +42.6% sugar and +19.5% to +56.3% milk price increases):**
   * **What:** Pair timely strategic buffer-stock releases with transparent wholesale-to-retail margin audits so falling input costs pass through to consumers.
   * **Who:** Ministry of National Food Security & Research and district price-control authorities.
   * **Where:** Urban retail grocery and dairy markets across the 17 SPI cities.
   * **How will we know:** Monitor monthly PBS SPI staple and dairy prices for stabilization below December 2025 peak levels and narrower retail markups.

## Team contribution statement
- **Member 1 (Muhammad Basim Farooqui):** GitHub repository management, CPI data compilation, disinflation cycle dates, `project_charter.md`, and `README.md`.
- **Member 2 (Muhammad Umer Khan):** PBS SPI raw data ingestion, 2023–2025 cleaning pipeline (`scripts/02`–`06`), `02-data-source-and-dictionary.md`, and `03_data_quality_log.md`.
- **Member 3 (Hammad Hamza):** Statistical analysis (`03_analysis.ipynb`), perishable vs. staple classification, output tables (`outputs/`), and figures (`figures/fig1`–`fig3`).
- **Member 4 (Haniya Ismail):** End-to-end notebook reproducibility check, `07_final_report.md`, `05_gen_AI_use_log.md`, `06_weekly_progress_log.md`, and 5-minute presentation (`08_presentation_plan.md`).

All members reviewed the final report and can explain the analysis.