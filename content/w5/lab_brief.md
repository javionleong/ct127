# Week 5 — Lab Brief 5: Data Manipulation and Transformation, part 1

## Preface

This week you use the clean green taxi table from week 4 to answer questions. Week 4 made the data fit to use. This week you reshape it for a question: select, filter and sort rows (data wrangling), build new columns that serve a question (feature engineering), and summarise by group. Some of this you met in weeks 2 and 4; the notebook checks that you remember it and teaches what is new. The lab is T4 part 1: 120 minutes in your Codespace, in one notebook, `transform.ipynb`, in the `w5/` folder. Zone names come in week 6 with the merge, so this week works with location IDs and the labels from the data dictionary.

## Learning outcomes

- Apply the decisions for missing values: drop a column, flag a gap, fill with a label or a value
- Filter rows with `isin`, `between` and `query`, and check each filter with `mask.sum()`
- Sort rows with `ascending=False` and take the top rows with `nlargest`
- Build new columns with `assign`, `np.where`, `np.select` and `pd.cut`, and handle division by zero
- Summarise by group with `groupby`, `size`, `count` and named aggregation, with one key and with two
- Compare each row with its group using `transform`, and compute shares and ranks
- Answer a question with one method chain and one written sentence

## Before the lab

- Fetch the week 5 files into your Codespace with the steps in the README. Confirm that `w5/` holds `transform.ipynb`.
- Confirm that the `w5/data/` folder holds `green_2026_q3_clean.parquet`. This is a copy of the week 4 output, so everyone's counts match the numbers in the notebook. It has 127,686 rows.
- Read the lecture notes on the dplyr-to-pandas map and the assignment brief.

### Files in w5

| File | Role | What it holds |
| --- | --- | --- |
| `transform.ipynb` | Work here | Explanations, worked examples, check cells and your turn cells |
| `data/green_2026_q3_clean.parquet` | Input | The clean trip table from week 4, with `duration_min`. Comes with the week 5 files |
| `data/processed/green_2026_q3_features.parquet` | Output | The clean table plus the new columns, used in week 6 |
| `q1_tip_by_hour.csv`, `q2_weekday_by_month.csv`, `q3_airport_vs_rest.csv` | Output | The answers to the three questions in Part 9 |

### Labels in the clean table

| Column | Labels |
| --- | --- |
| `payment_type` | Flex Fare trip, Credit card, Cash, No charge, Dispute, Unknown, Voided trip |
| `RatecodeID` | Standard rate, JFK, Newark, Nassau or Westchester, Negotiated fare, Group ride, Null or unknown |
| `trip_type` | Street-hail, Dispatch |

Cash tips are not recorded, so `tip_amount` is 0 for cash trips.

## Key syntax

### From earlier weeks

The notebook checks that you remember these. Write each from memory first.

| Code | What it does | Met in |
| --- | --- | --- |
| `df.dtypes`, `df.isna().sum()` | Types, and the number of blanks in each column | Weeks 2 and 4 |
| `df[["a", "b"]]` | Select columns | Week 4 |
| `df[mask]`, `&`, `\|`, `~` | Keep the rows where a mask is True; and, or, not, each condition in brackets | Week 4 |
| `df.loc[mask, ["a", "b"]]` | Choose rows and columns together | Week 2 |
| `df.sort_values(["a", "b"])` | Sort the rows | Week 4 |
| `s.dt.hour`, `s.dt.day_name()`, `s.dt.month` | Parts of a date column | Week 4 |
| `np.where(cond, a, b)` | One of two values per row | Week 2 |

### New this week

| dplyr | pandas | Example |
| --- | --- | --- |
| `filter(a %in% x)` | `s.isin(list)` | `df["RatecodeID"].isin(["JFK", "Newark"])` |
| `filter(between(a, lo, hi))` | `s.between(lo, hi)` | `df["fare_amount"].between(20, 60)` |
| `filter(...)` as a string | `df.query("...")` | `df.query("trip_distance > 10")` |
| `arrange(desc(a))` | `sort_values(..., ascending=False)` | `df.sort_values("fare_amount", ascending=False)` |
| `slice_max(a, n = 10)` | `nlargest(n, col)` | `df.nlargest(10, "total_amount")` |
| `replace_na()` | `s.fillna(value)` | `df["congestion_surcharge"].fillna(0)` |
| `select(-a)` | `df.drop(columns=...)` | `df.drop(columns="ehail_fee")` |
| `mutate(x = ...)` | `df.assign(x=lambda d: ...)` | `df.assign(fare_per_mile=lambda d: d["fare_amount"] / d["trip_distance"])` |
| `case_when` | `np.select([c1, c2], [v1, v2], default=...)` | `np.select([hour < 6, hour < 12], ["night", "morning"], default="later")` |
| `cut` | `pd.cut(s, bins, labels)` | `pd.cut(s, bins=[0, 1, 3, 10, 500], labels=[...])` |
| `group_by(a) %>% summarise(...)` | `groupby("a").agg(name=(col, stat))` | `df.groupby("pickup_hour").agg(trips=("fare_amount", "size"))` |
| `group_by(a) %>% mutate(...)` | `groupby("a")[col].transform(stat)` | `df.groupby("pickup_hour")["fare_amount"].transform("mean")` |
| `min_rank` | `groupby("a")[col].rank(...)` | `df.groupby("pickup_hour")["fare_amount"].rank(ascending=False)` |
| `count(a)` | `value_counts(normalize=True)` | `df["payment_type"].value_counts(normalize=True)` |

### Using the notebook

Work through `transform.ipynb` in order. Run each cell with Shift+Enter and read the text above it. Cells that begin with `# CHECK` repeat syntax from earlier weeks: write them from memory first. Cells that begin with `# YOUR TURN` practise the new syntax. Complete each one before you move on, because later cells use the result.

A filter or a group changes the rows you see, so print `len(df)` or `mask.sum()` before you rely on a result. Feature engineering adds columns and never removes rows: `len(df)` stays the same after Part 6.

## Instructions

The lab debrief with solutions is released at the end of the week, so try every task first. Tasks you do not finish in the lab become homework.

### Part 1: Load

- Read `data/green_2026_q3_clean.parquet` into `df` and print `df.shape`. The table has 127,686 rows: the number your week 4 notebook ends with if you completed every step. Store it with `n_start = len(df)`.
- Check: show the type of every column.
- Print `df["payment_type"].unique()`. You need the exact labels for the filters in Part 4.

### Part 2: Missing values

- Check: count the missing values in every column and show only the columns with a gap.
- Drop `ehail_fee`: it is empty in every row.
- Add `no_passenger_info`, a flag that is True where `passenger_count` is missing. Keep the gap in `passenger_count`.
- Fill `RatecodeID` with `Null or unknown` and `payment_type` with `Unknown`. A category column only accepts labels it already has, so go through `astype("object")` and back to `"category"`.
- Your turn: fill `congestion_surcharge` with 0 and count the blanks that are left. Keep the gaps in `store_and_fwd_flag` and `trip_type`.
- Check that `len(df)` is still `n_start`. No rows are dropped.

### Part 3: Recall: select, filter and sort

- Check: select `lpep_pickup_datetime`, `tip_amount` and `total_amount` into `money`.
- Check: build `mask` for credit card trips longer than 10 miles, print `mask.sum()` and show five of these trips with `loc`.
- Check: sort by `fare_amount`, then `trip_distance`, and show the first five rows.

### Part 4: Filter with lists, ranges and strings

- Practise `isin`, `between` and `query` on the small `orders` table.
- Count the airport trips (`RatecodeID` of `JFK` or `Newark`) with `isin`, and the trips with a fare from 20 to 60 with `between`.
- Write the Part 3 credit card filter again with `query` and confirm that the count is the same.
- Your turn: count the trips paid by cash or credit card with a fare from 20 to 60, with a mask and then with `query`. The two counts must match.

### Part 5: Sort and take the top rows

- Sort the `orders` table with `ascending=False`, then with `ascending=[True, False]`, and take rows with `nlargest` and `nsmallest`.
- Sort the trips by `fare_amount` from high to low, then by `trip_distance`. Take the ten highest `total_amount` values with `nlargest`.
- Read the top rows. A very high fare with a short distance is worth a note in a markdown cell.
- Your turn: show the five trips with the longest `duration_min`.

### Part 6: New columns

A feature is a new column built to help answer a question. This part adds columns and removes no rows.

- Check: add `pickup_hour`, `pickup_day` and `pickup_month` from `lpep_pickup_datetime`.
- Add `is_weekend` with `isin`.
- Use `assign` to add `speed_mph = trip_distance / (duration_min / 60)` and `fare_per_mile = fare_amount / trip_distance`. A zero distance or duration gives `inf`: count the `inf` values, replace them with NaN using `replace([np.inf, -np.inf], np.nan)` and count the NaN values.
- Check: add `tip_pct` with `np.where`, for credit card trips only. Cash tips are not recorded, so `tip_pct` is NaN for every other payment type.
- Add `distance_band` with `pd.cut` (bins 0, 1, 3, 10 and 500 miles, with `include_lowest=True`) and `time_of_day` with `np.select` (night 0 to 5, morning 6 to 11, afternoon 12 to 17, evening 18 to 23). Check both with `value_counts()`.
- Your turn: in one `assign` call, add `fare_per_minute` and `is_long` (10 miles or more), replace `inf` in `fare_per_minute`, and count the long trips. Then remove both columns with `drop(columns=[...])`.
- Print the list of columns you added. The row count must be unchanged.

### Part 7: Group and summarise

A group summary turns many trips into one row per group. Say what one row stands for before you read the numbers.

- Practise `groupby`, `size`, `count` and named aggregation on the small `sales` table.
- Group the trips by `pickup_hour` with `agg(trips=("fare_amount", "size"), mean_fare=("fare_amount", "mean"))`.
- Group by `payment_type` with `observed=True` and compare `size` with `count` on `tip_pct`. `count` skips NaN and `size` counts every row.
- Add `median_fare`, `mean_distance` and `median_tip_pct` to the hourly summary. Check that the hourly trips add up to `len(df)`.
- Group by `pickup_month` and `pickup_day` with `as_index=False`, sort by trips from high to low and print the top five rows. Write one sentence about what you see.
- Your turn: find the mean `fare_amount` and mean `fare_per_mile` for each `distance_band`, and show the band with the highest fare per mile with `idxmax()`.

### Part 8: Compare each row with its group

- Run `value_counts(normalize=True)` on `payment_type` and on `pickup_month` for the shares.
- Add `hour_mean_fare` with `transform("mean")` and `fare_vs_hour = fare_amount - hour_mean_fare`. `agg` returns one row per group; `transform` returns one value per trip. Check the length.
- Add `fare_rank` with `rank(method="first", ascending=False)` inside each pickup hour. Count the rows with a rank of 3 or less and compare it with 24 hours times 3.
- Your turn: make `fare_share`, the share of each fare in the total fare of its pickup hour, and check that the shares of each hour add up to 1.

### Part 9: Three questions

Write each answer as one method chain, one step per line inside brackets, and one sentence in a markdown cell. Save each result as a CSV file in `w5/`. Use `index=False`, except when the table's index holds the row labels (question 2 if you use `unstack`).

- Question 1: which pickup hour has the highest median tip percentage for card trips? Read the given chain, then write the answer sentence. Saved as `q1_tip_by_hour.csv`.
- Question 2, your turn: how do weekday trip counts change from July to September? Group by `pickup_day` and `pickup_month`, count, then `unstack("pickup_month")` and `reindex` the weekdays. Save as `q2_weekday_by_month.csv`.
- Question 3, your turn: what share of trips are airport trips, and how does their mean fare compare with the rest? Save as `q3_airport_vs_rest.csv`.

### Part 10: Save

- Check: save the table with its new columns to `data/processed/green_2026_q3_features.parquet` with `index=False`. You use it in week 6.
- Check: read it back and show the types. Print `n_start` and `len(df)`: they must match.
- Restart the kernel and choose Run All. Every cell must run with no error.

## Homework

Answer 17 questions about the NYC flights data on your own, using the syntax from this lab. The data, questions and submission are in `homework.md`. Due before the week 6 lab.

## Self-study

Python for Data Analysis, 3rd edition, by Wes McKinney (free web version): [chapter 5, Getting Started with pandas](https://wesmckinney.com/book/pandas-basics), and [chapter 10, Data Aggregation and Group Operations](https://wesmckinney.com/book/data-aggregation), sections 10.1 and 10.2.

## Common errors

For errors not listed, ask the lecturer or debug responsibly with AI.

| Where | Error or symptom | Resolution |
| --- | --- | --- |
| Part 1 | `FileNotFoundError` | `w5/data/green_2026_q3_clean.parquet` is missing, or the notebook is not in `w5/`; fetch the week 5 folder again |
| Part 1 | The row count is not 127,686 | The file in `w5/data/` was changed; fetch the week 5 folder again to get the original |
| Part 2 | `KeyError: 'ehail_fee'` | The drop cell ran twice; restart the kernel and run from the top |
| Part 2 | `Cannot setitem on a Categorical with a new category` | `fillna` on a category column; go through `astype("object")` first |
| Part 3 | `ValueError: The truth value of a Series is ambiguous` | Use `&`, `\|` and `~` with brackets around each condition, not `and` or `or` |
| Part 3 | A filter keeps 0 rows | The label is misspelled or the condition is reversed; check `mask.sum()` and `unique()` |
| Part 4 | `query()` fails on a column name | Wrap names with spaces or odd characters in backticks |
| Part 6 | `KeyError: 'pickup_hour'` | The date-parts check cell is still empty |
| Part 6 | `Can only use .dt accessor with datetimelike values` | The column is text; convert with `pd.to_datetime` |
| Part 6 | `SettingWithCopyWarning` | The frame came from a filter; add `.copy()` or use `assign` |
| Part 6 | `inf` in `speed_mph` or `fare_per_mile` | A zero distance or duration is left; replace `np.inf` with NaN |
| Part 6 | Mean `tip_pct` is very low | Cash trips are included; set `tip_pct` to NaN for non-card trips |
| Part 7 | `size` and `count` give different numbers | `count` skips NaN; `size` counts every row |
| Part 7 | `KeyError` in named aggregation | The source column is misspelled or not created yet |
| Part 7 | The result has a MultiIndex that is hard to read | Use `reset_index()` or `as_index=False` |
| Part 7 | Empty groups with zero counts, or a `FutureWarning` about `observed` | The key is a category; pass `observed=True` |
| Part 8 | `Length of values does not match length of index` | You used `agg` where a column needs `transform` |
| Part 10 | Parquet error on save | `data/processed/` is missing; run the first cell of the notebook |

## Open points

- [ ] Confirm the three questions and record their answers in the Lesson Flow checkpoints
- [ ] Add `w5/` and the `green_2026_q3_features.parquet` output to the Codespace Structure
- [ ] Write the assignment brief; it is briefed in the last 20 minutes of the week 5 lecture
