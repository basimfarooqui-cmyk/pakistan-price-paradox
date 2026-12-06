# GenAI Use and Verification Log

## Team disclosure
We used generative AI assistants (ChatGPT and Gemini) to organize report and presentation headings, troubleshoot Python `pandas` and `matplotlib` errors, and verify Git branch-merging commands. We did not use AI-generated numbers as evidence; every statistical value in our report, tables, and charts was computed directly from official Pakistan Bureau of Statistics (PBS) CPI and SPI datasets inside our Jupyter notebooks.

## Activity record
| Date | Task | AI assistance | Human verification | Outcome |
|---|---|---|---|---|
| 2026-11-18 | Standardize raw PBS SPI files across 2023–2025 | Suggested `pandas` string-cleaning and regex patterns to harmonize inconsistent item names across monthly CSV and `.xlsx` files | Muhammad Umer Khan inspected unique item counts (`32` food items) and cross-checked cleaned rows against original PBS files | Accepted after row-count and unit verification |
| 2026-11-24 | Troubleshoot `FileNotFoundError` and `KeyError` in merging scripts | Explained relative directory traversal in Jupyter and column-name mismatches between 2024 CSVs and 2025 Excel workbooks | Team ran `scripts/06-spi-combine-dataset.ipynb` end-to-end and verified zero missing monthly gaps in `spi_2023_2025_clean.csv` | Accepted after test |
| 2026-11-29 | Refine chart labels and visual readability | Suggested clearer axis titles and diverging color palettes for peak-to-end bar charts and indexed trend lines | Hammad Hamza compared plotted values directly against `outputs/peak_to_end_table.csv` and `outputs/group_summary.csv` | Used chart formatting; kept exact script outputs |
| 2026-12-06 | Git branch merging and final report synthesis | Provided Git merge commands to combine teammate branches and structured the final report, weekly progress log, and 5-minute presentation plan | Haniya Ismail executed `Kernel -> Restart & Run All` across all notebooks and verified every number against exported CSV outputs | Accepted after full reproducibility check |

## Verification checklist
- [x] No personal or confidential information was entered.
- [x] AI-suggested code was read and tested by a team member.
- [x] Numerical claims were checked against the CSV or notebook output.
- [x] Unsupported explanations were removed.
- [x] AI assistance is disclosed.
- [x] Team members can explain the submitted work.