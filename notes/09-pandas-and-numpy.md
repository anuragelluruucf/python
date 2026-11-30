# November 20, 2026 — Pandas and NumPy

### Why this class follows files and databases

At approximately 01:00–10:00, the trainer connects Python to ETL: extract data, transform it, and load it. Pandas helps inspect and transform table-shaped data before database loading or model training. NumPy supports numeric arrays and calculations; visualization communicates findings to other people. Python can perform all three ETL stages.

### First look at a dataset

The Titanic example starts at approximately 11:00. Use `pd.read_csv(...)` to read a CSV into a DataFrame. Inspect rows, columns, types and missing values before choosing features or training a model.

```python
import pandas as pd

df = pd.read_csv("titanic_sample_100.csv")
print(df.shape)
print(df.head())
print(df.tail())
print(df.dtypes)
print(df.isna().sum())
print(df.describe())
print(df.describe(include="object"))
```

The supplied file is named `titanic_sample_100.csv`, but the actual downloaded file contains **150 rows and 12 columns**. Trust the inspected shape rather than the filename. `head()` and `tail()` default to five rows; pass a number for a different count. `describe()` summarizes numeric columns by default in a mixed DataFrame; text/categorical summaries require an appropriate `include` option. Pandas `object` columns can hold more than just text.

### Selection, indexing and derived columns

- `df["Age"]` selects a Series; `df[["Age", "Fare"]]` selects a DataFrame.
- `df.loc[...]` uses labels; `df.iloc[...]` uses integer positions.
- An integer index label is still a label, not automatically a position.
- Slices in `iloc` exclude the stop position; label slices in `loc` normally include the stop label.
- Boolean masks select rows. Combine Series conditions with `&` or `|`, enclosing individual comparisons in parentheses.
- Assigning `df["new_column"] = ...` creates or replaces a column.

```python
selected = df.loc[df["Age"] >= 18, ["Name", "Age", "Fare"]]
df["Family"] = df["SibSp"] + df["Parch"]
df["fare_double"] = df["Fare"] * 2
print(selected.head())
```

The lesson also covers categorical representations, `unique`, NumPy arrays versus list repetition, Series alignment by index, row/column deletion, `reset_index`, `set_index`, and multi-level indexes. `reset_index(drop=True)` discards the old index instead of retaining it as a column. A pandas index is not automatically a unique database primary key.

### Missing values, grouping, joins and transformations

At approximately 76:00–87:30, the class moves into the second pandas notebook:

| Task | Main operation |
|---|---|
| Detect missing entries | `isna()` / `isnull()` |
| Remove rows containing missing entries | `dropna(axis=0)` |
| Remove columns containing missing entries | `dropna(axis=1)` |
| Keep rows with at least k observed values | `dropna(thresh=k)` |
| Replace missing entries | `fillna(...)` |
| Aggregate by category | `groupby(...)` followed by a calculation |
| Stack tables | `pd.concat(...)` |
| Match tables by keys | `pd.merge(..., on=..., how=...)` |
| Join primarily by indexes | `left.join(right, ...)` |
| Apply an operation to a Series | `series.apply(...)` |
| Order rows | `sort_values(...)` |

For `concat`, `axis=0` stacks rows and `axis=1` aligns objects side by side by their row indexes. Concatenation is different from matching rows using a business key. A many-to-many merge can produce extra rows; inspect key uniqueness and the resulting row count.
