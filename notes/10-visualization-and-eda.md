# Class 18, labelled November 24, 2026 — Visualization and EDA

The folder is labelled `class 18 (24-11-26)`. Its upload timestamp is November 24 UTC, which displays as November 23 in America/New_York. That alone does not establish the exact date/time of the teaching session; the folder label is retained here.

### Revision of missing-value handling

The opening discussion revisits pandas practice. Approximately 06:30–23:45 focuses on `NaN`, axis selection, `dropna`, `thresh`, `inplace`, and `fillna`. Students are asked to open the actual notebooks because copying disconnected snippets into a script can leave out imports and prerequisite cells.

**Important correction:** `thresh=2` means retain a row with at least **two non-missing values**. It does not mean "drop rows containing at least two missing values."

```python
import numpy as np
import pandas as pd

example = pd.DataFrame(
    {"A": [1, 2, np.nan], "B": [5, np.nan, np.nan], "C": [1, 2, 3]},
    index=["CA", "NV", "AZ"],
)
print(example.dropna(thresh=2))  # keeps CA and NV; drops AZ
filled = example.copy()
filled["A"] = filled["A"].fillna(filled["A"].mean())
```

Do not automatically delete every record with a missing value or fill every missing number with zero. Decide what a missing value means in the dataset. Mean, median, a categorical label or a missing-value indicator may be appropriate depending on the problem.

### Visualization overview

Approximately 25:00–50:50 compares Matplotlib/Seaborn with Plotly/Cufflinks and demonstrates chart choices, axes, titles, subplots, hover information and zooming.

| Chart | Useful question |
|---|---|
| Line | How does a measured value change along an ordered axis, often time? |
| Bar / horizontal bar | How do category totals or summaries compare? |
| Stacked bar | How do components contribute to a category total? |
| Histogram | How are numeric observations distributed across bins? |
| Scatter | What relationship or pattern appears between two numeric features? |
| Hexbin | Where are observations concentrated when many points overlap? |
| Pie | What fraction of a meaningful whole does each category represent? |
| Box plot | What are the median, quartiles, spread and possible unusual values? |
| Heatmap | How do values such as pairwise correlations vary across a matrix? |
| Subplots | How can related charts be shown together? |

Additional demonstrations include area charts, scatter matrices, Andrews curves, maps, surfaces and three-dimensional scatter plots. These were an overview, not a requirement to memorize every plotting parameter.

Study clarifications:

- **Interactive is not the same as 3D.** Plotly can make interactive 2D charts as well as 3D ones; Matplotlib also has 3D support.
- `%matplotlib inline` is a notebook plotting-backend instruction, not a general command for suppressing warnings.
- A histogram describes a numeric distribution; it is not simply another categorical bar chart.
- A scatter matrix usually combines pairwise scatterplots with diagonal distribution plots.
- A box plot's whiskers are not necessarily the absolute minimum and maximum. Common defaults use 1.5 × IQR fences, with unusual points drawn separately.
- A correlation heatmap shows association, not proof of causation. Color darkness depends on the chosen color scale.

### Worked EDA example and shared notebooks

The diabetes example begins at approximately 51:00. The problem is framed as classification using an `Outcome` target. The provided `diabetes.csv` has **768 rows and nine columns**. This is a teaching dataset, not a clinically validated diagnostic tool.

The uploaded example examines summary statistics, columns with implausible zero values, missing-value replacement, distributions, class balance, pair plots and correlation heatmaps. It also contains later scaling, KNN and evaluation cells. The later model steps are an overview of how the components fit together.

When adapting the example for a project, do not replace every zero in every column: zero can be valid for some variables. Preserve the original data, explain any replacements, and fit learned imputation/scaling on training data only when evaluating a model.


### What the classification example actually covers

Approximately 51:00–77:50 walks through the diabetes example: problem/target definition, invalid zeros, missing-value counts, histograms, choosing mean/median replacements, comparing distributions, class balance (500 label-0 versus 268 label-1 examples), pair plots, correlation, scaling, splitting, KNN, metrics and tuning. The later ML steps are shown as a **workflow overview**, not taught as a full algorithms/statistics lesson.

Study clarifications: skewness is not necessarily caused by erroneous outliers; some distributions are naturally skewed. Predictors do not have to be completely uncorrelated for every model, and classes do not have to be forced to equal sizes in every problem. Choose methods based on the model and evaluation objective. Preserve an untouched test set rather than using it repeatedly to select hyperparameters.

### Second worked example: Zomato

Approximately 78:45–101:40 uses restaurant data to illustrate business-oriented EDA and a rating-prediction regression workflow:

1. Understand the restaurant/location questions and inspect the source columns.
2. Remove irrelevant columns for the specific task, check duplicates, and handle missing values.
3. Standardize column names.
4. Clean text-formatted costs and ratings such as `4.1/5`; handle unrated entries separately.
5. Encode categorical inputs appropriately.
6. Compare locations, services, online ordering, table booking, restaurant types, costs and ratings with visualizations.
7. Demonstrate regression models and compare results.

The uploaded notebook's actual target is `rate`. Predicting a rating does **not** by itself prove that a new restaurant will succeed or be profitable. A numeric cost does not gain a currency merely by changing `800` into `800.0`; document currency/unit metadata. Arbitrary category codes can introduce a misleading order. Regression R² is not a percentage of correct classifications.

### Multiple files and production pipelines

Approximately 101:45–108:55 answers two practical questions:

- Multiple related CSVs can be read into separate DataFrames, cleaned independently and joined on suitable keys. A merge does not replace the need to design the underlying relational tables correctly.
- Manual Excel/BI transformations can demonstrate a result, but the project needs repeatable Python transformations inside an automated pipeline.
- The current project work is analyzing, transforming, cleaning, loading and storing data, visualizing patterns and identifying KPIs. ML/GenAI comes after a usable dataset and pipeline.
- Analysis results and KPIs are intended to appear in the Streamlit application.

Approximately 109:00–112:50: the trainer shares the diabetes and Zomato notebooks plus a bike-rental notebook as an extra example. Bike rentals are described as optional material to inspect; they are not an additional assigned project. He announces data-engineering/design, data-warehousing and ETL sessions next, then statistics and AI. FastAPI/application-building is mentioned as not yet covered and dependent on available time.

The bike notebook requires `train_bikes.csv` and `test_bikes.csv`; the Zomato notebook requires `zomato.csv`. Those three source CSVs were not present in the checked Python notes folder. The notebooks' saved plots do not guarantee they can be rerun without those files.
