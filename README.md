# Demographic Data Analyzer

A Pandas analysis script built on the 1994 Census demographic dataset (`adult.data.csv`).

## What It Calculates

Inside `calculate_demographic_data()` in `demographic_data_analyzer.py`, the script computes:

* Race distribution counts as a Pandas `Series` (`race_count`)
* Average age of men (`average_age_men`)
* Percentage of people with a Bachelor's degree (`percentage_bachelors`)
* Share of `>50K` earners among those with vs. without advanced education (`Bachelors`, `Masters`, `Doctorate`)
* Minimum weekly work hours (`min_work_hours`) and the `>50K` percentage among workers at that minimum (`rich_percentage`)
* Country with the highest share of `>50K` earners and its percentage (`highest_earning_country`, `highest_earning_country_percentage`)
* Most common occupation for `>50K` earners in India (`top_IN_occupation`)

## Files

* `demographic_data_analyzer.py` — Pandas analysis logic (`calculate_demographic_data`)
* `main.py` — Runs the function and executes `test_module.py`
* `test_module.py` — Unit tests checking expected values and rounding
* `adult.data.csv` — 1994 Census dataset

## Run Locally

Open a terminal in the project folder and run:

```bash
python main.py
```