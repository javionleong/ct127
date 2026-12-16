# Week 5 homework: transform the NYC flights data

Work alone. Use pandas to answer 17 questions about every flight that left New York City in 2013. The questions use the syntax from the week 5 lab (`isin`, `between`, `query`, `nlargest`, `assign`, `np.select`, `pd.cut`, `groupby`, `transform`, `rank`, method chains) and the syntax from earlier weeks.

## The data

The table has one row per flight from Newark (`EWR`), JFK (`JFK`) or LaGuardia (`LGA`): 336,776 rows and 19 columns.

| Column | Holds |
| --- | --- |
| `year`, `month`, `day` | Scheduled departure date |
| `dep_time`, `arr_time` | Actual departure and arrival time, written as `hhmm` (517 is 5:17) |
| `sched_dep_time`, `sched_arr_time` | Scheduled times, written as `hhmm` |
| `dep_delay`, `arr_delay` | Delay in minutes. Negative means early |
| `carrier` | Two-letter airline code |
| `flight`, `tailnum` | Flight number and aircraft tail number |
| `origin`, `dest` | Airport codes |
| `air_time` | Minutes in the air |
| `distance` | Miles between the airports |
| `hour`, `minute` | Scheduled departure time, split into two columns |
| `time_hour` | Scheduled departure hour, as text |

A blank `dep_time` means the flight was cancelled. A blank `arr_delay` means the flight was cancelled or did not land where planned.

## Set up

Create a notebook, `lab5_homework.ipynb`, in `submissions/` and choose the `.venv` kernel. Run this in the first cell:

```
import numpy as np
import pandas as pd

url = "https://vincentarelbundock.github.io/Rdatasets/csv/nycflights13/flights.csv"
df = pd.read_csv(url, index_col=0)
```

`index_col=0` uses the first column of the file, which holds row numbers, as the index.

## Rules

- Answer each question in its own cell. Start the cell with a comment such as `# Q1` and print the answer.
- Questions marked **Explain** need one or two sentences in a markdown cell below the code.
- Do not loop over rows with `for`. Use the pandas methods from the lab.
- Do not change `df` after question 3. Create new tables and columns on `flown`.
- State any GenAI use in the first cell.

## Part 1: Missing values

1. How many rows and columns does `df` have? Show the type of each column, then the number of missing values for each column that has any.
2. Add a column `cancelled` to `df` that is `True` when `dep_time` is missing. What share of all flights was cancelled? Which origin has the highest cancelled share? (The mean of a `True` and `False` column is the share of `True`.)
3. Make a table `flown`: the rows of `df` where both `dep_delay` and `arr_delay` are present. How many rows did you drop? **Explain** why these rows cannot be used to study delays. Use `flown` from here on.

## Part 2: Filter and sort

4. Count the flights from `JFK` or `LGA` to `LAX`, `SFO` or `SEA` with a distance from 2,400 to 2,600 miles. Count them with a mask (`isin`, `between` and `&`), then with `query`. Print both counts.
5. Show the ten flights with the longest `dep_delay` (`carrier`, `flight`, `origin`, `dest`, `month`, `day`, `dep_delay`). Then show the five flights that left earliest, with the same columns.
6. How many flights left on time or early (`dep_delay` of 0 or less) but arrived more than 30 minutes late? What share of `flown` is that? Show `carrier`, `origin`, `dest` and `arr_delay` for the five with the largest `arr_delay`, using `loc`.

## Part 3: New columns

7. Add a column `date` to `flown` with the date of each flight. `pd.to_datetime` accepts a table whose columns are named `year`, `month` and `day`: `pd.to_datetime(flown[["year", "month", "day"]])`. Then add `weekday` (the name of the weekday) and `is_weekend`. Which weekday has the most flights?
8. In one `assign` call, add `speed_mph` (`distance` divided by `air_time` in hours) and `gain` (`dep_delay` minus `arr_delay`: the minutes a flight made up in the air). Show the five fastest flights. **Explain** whether the speeds are believable (a jet cruises at about 500 to 600 mph).
9. Add `delay_band` with `pd.cut` on `dep_delay`: `"on time or early"` (0 or less), `"minor"` (1 to 15), `"moderate"` (16 to 60) and `"severe"` (more than 60). Use `-np.inf` and `np.inf` as the outer edges. Show the share of flights in each band, rounded to 3 places, in the order of the bands.
10. Add `season` with `np.select` and `isin`: `"winter"` for December to February, `"spring"` for March to May, `"summer"` for June to August and `"autumn"` for September to November. How many flights are there in each season?

## Part 4: Group and summarise

11. For each `carrier`, find the number of flights, the mean and the median `dep_delay`, and `late_share`, the share of flights with a `dep_delay` above 15 minutes. Use named aggregation. Keep the carriers with at least 1,000 flights and show the five with the highest mean delay. **Explain** what the gap between the mean and the median of the worst carrier tells you about its delays.
12. Show a table of the mean `dep_delay`, rounded to 1 place, with one row per `origin` and one column per `month`. Use `groupby` with two keys and `unstack`. Which month has the highest mean at each origin? (`idxmax(axis=1)` gives it for every row.)

## Part 5: Compare with the group

13. Add `carrier_mean`, the mean `dep_delay` of each flight's carrier, with `transform`. Add `worse_than_carrier`, which is `True` when a flight's `dep_delay` is above `carrier_mean`. For each carrier, what share of flights is worse than its own carrier's mean? **Explain** why the shares are not near 50%.
14. For each `origin`, rank the flights by `dep_delay` from the longest, with every flight getting its own rank. Show the three longest delays of each origin: `origin`, `carrier`, `flight`, `month`, `day`, `dep_delay` and the rank, sorted by `origin` and rank.
15. For each pair of `origin` and `dest`, count the flights. Add `share`, the pair's share of all flights from the same origin. For each origin, show the five destinations with the most flights and their share, rounded to 3 places. (Use `groupby` with `size` or `agg`, `transform("sum")` and `rank`.)

## Part 6: One chain

16. Which five destinations with at least 5,000 flights have the highest mean `arr_delay`? Write it as one method chain in brackets, one step per line, ending with a table of `dest`, `flights` and `mean_arr_delay` rounded to 1 place. Then answer in a markdown cell, in one sentence.
17. **Explain** two choices you made in this notebook that could change an answer, for example dropping rows in question 3 or using the mean instead of the median. For each one, say how the answer could change.

## Submit

Choose Restart, then Run All. Before the week 6 lab, run these in a terminal at the top of your repository:

```bash
git add submissions/
git commit -m "week 5 homework"
git push
```

## Self-study

Python for Data Analysis, 3rd edition, by Wes McKinney. The author's web version is free.

| Read | Covers |
| --- | --- |
| [Chapter 5, Getting Started with pandas](https://wesmckinney.com/book/pandas-basics), the sections on selection, sorting and ranking | `loc`, boolean masks, `sort_values`, `rank` |
| [Chapter 10, Data Aggregation and Group Operations](https://wesmckinney.com/book/data-aggregation), sections 10.1 and 10.2 | `groupby`, named aggregation, `transform` |
