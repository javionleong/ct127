# Week 4 homework: preprocess the Airbnb dataset

Work alone. Go through the Airbnb dataset and decide what to keep, how to preprocess it and how to handle its errors. Give a reason for every decision.

## Get the data

1. Sign in to Kaggle (a free account is enough).
2. Download the dataset from <https://www.kaggle.com/datasets/ashishjangra27/airbnb-dataset>.
3. Unzip it and save the CSV as `airbnb.csv` in `submissions/data/raw/` (create the folders). Do not edit the raw file. Git ignores `data/raw/` and `data/processed/`, so the data is not pushed.
4. Read the column descriptions on the Kaggle page before you start.

## Task

Create a notebook called `cleaning.ipynb` in `submissions/` and choose the `.venv` kernel. Read the CSV with `pd.read_csv("data/raw/airbnb.csv")`. Work in this order:

1. **Explore the data.** Load the file and keep an untouched copy with `raw = df.copy()`. Profile it with `shape`, `head()`, `info()`, `describe()`, `isna().sum()`, `nunique()` and `value_counts()`. Read the values as well; not every problem shows in a summary.
2. **Decide what to keep.** Fill in one row for every column in a markdown cell:

   | Column | Keep, drop or change | Reason |
   | --- | --- | --- |

3. **Find the errors.** Check each kind below. Finish with an errors table in a markdown cell:

   | Kind | Question to ask |
   | --- | --- |
   | Types | Is any number or date stored as text? |
   | Text | Is the same thing written in more than one way? |
   | Duplicates | Does any row or listing appear twice? |
   | Impossible or unusual values | Is any value impossible, or far from the rest? |
   | Times | Is any date or time outside the range you would expect? |
   | Missing values | Which columns have gaps, and why might they be missing? |

   | Column | Problem | How you found it | Rows affected | How you will handle it |
   | --- | --- | --- | --- | --- |

4. **Preprocess.** Apply your decisions one step at a time. For each step write:
   - a markdown cell: what is wrong, what you chose (drop, convert, split, flag, cap or keep) and why;
   - a code cell that applies the choice, followed by `len(df)` if it changes the rows.

   Where one column holds several facts, such as `features` and `amenities`, split it into new columns. For the missing values, list them and say what you propose to do. Do not fill them yet.
5. **Check your result.** Compare `raw` and `df`: rows, columns, types and missing values. Create `submissions/data/processed/` and save the clean table there as `airbnb_clean.csv` with `index=False`.

The labs do not show every problem in this file. Finding the others is part of the work.

## Rules

- Give a reason for every decision, in your own words.
- When you drop a column or rows, say how many you lost and why.
- Do not push data files. Keep the raw and clean CSV files in `data/raw/` and `data/processed/`; only the notebook goes in your repository.
- State any GenAI use in the first cell.

## Submit

Choose Restart, then Run All. Before the week 5 lab, run these in a terminal at the top of your repository:

```bash
git add submissions/
git commit -m "week 4 homework"
git push
```

## Self-study

Python for Data Analysis, 3rd edition, by Wes McKinney. The author's web version is free.

| Read | Covers |
| --- | --- |
| [Chapter 7, Data Cleaning and Preparation](https://wesmckinney.com/book/data-cleaning), sections 7.1, 7.2 and 7.4 | Missing values, duplicates, replacing values, outliers, text |
| [Chapter 11, section 11.1](https://wesmckinney.com/book/time-series), Converting Between String and Datetime | Dates |

In section 7.4, skip Regular Expressions on a first read. Some examples use older pandas options and may show a warning.
