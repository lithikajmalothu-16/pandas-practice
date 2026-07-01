# Pandas Practice

Practice exercises for reading and cleaning data with pandas, using a synthetic energy consumption dataset.

## Contents

- `pandas_reading_data_practice.ipynb` — 10 exercises covering:
  - Loading data and inspecting shape/dtypes
  - Finding missing values and duplicates
  - Converting messy strings to datetime (`errors='coerce'`)
  - Groupby aggregation (`mean`, `sum`)
  - Boolean filtering with multiple conditions
  - Extracting date parts (`.dt.month`)
  - Ranking with `nlargest`
  - Reshaping with `pivot_table`
- `energy_consumption_practice.csv` — 557 rows of synthetic daily energy data (region, energy source, consumption, price, temperature) with intentional missing values, duplicates, and malformed dates for cleaning practice.

## Skills covered

`read_csv` · `isnull()` · `duplicated()` / `drop_duplicates()` · `pd.to_datetime()` · `groupby()` · boolean masking · `pivot_table()`
