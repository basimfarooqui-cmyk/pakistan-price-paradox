# Presentation Plan (5 minutes)

## Slide 1 — Question and scope (0:00 – 0:50)
**Headline:** Pakistan's Price Paradox: Why didn't life get cheaper when inflation fell from 38.0% to 0.3%?  
**Visual:** Title slide highlighting the May 2023 CPI peak (38.0%) vs. April 2025 trough (0.3%) alongside the research question.  
**Speaker notes:** Introduce the paradox: between May 2023 and April 2025, Pakistan's headline CPI inflation dropped dramatically from 38.0% to 0.3%, yet household grocery bills remained high. State our descriptive research question: across 32 essential food items in the PBS Sensitive Price Indicator (SPI) from March 2023 to December 2025, did prices actually fall below peak levels or merely rise more slowly—and how did perishables differ from non-perishable staples?

## Slide 2 — Dataset and quality checks (0:50 – 1:45)
**Headline:** Harmonizing PBS CPI (2018–2025) and 34 months of SPI food prices (2023–2025)  
**Visual:** Pipeline diagram (`PBS CPI + 34 monthly SPI CSV/Excel releases` -> `cleaning & unit standardization` -> `32 food items: 13 Perishables, 17 Staples, 2 Other`).  
**Speaker notes:** Explain how we paired monthly CPI data (2018–2025) to date the disinflation cycle with 34 monthly PBS SPI releases (March 2023 – December 2025). Summarize our quality checks: unified inconsistent item names across CSV and `.xlsx` files, verified PKR retail units, removed non-food utilities, and classified the 32 food items into 13 Perishables, 17 Staples, and 2 Other prepared foods. Also note why we skipped predictive modeling: our 34-month descriptive dataset lacks exogenous supply/macro predictors for reliable forecasting.

## Slide 3 — Peak-to-end drops vs. the seasonality illusion (1:45 – 2:45)
**Headline:** Steep peak-to-end drops reflect seasonal produce spikes, not broad deflation  
**Visual:** `figures/fig1_peak_to_end.png` (Peak-to-end % price change across all 32 SPI items).  
**Speaker notes:** Walk through Figure 1. While 21 items fell by 5% or more from their individual 2023–2025 peaks, the steepest declines are transient seasonal produce spikes: Tomatoes fell -71.0% from their Oct 2025 peak (PKR 264.6 to PKR 76.7) yet remained +81.5% above May 2023; Onions fell -55.0% from March 2024 yet remained +76.9% above May 2023. Smoothing with a 12-month rolling average shrinks the perishable median drop from -13.0% to just -2.4%.

## Slide 4 — Disinflation ≠ Deflation: Perishables vs. Staples since May 2023 (2:45 – 3:55)
**Headline:** 65.6% of essential foods ended 2025 more expensive than at the May 2023 peak  
**Visual:** `figures/fig2_indexed_trends.png`, `figures/fig3_growth_pre_vs_post.png`, and the `group_summary.csv` comparison table.  
**Speaker notes:** Present our core comparison. Overall, 21 of 32 items (65.6%) ended December 2025 higher than in May 2023. Perishables rose +25.2% on average—led by Powdered Milk (+56.3%), Beef (+54.1%), and Mutton (+31.9%) closing at all-time highs. Staples rose +11.3% on average (Chilies Powder +54.5%, Sugar +42.6%, Moong Dal +34.8%) and showed strong downward stickiness, with meaningful net relief confined mainly to Wheat Flour (-18.9%) and Cooking Oil/Ghee (-1.5% to -8.6%).

## Slide 5 — Actions, limits, and conclusion (3:55 – 5:00)
**Headline:** Disinflation stabilized prices on a higher plateau—without restoring purchasing power  
**Visual:** 2 prescriptive action cards (cold-chain storage for perishables; buffer-stock & margin monitoring for staples/dairy) + 4 methodological limitations.  
**Speaker notes:** Conclude with two data-linked actions: provincial agriculture departments should expand cold-chain storage in wholesale markets across the 17 SPI cities to dampen perishable spikes, while food security authorities should pair buffer releases with retail margin audits in staples and dairy. Acknowledge limitations: unweighted urban averages, March 2023 SPI start, and descriptive scope.

## Likely questions
**Q: Why did wheat flour drop by 18.9% while sugar, meat, and dairy kept rising?**  
A: Wheat flour declined from PKR 2,696.4 in May 2023 to PKR 2,186.2 in December 2025 following domestic harvest recovery and supply adjustments, whereas meat, dairy, and sugar faced persistent feed, energy, and processing cost pressures that prevented downward price adjustment.

**Q: Why didn't you build a predictive model?**  
A: Our research question is descriptive, and our 34-month aggregated item panel lacks exogenous weather, fuel, and farm-gate input variables needed to train a reliable forecasting model.

**Q: Does a 71% drop in tomato prices mean consumers paid less than in 2023?**  
A: No—that 71.0% drop is measured from a brief October 2025 supply spike (PKR 264.6/kg). Even at PKR 76.7/kg in December 2025, tomatoes were still 81.5% more expensive than in May 2023 (PKR 42.3/kg).