# NYC Trips with Spark on Databricks

[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)](https://www.databricks.com/)
[![PySpark](https://img.shields.io/badge/PySpark-3776AB?style=flat&logo=python&logoColor=white)](https://spark.apache.org/docs/latest/api/python/)

This folder holds **Q2** of Homework 3: analyze NYC taxi-style trip data in **Databricks** using **Spark DataFrames in Python**.

## Technology

- **Apache Spark** (DataFrame / Dataset API)
- **Databricks** (hosted Spark; no local Spark install required)

### Showing Spark & Databricks on GitHub

GitHub’s **language bar** only reflects **file types** (e.g. **Python** from `.ipynb`). It does **not** list frameworks like Spark or Databricks as separate languages.

To show this stack on the repo:

1. On GitHub: **Settings → General** (or the repo **About** box) → **Topics** → add e.g.  
   `apache-spark`, `pyspark`, `databricks`, `spark-sql`, `data-engineering`, `nyc-taxi`, `cse6242`
2. Keep the **badges** above in this README so visitors see **Spark** and **Databricks** at a glance.

## Data files

| File | Role |
|------|------|
| **`hw3q2-data/nyc-tripdata.csv`** | Trip records (pickup/dropoff times, locations, distance, fare, etc.) |
| **`hw3q2-data/taxi_zone_lookup.csv`** | Maps **LocationID** → zone name, borough, etc. |

In the **course template** on Databricks, data is loaded with **inferred schema**. The skeleton **filters** trips to:

- **Pickup ≠ dropoff** (`PULocationID` ≠ `DOLocationID`)
- **`trip_distance` > 2.0**

**All graded tasks must use this filtered DataFrame** (or you will get wrong answers).

## Deliverables (Gradescope)

Submit **all** of the following:

| File | Description |
|------|-------------|
| **`q2.dbc`** | Databricks archive exported from your workspace (see Databricks Setup Guide) |
| **`q2.ipynb`** | Notebook exported from Databricks (`.ipynb`) |
| **`q2_results.csv`** | Pasted outputs from `display()` / `show()` for each task section |

**`q2_results.csv`:** Copy results into the **pre-formatted sections** in the template. Do **not** change headers/layout outside filling in values. Prefer UTF-8 CSV if you see encoding errors. Use spreadsheet software carefully so the file stays valid CSV.

## Important rules

| Rule | Detail |
|------|--------|
| **API** | Use **Spark DataFrame operations** only (e.g. `select`, `filter`, `groupBy`, `join`, `agg`, `window`). |
| **No SQL magic** | Do **not** use `%sql`, `%r`, etc. to change the default language. |
| **No full SQL strings** | Do **not** use `spark.sql("SELECT ...")` for the homework logic — use the DataFrame API (e.g. `df.select(...)`, not raw SQL). |
| **Browser** | Use **Firefox, Safari, or Chrome** for Databricks setup. |
| **Types** | Slightly higher precision (e.g. double vs float) or wider integer types are usually accepted where noted in the PDF. |

## Tasks (point breakdown)

Work in the provided **`q2`** notebook template on Databricks.

1. **Top 5 locations — popularity**  
   - **(a)** Dropoff: by **`DOLocationID`**, count popularity, **descending**; ties → **lower `DOLocationID` first**. **[2 pts]**  
   - **(b)** Pickup: by **`PULocationID`**, same tie-break with **lower `PULocationID` first**. **[2 pts]**

2. **Top 3 LocationIDs by overall activity [4 pts]**  
   **Activity** at a LocationID = **pickups at that ID + dropoffs at that ID** (each trip counts as **one** pickup / **one** dropoff, not by passenger count). Ties → **lower LocationID first**.

3. **Borough totals [4 pts]**  
   For each borough (Manhattan, Brooklyn, Queens, Staten Island, Bronx, **Unknown**, **EWR**), sum **overall activity** (as in part 2) over all zones in that borough. Sort by **total activity descending**.

4. **Top 2 weekdays by average daily pickups [5 pts]**  
   **Day of week** as **full English name** (e.g. `"Monday"`, not `1` or `"Mon"`).  
   **Average** = for that weekday, average **per-calendar-date** pickup counts (e.g. all Mondays in the data: sum pickups per date ÷ number of distinct dates).  
   Pickup time column is **`yyyy-MM-dd`** style where applicable. Return the **top 2** weekdays with **highest** such averages, **descending**.

5. **Brooklyn: busiest zone per hour [6 pts]**  
   For each **hour 0–23** (in order), which **Brooklyn** zone has the **most pickups** (using lookup for borough)? **Include all dates** when counting.

6. **Manhattan: largest day-over-day pickup % increases in January [7 pts]**  
   Find **3 distinct calendar days in January** (across **all years** in the data) with the **largest positive % change** in Manhattan pickups vs the **previous day**. Order from **largest % increase** to smallest.  
   **Exclude** the jump from **Dec 31 → Jan 1**.

Record outputs in **`q2_results.csv`** under the matching sections.

## Local folder layout (example)

```
Q2/
  README.md
  q2.ipynb          # copy/export from Databricks for submission
  q2_results.csv    # filled from notebook outputs
  hw3q2-data/
    nyc-tripdata.csv
    taxi_zone_lookup.csv
```

**`q2.dbc`** is produced in Databricks when you export the notebook/workspace as instructed.

## Troubleshooting

| Issue | What to try |
|--------|-------------|
| Wrong counts vs autograder | Confirm you **only** use the **filtered** DataFrame (PU≠DO, distance>2). |
| `q2_results.csv` errors | Keep **section structure**; save as **UTF-8**; align rows/columns with the template. |
| Pandas / Series errors when editing CSV | Match **exact** columns/rows the template expects. |

## Version

Instructions follow **HW3 Version 0** (see course PDF). Check **Ed** / Canvas for updates.
