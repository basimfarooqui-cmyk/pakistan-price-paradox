# Weekly Progress Log

## Meeting record — Week 1 (Project Setup & Data Scoping)
- **Team:** Pakistan Price Paradox (`basimfarooqui-cmyk/pakistan-price-paradox`)
- **Week:** 1
- **Meeting date:** 2026-11-15
- **Attendees:** Muhammad Basim Farooqui, Muhammad Umer Khan, Hammad Hamza, Haniya Ismail
- **Duration:** 35 minutes

### Completed since last meeting
- Confirmed the core research question examining post-May 2023 disinflation vs. retail food price persistence in Pakistan.
- Initialized the GitHub repository, `project_charter.md`, and `README.md`.
- Collected monthly headline CPI data (Jan 2018 – Dec 2025) and pinned disinflation milestones: May 2023 peak (`38.0%`) to April 2025 trough (`0.3%`).

### Decisions
- Keep the project strictly descriptive; focus on empirical price trajectories rather than causal forecasting models.
- Compare perishable foods against non-perishable staples across the 32 core food items in the PBS Sensitive Price Indicator (SPI).

### Tasks
| Task | Owner | Due | Status |
|---|---|---|---|
| Finalize `project_charter.md` and `cpi_monthly_clean.csv` | Muhammad Basim Farooqui | 2026-11-17 | Complete |
| Gather 34 monthly PBS SPI releases (Mar 2023 – Dec 2025) | Muhammad Umer Khan | 2026-11-19 | Complete |
| Draft data dictionary and quality log templates | Muhammad Umer Khan | 2026-11-21 | Complete |
| Set up GenAI use log and documentation templates | Haniya Ismail | 2026-11-22 | Complete |

### Blockers / help needed
2025 PBS SPI releases were published in `.xlsx` format while 2023–2024 releases were in `.csv` format; team agreed to write separate year-level cleaning scripts before combining.

### Next meeting
2026-11-22

---

## Meeting record — Week 2 (Data Cleaning & Exploratory Analysis)
- **Team:** Pakistan Price Paradox (`basimfarooqui-cmyk/pakistan-price-paradox`)
- **Week:** 2
- **Meeting date:** 2026-11-22
- **Attendees:** Muhammad Basim Farooqui, Muhammad Umer Khan, Hammad Hamza, Haniya Ismail
- **Duration:** 40 minutes

### Completed since last meeting
- Cleaned and merged 2023, 2024, and 2025 SPI datasets into `data/processed/spi_2023_2025_clean.csv` (`32` food items).
- Completed `02-data-source-and-dictionary.md` and `03_data_quality_log.md`.

### Decisions
- Classify items into `Perishable` (13 items), `Staple` (17 items), and `Other food` (2 prepared items: Cooked Daal, Loose Curd).
- Compute both raw `peak_to_end_pct` and 12-month rolling smoothed `peak_to_end_smoothed_pct` alongside `may2023_to_end_pct` to separate seasonal produce spikes from structural price stickiness.

### Tasks
| Task | Owner | Due | Status |
|---|---|---|---|
| Produce `group_summary.csv` and `peak_to_end_table.csv` | Hammad Hamza | 2026-11-28 | Complete |
| Generate `fig1_peak_to_end.png`, `fig2_indexed_trends.png`, and `fig3_growth_pre_vs_post.png` | Hammad Hamza | 2026-11-29 | Complete |
| Draft limitations and synthesis sections | Haniya Ismail | 2026-12-03 | Complete |
| Merge branches and run full reproducibility check | Haniya Ismail | 2026-12-06 | Complete |

### Blockers / help needed
No blocker. Team merged `member_2_spi_cleaning` and `member_3_analysis` into `main` ahead of final review.

### Next meeting
2026-12-06

---

## Meeting record — Week 3 (Final Synthesis, Reproducibility & Presentation)
- **Team:** Pakistan Price Paradox (`basimfarooqui-cmyk/pakistan-price-paradox`)
- **Week:** 3
- **Meeting date:** 2026-12-06
- **Attendees:** Muhammad Basim Farooqui, Muhammad Umer Khan, Hammad Hamza, Haniya Ismail
- **Duration:** 30 minutes

### Completed since last meeting
- Merged all feature branches into `main` and executed `Kernel -> Restart & Run All` across all cleaning and analysis notebooks with zero errors.
- Completed `07_final_report.md`, `05_gen_AI_use_log.md`, `06_weekly_progress_log.md`, and `08_presentation_plan.md`.

### Decisions
- Present exact unweighted item-level percentages from `outputs/group_summary.csv` and `outputs/peak_to_end_table.csv` in both the report and 5-minute presentation.
- Explicitly note why predictive modeling was omitted and structure prescriptive recommendations using the What/Who/Where/How framework.

### Tasks
| Task | Owner | Due | Status |
|---|---|---|---|
| Finalize `07_final_report.md` and `08_presentation_plan.md` | Haniya Ismail | 2026-12-06 | Complete |
| Push Member 4 branch and merge deliverables | Haniya Ismail | 2026-12-06 | Complete |
| Final team rehearsal of 5-minute presentation | All Members | 2026-12-07 | In progress |

### Blockers / help needed
No blocker. Repository is clean, reproducible, and ready for submission.

### Next meeting
Final Submission & Presentation