# 20 December 2026 — Data Visualization with Python

> **Source:** `20 Dec(1).ipynb`  
> **Scope:** This README documents only the contents of the shorter, corrected notebook supplied for this class. It focuses on data visualization using Matplotlib, Seaborn, and Plotly. It does not include the additional Python, statistics, NumPy, or Pandas material from the earlier, longer notebook.

---

## 1. Learning objectives

By working through this notebook, you will practise how to:

- Load and inspect a dataset with Seaborn and Pandas.
- Aggregate data with `groupby()`.
- Create line, bar, horizontal bar, scatter, and histogram plots with Matplotlib.
- Create statistical plots with Seaborn.
- Calculate and visualize correlations.
- Create interactive charts with Plotly Express.
- Use chart types to answer practical questions about restaurant bills and tips.

## 2. Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
```

| Library | Purpose in this notebook |
|---|---|
| `pandas` | Working with tabular data and grouping records |
| `numpy` | Numerical computing; imported in the source notebook |
| `matplotlib.pyplot` | Creating static charts |
| `seaborn` | Statistical visualization and sample dataset |
| `plotly.express` | Creating interactive charts |

## 3. Load the tips dataset

The notebook uses Seaborn's built-in `tips` dataset.

```python
tips = sns.load_dataset("tips")
tips
```

The dataset contains restaurant transactions. The columns used in this notebook include:

| Column | Meaning |
|---|---|
| `total_bill` | Total restaurant bill |
| `tip` | Tip amount |
| `sex` | Customer gender category in the dataset |
| `smoker` | Whether the customer is recorded as a smoker |
| `day` | Day of the week |
| `time` | Lunch or Dinner |
| `size` | Number of people in the party |

Always inspect the dataset before plotting:

```python
tips.head()
tips.info()
tips.describe()
```

## 4. Grouping and aggregation with `groupby()`

Before creating some charts, the notebook groups records by a category and calculates a summary.

### 4.1 Average bill by day

```python
daily_bill = tips.groupby("day")["total_bill"].mean()
daily_bill
```

What happens:

1. `groupby("day")` groups transactions by day.
2. `["total_bill"]` selects the bill column.
3. `.mean()` calculates the average bill for each day.

The result is a Pandas Series: each day is associated with its average bill.

### 4.2 Total tips by day

```python
daily_tips = tips.groupby("day")["tip"].sum()
print(daily_tips)
```

Here, `.sum()` calculates the total tips for each day, rather than the average.

### 4.3 Total tips by gender

```python
gender_tips = tips.groupby("sex")["tip"].sum()
print(gender_tips)
```

This groups the transactions by the `sex` column and adds the tip values in each group.

**Important distinction:**

- `.mean()` calculates an average.
- `.sum()` calculates a total.
- `.count()` counts non-missing values.
- `.size()` counts rows in each group, including rows where a selected column might be missing.

## 5. Matplotlib visualizations

Matplotlib is used in the notebook to create static visualizations. A typical plotting workflow is:

1. Create a figure with `plt.figure()`.
2. Call a chart function such as `plt.plot()` or `plt.bar()`.
3. Add a title and axis labels.
4. Display the chart with `plt.show()`.

### 5.1 Line chart — average bill by day

```python
plt.figure(figsize=(8, 5))

plt.plot(
    daily_bill.index,
    daily_bill.values,
    marker="o",
    linestyle="--"
)

plt.title("Average bill by day")
plt.xlabel("Day")
plt.ylabel("Average bill")
plt.show()
```

Explanation:

- `daily_bill.index` supplies the day labels.
- `daily_bill.values` supplies the average bill values.
- `marker="o"` places a circular marker at each data point.
- `linestyle="--"` draws a dashed line between points.
- `figsize=(8, 5)` sets the figure dimensions in inches.

**When useful:** A line chart can show how a measure changes across an ordered sequence. Days of the week are categorical, so a line chart connects the categories for visual comparison; do not automatically interpret the connecting segments as continuous measurements.

### 5.2 Bar chart — total tips by day

```python
plt.figure(figsize=(8, 5))

plt.bar(
    daily_tips.index,
    daily_tips.values
)

plt.title("Total tips by day")
plt.xlabel("Day")
plt.ylabel("Total tips")
plt.show()
```

- The x-axis contains the days.
- The bar height represents the total tips for each day.
- Bar charts are useful for comparing values across categories.

### 5.3 Horizontal bar chart — total tips by gender

```python
plt.figure(figsize=(8, 5))

plt.barh(
    gender_tips.index,
    gender_tips.values
)

plt.title("Total tips by gender")
plt.xlabel("total tips")
plt.ylabel("Gender")
plt.show()
```

`plt.barh()` creates horizontal bars. The category labels appear on the vertical axis, and the numerical values extend horizontally.

### 5.4 Scatter plot — total bill versus tip

```python
plt.figure(figsize=(8, 5))

plt.scatter(
    tips["total_bill"],
    tips["tip"]
)

plt.title("Total bill vs tip")
plt.xlabel("total bill")
plt.ylabel("tips")
plt.show()
```

Each point represents one transaction:

- x-coordinate: total bill
- y-coordinate: tip

A scatter plot helps investigate whether two numerical variables move together. An upward pattern may suggest a positive association, but a scatter plot alone does not establish causation.

### 5.5 Histogram — distribution of total bills

```python
plt.figure(figsize=(8, 5))

plt.hist(
    tips["total_bill"],
    bins=15,
    edgecolor="pink"
)

plt.title("Distribution of total bill")
plt.xlabel("total bill")
plt.ylabel("frequency")
plt.grid(True, alpha=0.2)
plt.show()
```

A histogram groups numerical values into intervals called **bins**.

- `bins=15` divides the bill range into 15 intervals.
- The height of a bar represents the number of observations in that interval.
- `edgecolor` controls the colour of the bar borders.
- `plt.grid(True, alpha=0.2)` displays a faint grid.

A histogram is useful for understanding a variable's distribution, including its concentration, spread, and possible skew.

## 6. Seaborn visualizations

Seaborn provides a high-level interface for statistical graphics and works directly with Pandas DataFrames.

### 6.1 Bar plot — tips by day

```python
plt.figure(figsize=(8, 5))

sns.barplot(
    data=tips,
    x="day",
    y="tip"
)

plt.title("Tips by day")
plt.xlabel("day")
plt.ylabel("tip")
plt.show()
```

With this call, Seaborn calculates and displays an aggregate estimate of `tip` for each day. By default, `barplot()` displays the mean and an uncertainty interval.

**Do not confuse these two charts:**

- The earlier Matplotlib bar chart uses `daily_tips`, which was calculated with `.sum()`.
- This Seaborn bar plot uses the raw `tips` DataFrame and, by default, displays the mean tip by day.

They answer different questions: total tips versus average tip.

## 7. Correlation and heatmap

### 7.1 Calculate the correlation matrix

```python
correlation = tips[["total_bill", "tip", "size"]].corr()

print(correlation)
```

`.corr()` calculates pairwise correlation coefficients for the selected numerical columns. Pandas uses Pearson correlation by default.

Pearson's correlation coefficient, \(r\), ranges from -1 to +1:

| Correlation | General interpretation |
|---:|---|
| `+1` | Perfect positive linear correlation |
| Near `+1` | Strong positive linear association |
| Near `0` | Little or no linear association |
| Near `-1` | Strong negative linear association |
| `-1` | Perfect negative linear correlation |

A correlation coefficient describes the direction and strength of a **linear association**. It does not prove that one variable causes another.

### 7.2 Visualize the correlation matrix

```python
plt.figure(figsize=(8, 5))

sns.heatmap(
    correlation,
    annot=True,
    cmap="coolwarm"
)

plt.title("Correlation Heatmap")
plt.show()
```

- `correlation` supplies the matrix.
- `annot=True` writes the numerical correlation values inside the cells.
- `cmap="coolwarm"` uses a diverging colour palette.

A heatmap makes it easier to compare several pairwise correlations at once. Read the numbers as well as the colours.

## 8. Interactive visualizations with Plotly Express

Plotly charts are interactive. Depending on the viewing environment, you can hover over data, zoom, and interact with the chart.

### 8.1 Interactive bar chart — restaurant bill by day

```python
fig = px.bar(
    tips,
    x="day",
    y="total_bill",
    title="Restaurant bill by day",
    color="day"
)

fig.show()
```

- `tips` is the source DataFrame.
- `x="day"` places the day categories on the x-axis.
- `y="total_bill"` uses bill values on the y-axis.
- `color="day"` assigns colours by day.
- `fig.show()` displays the interactive chart.

This code plots the transaction-level bill values by day. It is not the same as first calculating one total or average per day.

### 8.2 Interactive scatter plot — bill, tip, gender, and party size

```python
fig = px.scatter(
    tips,
    x="total_bill",
    y="tip",
    title="Restaurant bill by day",
    color="sex",
    size="size",
    hover_data=["day"]
)

fig.show()
```

- `x` maps total bill to the horizontal axis.
- `y` maps tip to the vertical axis.
- `color="sex"` distinguishes the gender categories by colour.
- `size="size"` makes marker size reflect party size.
- `hover_data=["day"]` includes the day when hovering over a point.

Each point represents a transaction. The interactive chart lets you inspect individual observations rather than only viewing an aggregate.

## 9. Choosing an appropriate chart

| Question | Useful chart | Reason |
|---|---|---|
| How does a value compare across categories? | Bar chart | Compares category values |
| How does a value vary across an ordered sequence? | Line chart | Shows a sequence of values |
| How are two numerical variables associated? | Scatter plot | Shows paired observations |
| How are numerical values distributed? | Histogram | Shows frequencies across intervals |
| How do distributions differ across categories? | Box plot or violin plot | Compares distribution shape and spread |
| How are several numerical variables correlated? | Correlation heatmap | Displays pairwise correlation values |
| Do I need hover and zoom interactions? | Plotly chart | Supports interactive exploration |

## 10. Practice tasks from the notebook

The following ten tasks are reproduced from the final Markdown cell of the supplied notebook.

1. Create a bar chart showing the average tip by day.
2. Create a histogram of total bills using 20 bins.
3. Create a scatter plot between total bill and tip.
4. Create a count plot showing transactions by gender.
5. Create a box plot comparing total bills for smokers and non-smokers.
6. Create a violin plot comparing tips across different days.
7. Create a heatmap using total_bill, tip and size.
8. Create a regression plot between total_bill and tip.
9. Create a Plotly pie chart showing transactions by time (Lunch vs Dinner).
10. Create an interactive Plotly scatter plot showing total_bill versus tip, with different colors for male and female customers.

### Hints for the practice tasks

Use these chart functions as starting points. Try writing each solution yourself before checking documentation.

| Task | Function to investigate |
|---|---|
| Average tip by day | `sns.barplot()` |
| Histogram with 20 bins | `plt.hist(..., bins=20)` |
| Scatter plot | `plt.scatter()` or `sns.scatterplot()` |
| Count plot by gender | `sns.countplot()` |
| Box plot by smoker status | `sns.boxplot()` |
| Violin plot by day | `sns.violinplot()` |
| Correlation heatmap | `sns.heatmap()` and `.corr()` |
| Regression plot | `sns.regplot()` |
| Lunch vs Dinner pie chart | `px.pie()` |
| Interactive scatter plot | `px.scatter()` |

Example starting points:

```python
# 4. Count transactions by gender
sns.countplot(data=tips, x="sex")
plt.show()

# 5. Compare total bills for smokers and non-smokers
sns.boxplot(data=tips, x="smoker", y="total_bill")
plt.show()

# 6. Compare tips across days
sns.violinplot(data=tips, x="day", y="tip")
plt.show()

# 7. Correlation heatmap
corr = tips[["total_bill", "tip", "size"]].corr()
sns.heatmap(corr, annot=True, cmap="coolwarm")
plt.show()

# 8. Regression plot
sns.regplot(data=tips, x="total_bill", y="tip")
plt.show()

# 9. Transactions by Lunch vs Dinner
fig = px.pie(tips, names="time", title="Transactions by meal time")
fig.show()

# 10. Interactive scatter plot
fig = px.scatter(
    tips,
    x="total_bill",
    y="tip",
    color="sex",
    title="Total bill versus tip"
)
fig.show()
```

## 11. Quick revision

- `groupby()` divides rows into groups based on one or more columns.
- `.mean()` calculates an average; `.sum()` calculates a total.
- `plt.plot()` creates a line chart.
- `plt.bar()` creates vertical bars; `plt.barh()` creates horizontal bars.
- `plt.scatter()` displays paired numerical observations.
- `plt.hist()` displays a numerical distribution using bins.
- `sns.barplot()` displays an aggregate estimate by category (mean by default).
- `.corr()` calculates a correlation matrix.
- `sns.heatmap()` visualizes a matrix.
- `px.bar()` and `px.scatter()` create interactive Plotly charts.

## 12. Suggested learning workflow

1. Run the notebook from top to bottom.
2. Before running each chart cell, predict what the x-axis, y-axis, and marks will represent.
3. Change one parameter at a time (for example, histogram bins or chart title).
4. Complete all ten practice tasks without copying the examples immediately.
5. For each chart, write one or two sentences explaining what it shows and what it does **not** prove.

---

**End of notes — 20 December 2026 (shorter notebook version).**
