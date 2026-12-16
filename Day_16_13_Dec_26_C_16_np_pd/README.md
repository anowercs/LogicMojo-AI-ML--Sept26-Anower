# 13 December 2026 — NumPy and Pandas for AI/ML

> **Class source:** `13_dec_np_pd.ipynb` (Jupyter Notebook, Python 3).
>
> This README documents the actual notebook exercises first. A separate section adds important NumPy and Pandas tools that are commonly needed in AI/ML workflows. Those additional functions are clearly marked as **extra learning**, not as exercises shown in the notebook.

## 1. What was covered in this class?

The notebook moves through two important Python libraries:

1. **NumPy** — creating arrays, understanding dimensions, generating values, indexing, filtering, calculating statistics, reshaping, scaling, and combining feature arrays.
2. **Pandas** — creating Series and DataFrames, reading a CSV dataset, inspecting data, selecting rows and columns, filtering, creating new columns, and grouping data for analysis.

These are foundational skills because AI/ML datasets are usually represented as numerical arrays or tabular data.

---

# Part A — NumPy

## 2. What is NumPy?

NumPy means **Numerical Python**. It is a Python library for efficient numerical computing.

Its central object is the `ndarray` (N-dimensional array).

```python
import numpy as np
```

Why NumPy is important in AI/ML:

- Stores numerical data in arrays.
- Supports one-dimensional, two-dimensional, and higher-dimensional data.
- Provides fast mathematical operations.
- Provides statistical functions such as mean, median, standard deviation, and variance.
- Helps prepare feature matrices for machine-learning models.

### Python list vs NumPy array

```python
python_list = [10, 20, 30]
numpy_array = np.array([10, 20, 30])

print(type(python_list))
print(type(numpy_array))
```

The list is a normal Python list. The array is a `numpy.ndarray`.

---

## 3. Creating NumPy arrays and understanding dimensions

### 3.1 One-dimensional array (1D)

Notebook example:

```python
arr1 = np.array([10, 20, 30, 40, 50, 60, 70])

print(arr1)
print(type(arr1))
print(arr1.ndim)
```

Output:

```text
[10 20 30 40 50 60 70]
<class 'numpy.ndarray'>
1
```

A 1D array is a single sequence of values.

Think of it as one row or one list of measurements.

### 3.2 Two-dimensional array (2D)

Notebook example:

```python
arr2 = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(arr2.ndim)
print(arr2.shape)
```

Output:

```text
2
(3, 3)
```

A 2D array has rows and columns.

- `ndim` tells us the number of dimensions.
- `shape` tells us the size along each dimension.
- `(3, 3)` means 3 rows and 3 columns.

In ML, a 2D feature matrix commonly represents:

- Rows = observations/samples.
- Columns = features.

For example, 100 students and 4 features would form a matrix with shape `(100, 4)`.

### 3.3 Three-dimensional array (3D)

Notebook example:

```python
arr3 = np.array([
    [[10, 20, 30],
     [40, 50, 60]],

    [[70, 80, 90],
     [60, 50, 80]]
])

print(arr3.ndim)
print(arr3.shape)
```

Output:

```text
3
(2, 2, 3)
```

The shape `(2, 2, 3)` means:

- 2 blocks/groups.
- 2 rows in each block.
- 3 values in each row.

A 3D array can be useful for sequential or grouped data. For example, a batch of time-series samples may have dimensions such as:

`(number_of_samples, time_steps, features_per_time_step)`.

### 3.4 Important attributes

| Attribute | Meaning | Example |
|---|---|---|
| `arr.ndim` | Number of dimensions | `2` |
| `arr.shape` | Size along each dimension | `(3, 3)` |
| `arr.size` | Total number of elements | `9` |
| `arr.dtype` | Data type of elements | `int64`, `float64` |

Extra example:

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

print(arr.ndim)   # 2
print(arr.shape)  # (2, 3)
print(arr.size)   # 6
print(arr.dtype)  # integer type
```

---

## 4. Creating arrays with NumPy functions

The notebook practised several array-creation functions.

### 4.1 `np.zeros()`

Creates an array filled with zeros.

```python
a = np.zeros((2, 3))
print(a)
```

Output:

```text
[[0. 0. 0.]
 [0. 0. 0.]]
```

`(2, 3)` means 2 rows and 3 columns.

### 4.2 `np.ones()`

Creates an array filled with ones.

```python
b = np.ones((2, 3))
print(b)
```

Output:

```text
[[1. 1. 1.]
 [1. 1. 1.]]
```

### 4.3 `np.arange()`

Creates values using a start, stop, and optional step. The stop value is excluded.

```python
c = np.arange(1, 11)
print(c)
```

Output:

```text
[1 2 3 4 5 6 7 8 9 10]
```

More examples:

```python
np.arange(0, 10, 2)  # [0, 2, 4, 6, 8]
np.arange(5)         # [0, 1, 2, 3, 4]
```

### 4.4 `np.linspace()`

Creates a specified number of evenly spaced values between a start and end value. By default, the endpoint is included.

Notebook example:

```python
d = np.linspace(1, 10, 5)
print(d)
```

Output:

```text
[ 1.    3.25  5.5   7.75 10.  ]
```

Difference:

| Function | What you specify |
|---|---|
| `np.arange(start, stop, step)` | The step size |
| `np.linspace(start, stop, num)` | The number of values |

### 4.5 `np.eye()`

Creates an identity matrix.

```python
e = np.eye(3)
print(e)
```

Output:

```text
[[1. 0. 0.]
 [0. 1. 0.]
 [0. 0. 1.]]
```

The identity matrix has ones on its main diagonal and zeros elsewhere.

### 4.6 `np.random.randint()`

Generates random integers.

Notebook example:

```python
f = np.random.randint(1, 100, size=500)
print(f)
```

This creates 500 random integers from 1 up to (but not including) 100.

**Important:** the upper limit `100` is excluded.

For reproducible experiments, set a random seed:

```python
np.random.seed(42)
random_values = np.random.randint(1, 100, size=10)
print(random_values)
```

A fixed seed makes the same pseudo-random sequence reproducible in the same environment.

---

## 5. Indexing and selecting array values

The notebook uses a 3 × 3 marks array:

```python
marks = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])
```

### 5.1 Select a row

```python
print(marks[0])
```

Output:

```text
[10 20 30]
```

Index `0` selects the first row because Python indexing starts at zero.

### 5.2 Select an individual element

```python
print(marks[1, 2])
```

Output:

```text
60
```

Interpretation:

- `1` selects the second row.
- `2` selects the third column.

### 5.3 Select a range (slicing)

Additional essential examples:

```python
print(marks[0:2])       # First two rows
print(marks[:, 1])      # Every row, second column
print(marks[0:2, 1:3])  # First two rows, columns 2 and 3
```

The colon `:` means select all values along that axis.

---

## 6. Filtering with conditions and Boolean masks

The notebook demonstrates:

```python
print(marks > 60)
```

Output:

```text
[[False False False]
 [False False False]
 [ True  True  True]]
```

This produces a Boolean array. Each position is `True` if its value satisfies the condition and `False` otherwise.

Then:

```python
print(marks[marks > 60])
```

Output:

```text
[70 80 90]
```

This is called **Boolean indexing** or **Boolean masking**.

### Why is this useful in AI/ML?

You often need to select observations satisfying a condition:

- Marks greater than 60.
- Salary above a threshold.
- Age below a specified value.
- Measurements inside an acceptable range.

More examples:

```python
values = np.array([10, 25, 40, 55, 70])

print(values[values >= 40])                 # [40 55 70]
print(values[(values >= 25) & (values < 60)])  # [25 40 55]
```

For multiple NumPy conditions, use:

- `&` for AND.
- `|` for OR.
- `~` for NOT.

Put each condition in parentheses.

---

## 7. Statistical functions in NumPy

The notebook uses:

```python
salary = np.array([10, 20, 30, 40])

print(np.sum(salary))
print(np.mean(salary))
print(np.median(salary))
print(np.min(salary))
print(np.max(salary))
print(np.std(salary))
print(np.var(salary))
```

Output:

| Function | Result | Meaning |
|---|---:|---|
| `np.sum()` | 100 | Sum of all values |
| `np.mean()` | 25 | Arithmetic average |
| `np.median()` | 25 | Middle value |
| `np.min()` | 10 | Smallest value |
| `np.max()` | 40 | Largest value |
| `np.std()` | 11.1803 | Standard deviation |
| `np.var()` | 125 | Variance |

### 7.1 Mean

The mean is the sum divided by the number of values.

$$
\text{Mean}=\frac{\sum_{i=1}^{n}x_i}{n}
$$

For `[10, 20, 30, 40]`:

$$
\text{Mean}=\frac{10+20+30+40}{4}=25
$$

### 7.2 Median

The median is the middle value after sorting the observations.

For an even number of values, it is the average of the two middle values.

### 7.3 Standard deviation and variance

Variance measures the average squared distance from the mean (with the precise denominator depending on population or sample convention). Standard deviation is the square root of variance.

NumPy defaults to population-style calculations (`ddof=0`):

```python
np.var(salary)       # Population variance by default
np.std(salary)       # Population standard deviation by default
```

For sample estimates, use `ddof=1`:

```python
np.var(salary, ddof=1)
np.std(salary, ddof=1)
```

This distinction matters when analysing a sample drawn from a larger population.

---

## 8. The `axis` parameter

The notebook calculates statistics column-wise and row-wise.

```python
marks = np.array([
    [10, 20, 30],
    [40, 50, 60],
    [70, 80, 90]
])

print(np.sum(marks, axis=0))
print(np.sum(marks, axis=1))
print(np.mean(marks, axis=0))
```

Output:

```text
[120 150 180]
[ 60 150 240]
[40. 50. 60.]
```

Understand the axis:

| Code | Meaning | Result |
|---|---|---|
| `np.sum(marks, axis=0)` | Sum down the rows, for each column | `[120, 150, 180]` |
| `np.sum(marks, axis=1)` | Sum across columns, for each row | `[60, 150, 240]` |
| `np.mean(marks, axis=0)` | Mean of each column | `[40, 50, 60]` |

A useful way to remember:

- `axis=0`: collapse the row direction; one result per column.
- `axis=1`: collapse the column direction; one result per row.

---

## 9. Reshaping and flattening arrays

The notebook starts with 12 values:

```python
arr = np.arange(1, 13)
```

It reshapes them:

```python
new_arr = arr.reshape(2, 2, 3)
print(new_arr)
```

Output:

```text
[[[ 1  2  3]
  [ 4  5  6]]

 [[ 7  8  9]
  [10 11 12]]]
```

The new shape is `(2, 2, 3)`. The total number of elements must remain 12.

### `reshape()`

Changes the shape without changing the underlying sequence of values.

```python
arr.reshape(3, 4)
arr.reshape(2, 6)
arr.reshape(2, 2, 3)
```

All are valid because each shape contains 12 elements.

### `flatten()`

Converts a multidimensional array into a one-dimensional copy.

```python
print(new_arr.flatten())
```

Output:

```text
[ 1  2  3  4  5  6  7  8  9 10 11 12]
```

Related extra function: `ravel()` also returns a flattened 1D view where possible.

---

## 10. Feature scaling: Min-Max normalization

The notebook scales salary values:

```python
salary = np.array([20000, 40000, 60000, 80000, 100000])

scaled_salary = (
    (salary - np.min(salary))
    / (np.max(salary) - np.min(salary))
)

print(scaled_salary)
```

Output:

```text
[0.   0.25 0.5  0.75 1.  ]
```

Formula:

$$
x_{\text{scaled}}=
\frac{x-x_{\min}}{x_{\max}-x_{\min}}
$$

This maps the minimum value to 0 and the maximum value to 1. Intermediate values are mapped proportionally.

### Why is scaling important in AI/ML?

Imagine two features:

- Age ranges from 18 to 70.
- Annual income ranges from 10,000 to 200,000.

A feature with much larger numerical values can dominate distance-based calculations or affect optimization. Scaling puts features on comparable ranges.

### 10.1 `np.interp()`

The notebook also performs the same scaling with interpolation:

```python
scaled_salary = np.interp(
    salary,
    (np.min(salary), np.max(salary)),
    (0, 1)
)
```

This maps values from the original interval to the target interval `[0, 1]`.

**Important ML practice:** calculate scaling parameters (minimum and maximum) using the training set only, then apply those same parameters to validation and test data. This prevents information leakage from the test set.

---

## 11. NumPy application: customer churn features

The notebook gives a small customer churn example:

```python
age = np.array([22, 35, 45, 28, 50])
monthly_bill = np.array([500, 1200, 1800, 700, 2000])
tenure = np.array([2, 24, 36, 5, 48])

print("Average bill:", np.mean(monthly_bill))

print("High bill customer:", monthly_bill > 1000)

new_customers = tenure < 6
print("New customer indices:", np.where(new_customers)[0])

X = np.column_stack((age, monthly_bill, tenure))
print(X)
```

Output:

```text
Average bill: 1240.0
High bill customer: [False  True  True False  True]
New customer indices: [0 3]
[[  22  500    2]
 [  35 1200   24]
 [  45 1800   36]
 [  28  700    5]
 [  50 2000   48]]
```

### 11.1 `np.where()`

`np.where(condition)` returns the indices where the condition is true.

Here:

```python
new_customers = tenure < 6
np.where(new_customers)[0]
```

The customers at indices 0 and 3 have tenure below 6 months.

`np.where()` can also choose between two values:

```python
salary = np.array([30000, 60000, 45000])

category = np.where(salary >= 50000, "High", "Low")
print(category)
```

### 11.2 `np.column_stack()`

Combines 1D arrays as columns to create a 2D feature matrix.

```python
X = np.column_stack((age, monthly_bill, tenure))
```

The resulting matrix has:

- 5 rows = 5 customers.
- 3 columns = age, monthly bill, tenure.

This is a common ML representation: `X` contains the input features.

---

# Part B — Pandas

## 12. What is Pandas?

Pandas is a Python library for working with structured and tabular data.

```python
import pandas as pd
```

Its two main data structures are:

| Structure | Description |
|---|---|
| `Series` | One-dimensional labelled data |
| `DataFrame` | Two-dimensional table with rows and columns |

NumPy is especially useful for numerical arrays. Pandas adds labels, column names, data handling, missing-value tools, and convenient operations on tables.

---

## 13. Pandas Series

The notebook creates a Series:

```python
salary = pd.Series(
    [25000, 40000, 60000, 80000],
    index=["A", "B", "C", "D"]
)

print(salary)
```

Output:

```text
A    25000
B    40000
C    60000
D    80000
dtype: int64
```

A Series contains values and an index.

Access by label:

```python
print(salary["A"])  # 25000
```

A Series is similar to one labelled column of a table.

---

## 14. Creating a DataFrame

The notebook creates a DataFrame from a dictionary:

```python
data = {
    "Name": ["Anower", "Surja", "Vishnu", "Mahipal"],
    "Age": [25, 30, 29, 16],
    "Salary": [20000000, 3000000, 12000000, 40000000],
    "city": ["Delhi", "Jaipur", "Pune", "Kolkata"]
}

df = pd.DataFrame(data)
print(df)
```

Output:

| Index | Name | Age | Salary | city |
|---:|---|---:|---:|---|
| 0 | Anower | 25 | 20000000 | Delhi |
| 1 | Surja | 30 | 3000000 | Jaipur |
| 2 | Vishnu | 29 | 12000000 | Pune |
| 3 | Mahipal | 16 | 40000000 | Kolkata |

A DataFrame is a table:

- Each row is an observation.
- Each column is a variable/feature.
- The index identifies rows.

In ML terminology, a DataFrame often holds the dataset before feature selection and preprocessing.

---

## 15. Reading a CSV file

The notebook loads an HR dataset:

```python
df = pd.read_csv("HRdataset.csv")
```

`read_csv()` reads a CSV file and returns a DataFrame.

The notebook output shows the HR dataset has:

- 311 rows (employees).
- 36 columns.
- Columns such as `Employee_Name`, `EmpID`, `Salary`, `Position`, `State`, `DOB`, `PerformanceScore`, `RecruitmentSource`, and others.

A CSV file must be in the current working directory, or you must provide its correct path.

Useful related functions:

```python
df = pd.read_csv("HRdataset.csv")

# If the file uses a different delimiter:
# df = pd.read_csv("data.csv", sep=";")

# If a column should be treated as the index:
# df = pd.read_csv("data.csv", index_col="Employee_ID")
```

---

## 16. Inspecting a dataset

The notebook practises these essential inspection methods.

### 16.1 `head()`

Shows the first rows.

```python
df.head()       # First 5 rows by default
df.head(10)     # First 10 rows
```

### 16.2 `tail()`

Shows the last rows.

```python
df.tail()       # Last 5 rows by default
df.tail(7)      # Last 7 rows
```

### 16.3 `shape`

Returns the number of rows and columns.

```python
df.shape
```

For the notebook's HR data:

```text
(311, 36)
```

### 16.4 `info()`

Shows column names, non-null counts, and data types.

```python
df.info()
```

Why it matters:

- Helps identify columns with missing values.
- Shows whether columns are numeric or text.
- Helps find columns that may need conversion before ML.

### 16.5 `describe()`

Generates descriptive statistics for numeric columns by default.

```python
df.describe()
```

It commonly reports:

- `count`
- `mean`
- `std`
- `min`
- `25%`
- `50%`
- `75%`
- `max`

For categorical columns:

```python
df.describe(include="object")
```

### Dataset-inspection checklist

```python
print(df.head())
print(df.shape)
df.info()
print(df.describe())
print(df.isnull().sum())
print(df.duplicated().sum())
```

The final two commands are extra learning tools for checking missing values and duplicate rows.

---

## 17. Selecting columns

The notebook selects one column:

```python
df["Employee_Name"]
```

This returns a Series.

It also selects multiple columns:

```python
df[["Employee_Name", "Salary"]]
```

This returns a DataFrame.

Remember the brackets:

- `df["Salary"]` — one column (Series).
- `df[["Salary"]]` — one-column DataFrame.
- `df[["Employee_Name", "Salary"]]` — multiple columns (DataFrame).

---

## 18. Selecting rows: `loc` and `iloc`

The notebook introduces:

- `loc` — label-based selection.
- `iloc` — integer-position-based selection.

### 18.1 `loc`

```python
df.loc[0:4]
```

This selects rows whose index labels are 0 through 4. With label slicing, the ending label is included.

Select rows and columns together:

```python
df.loc[0:4, ["Employee_Name", "Salary"]]
```

### 18.2 `iloc`

```python
df.iloc[0:4]
```

This selects positions 0, 1, 2, and 3. The ending position 4 is excluded.

Select rows and columns by integer positions:

```python
df.iloc[0:4, 0:3]
```

### Key difference

| Feature | `loc` | `iloc` |
|---|---|---|
| Selection basis | Index/column labels | Integer positions |
| Slice end | Included for label slices | Excluded |
| Example | `df.loc[0:4]` | `df.iloc[0:4]` |

---

## 19. Filtering DataFrame rows

The notebook filters employees with salary above 50,000 and performance score equal to `"Fully Meets"`:

```python
high_salary = df[
    (df["Salary"] > 50000)
    & (df["PerformanceScore"] == "Fully Meets")
]

print(high_salary)
```

Understand the condition:

1. `df["Salary"] > 50000` creates a Boolean condition.
2. `df["PerformanceScore"] == "Fully Meets"` creates another Boolean condition.
3. `&` means both conditions must be true.
4. `df[...]` selects rows where the combined condition is true.

More examples:

```python
# Salary above 50000 OR salary below 30000
df[(df["Salary"] > 50000) | (df["Salary"] < 30000)]

# Salary is not above 50000
df[~(df["Salary"] > 50000)]

# Select employees from a list of departments
# df[df["Department"].isin(["IT", "Sales"])]
```

Use parentheses around each condition when combining Pandas filters.

---

## 20. Creating new columns

The notebook creates an annual salary column:

```python
df["Annual Salary"] = df["Salary"] * 12
```

This is a vectorized operation: Pandas multiplies every value in the Salary column by 12.

Then it displays selected columns:

```python
print(df[["Employee_Name", "Salary", "Annual Salary"]])
```

### Why vectorization matters

Instead of writing a Python loop over every row, NumPy and Pandas perform operations across entire arrays/columns. This is usually shorter and faster.

---

## 21. Creating categories with `np.where()`

The notebook creates a salary category:

```python
df["Salary Category"] = np.where(
    df["Salary"] >= 50000,
    "High",
    "Low"
)
```

Meaning:

- If salary is at least 50,000, assign `"High"`.
- Otherwise, assign `"Low"`.

This is a simple form of feature engineering: creating a new variable from existing data.

For more than two categories, use `np.select()` or `pd.cut()`.

---

## 22. Grouping data with `groupby()`

The notebook calculates average salary by recruitment source:

```python
print(
    df.groupby("RecruitmentSource")["Salary"].mean()
)
```

This follows three steps:

1. `groupby("RecruitmentSource")` — split employees into groups by recruitment source.
2. `["Salary"]` — choose the Salary column.
3. `.mean()` — calculate the mean salary in each group.

The notebook output includes groups such as CareerBuilder, Diversity Job Fair, Employee Referral, Google Search, Indeed, LinkedIn, and Website.

### 22.1 Multiple grouping columns and aggregation

The notebook also uses:

```python
print(
    df.groupby(
        ["PerformanceScore", "RecruitmentSource"]
    )["Salary"].agg(["sum", "mean", "min", "max", "count"])
)
```

This groups by both performance score and recruitment source, then calculates:

| Aggregation | Meaning |
|---|---|
| `sum` | Total salary in the group |
| `mean` | Average salary |
| `min` | Lowest salary |
| `max` | Highest salary |
| `count` | Number of salary values |

This kind of grouped analysis helps explore relationships in a dataset before modelling.

---

# Part C — Important NumPy and Pandas tools for AI/ML

> **Extra learning:** The following functions are not all shown in the 13 December notebook. They are added because they are useful in common AI/ML data preparation workflows.

## 23. NumPy functions worth learning

| Function / attribute | Purpose | Example |
|---|---|---|
| `np.array()` | Create an array | `np.array([1, 2, 3])` |
| `np.asarray()` | Convert input to an array | `np.asarray(data)` |
| `np.zeros()` | Create zeros | `np.zeros((3, 4))` |
| `np.ones()` | Create ones | `np.ones((2, 2))` |
| `np.full()` | Fill with a chosen value | `np.full((2, 3), 7)` |
| `np.arange()` | Values at a fixed step | `np.arange(0, 10, 2)` |
| `np.linspace()` | Fixed number of evenly spaced values | `np.linspace(0, 1, 5)` |
| `np.eye()` | Identity matrix | `np.eye(3)` |
| `np.random.randint()` | Random integers | `np.random.randint(0, 10, 5)` |
| `np.random.rand()` | Random values in [0, 1) | `np.random.rand(2, 3)` |
| `np.random.randn()` | Standard-normal random values | `np.random.randn(100)` |
| `np.reshape()` / `.reshape()` | Change array shape | `a.reshape(2, 3)` |
| `.flatten()` | Flatten to 1D copy | `a.flatten()` |
| `.ravel()` | Flatten, view when possible | `a.ravel()` |
| `np.concatenate()` | Join arrays along an axis | `np.concatenate((a, b))` |
| `np.vstack()` | Stack arrays vertically | `np.vstack((a, b))` |
| `np.hstack()` | Stack arrays horizontally | `np.hstack((a, b))` |
| `np.column_stack()` | Combine 1D arrays as columns | `np.column_stack((a, b))` |
| `np.where()` | Find/choose values by condition | `np.where(a > 0)` |
| `np.unique()` | Find unique values | `np.unique(a)` |
| `np.sort()` | Sort values | `np.sort(a)` |
| `np.argmax()` | Index of maximum | `np.argmax(a)` |
| `np.argmin()` | Index of minimum | `np.argmin(a)` |
| `np.sum()` | Sum | `np.sum(a)` |
| `np.mean()` | Mean | `np.mean(a)` |
| `np.median()` | Median | `np.median(a)` |
| `np.std()` | Standard deviation | `np.std(a)` |
| `np.var()` | Variance | `np.var(a)` |
| `np.min()` / `np.max()` | Minimum / maximum | `np.max(a)` |
| `np.abs()` | Absolute values | `np.abs(a)` |
| `np.sqrt()` | Square root | `np.sqrt(a)` |
| `np.exp()` | Exponential | `np.exp(a)` |
| `np.log()` | Natural logarithm | `np.log(a)` |
| `np.clip()` | Limit values to a range | `np.clip(a, 0, 1)` |
| `np.isnan()` | Identify NaN values | `np.isnan(a)` |
| `np.isfinite()` | Identify finite values | `np.isfinite(a)` |

### 23.1 Random number generation: recommended modern style

The notebook uses `np.random.randint()`. For new projects, NumPy's generator API is recommended:

```python
rng = np.random.default_rng(seed=42)

random_integers = rng.integers(1, 100, size=10)
random_values = rng.random(size=5)
normal_values = rng.normal(loc=0, scale=1, size=100)
```

This makes the random generator explicit and reproducible.

### 23.2 Broadcasting

Broadcasting allows NumPy to perform operations between compatible shapes without manually repeating values.

```python
X = np.array([
    [10, 100],
    [20, 200],
    [30, 300]
])

feature_means = X.mean(axis=0)

centered = X - feature_means
print(centered)
```

NumPy subtracts the two feature means from every row. This is useful for centering data.

---

## 24. Pandas functions worth learning

| Function / attribute | Purpose | Example |
|---|---|---|
| `pd.Series()` | Create a Series | `pd.Series([1, 2, 3])` |
| `pd.DataFrame()` | Create a DataFrame | `pd.DataFrame(data)` |
| `pd.read_csv()` | Read CSV | `pd.read_csv("data.csv")` |
| `pd.read_excel()` | Read Excel | `pd.read_excel("data.xlsx")` |
| `.to_csv()` | Save CSV | `df.to_csv("clean.csv", index=False)` |
| `.head()` / `.tail()` | First / last rows | `df.head()` |
| `.shape` | Row and column count | `df.shape` |
| `.columns` | Column names | `df.columns` |
| `.dtypes` | Data types per column | `df.dtypes` |
| `.info()` | Dataset structure | `df.info()` |
| `.describe()` | Descriptive statistics | `df.describe()` |
| `.sample()` | Random sample of rows | `df.sample(5, random_state=42)` |
| `.loc[]` | Label-based selection | `df.loc[0:4]` |
| `.iloc[]` | Position-based selection | `df.iloc[0:4]` |
| `.value_counts()` | Frequency of values | `df["Class"].value_counts()` |
| `.unique()` | Unique values | `df["City"].unique()` |
| `.nunique()` | Number of unique values | `df["City"].nunique()` |
| `.isna()` / `.isnull()` | Find missing values | `df.isna()` |
| `.notna()` | Find non-missing values | `df.notna()` |
| `.dropna()` | Remove missing rows/columns | `df.dropna()` |
| `.fillna()` | Fill missing values | `df["Age"].fillna(df["Age"].median())` |
| `.duplicated()` | Identify duplicate rows | `df.duplicated()` |
| `.drop_duplicates()` | Remove duplicate rows | `df.drop_duplicates()` |
| `.astype()` | Convert data type | `df["Age"].astype(int)` |
| `pd.to_numeric()` | Convert to numeric | `pd.to_numeric(df["Age"], errors="coerce")` |
| `pd.to_datetime()` | Convert to dates | `pd.to_datetime(df["Date"])` |
| `.rename()` | Rename columns | `df.rename(columns={"old": "new"})` |
| `.drop()` | Remove rows/columns | `df.drop(columns=["ID"])` |
| `.sort_values()` | Sort by values | `df.sort_values("Salary")` |
| `.groupby()` | Group and aggregate | `df.groupby("City")["Salary"].mean()` |
| `.agg()` | Multiple aggregations | `.agg(["mean", "min", "max"])` |
| `.merge()` | Join DataFrames | `pd.merge(left, right, on="ID")` |
| `pd.concat()` | Combine DataFrames | `pd.concat([df1, df2])` |
| `.pivot_table()` | Summarise with a pivot table | `df.pivot_table(...)` |
| `.corr()` | Correlation matrix | `df[["Age", "Salary"]].corr()` |

### 24.1 Missing-value handling

Missing values are common in real datasets.

```python
# Count missing values in each column
print(df.isna().sum())

# Fill missing numeric values with the median
df["Age"] = df["Age"].fillna(df["Age"].median())

# Remove rows with missing values (use only when appropriate)
df_without_missing = df.dropna()
```

Do not automatically delete all rows with missing data. First understand why values are missing and whether removal could bias the dataset.

### 24.2 Duplicate handling

```python
print("Duplicate rows:", df.duplicated().sum())

df = df.drop_duplicates()
```

Check whether duplicates are genuinely repeated records before removing them.

### 24.3 Data type conversion

```python
df["Salary"] = pd.to_numeric(df["Salary"], errors="coerce")
df["Date"] = pd.to_datetime(df["Date"], errors="coerce")
```

`errors="coerce"` converts values that cannot be parsed into missing values (`NaN` or `NaT`).

---

## 25. How NumPy and Pandas fit into a typical AI/ML workflow

```text
Raw data (CSV / Excel / database)
              |
              v
       Pandas DataFrame
              |
              v
     Inspect and understand data
     - head()
     - info()
     - describe()
     - isna().sum()
              |
              v
       Clean the dataset
     - fillna()
     - drop_duplicates()
     - astype()
              |
              v
      Select useful features
     - column selection
     - loc / iloc
     - filtering
              |
              v
       Numerical preparation
     - NumPy arrays
     - reshape()
     - scaling
     - mathematical operations
              |
              v
       ML-ready feature matrix X
       and target vector y
              |
              v
       Model training and evaluation
```

### 25.1 Feature matrix `X` and target `y`

In supervised machine learning:

- `X` contains input features.
- `y` contains the target value or class that the model should predict.

Example:

```python
# Assume df contains Age, Salary, Tenure and Churn columns.
X = df[["Age", "Salary", "Tenure"]]
y = df["Churn"]

# Convert features to a NumPy array if a library requires it.
X_array = X.to_numpy()
y_array = y.to_numpy()
```

Do not include the target column inside `X` when it is the value being predicted. That can cause target leakage.

---

## 26. Important AI/ML data preparation tools beyond NumPy and Pandas

These are additional libraries to learn after becoming comfortable with the notebook topics.

### 26.1 Scikit-learn preprocessing

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler, MinMaxScaler
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder
```

| Tool | Purpose |
|---|---|
| `train_test_split()` | Split data into training and testing sets |
| `StandardScaler` | Standardize features (mean 0, standard deviation 1) |
| `MinMaxScaler` | Scale features to a chosen range |
| `SimpleImputer` | Fill missing values |
| `OneHotEncoder` | Convert categorical values into binary indicator columns |

Example:

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

X = df[["Age", "Salary", "Tenure"]]
y = df["Churn"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)

scaler = StandardScaler()

X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

**Critical rule:** fit preprocessing steps on training data only. Use the fitted transformation on test data. Do not call `fit_transform()` on the test set.

---

# Part D — Practice exercises

## 27. NumPy exercises

1. Create a 1D NumPy array containing `[5, 10, 15, 20, 25]`. Print its type, number of dimensions, shape, and size.
2. Create a 3 × 3 array containing numbers from 1 to 9.
3. Create an array of 10 zeros and an array of 10 ones.
4. Generate values from 0 to 20 with a step of 2 using `np.arange()`.
5. Generate 6 equally spaced values between 0 and 1 using `np.linspace()`.
6. From a 3 × 3 matrix, select the second row and the third column.
7. Filter all values greater than 5 from an array.
8. Calculate sum, mean, median, minimum, maximum, standard deviation, and variance.
9. Calculate column-wise and row-wise sums for a 2D array.
10. Reshape 12 values into a 3 × 4 matrix and flatten it again.
11. Apply Min-Max normalization to `[20, 40, 60, 80, 100]`.
12. Combine age, income, and experience arrays into one feature matrix using `np.column_stack()`.

## 28. Pandas exercises

1. Create a Series containing four salaries with employee labels.
2. Create a DataFrame from a dictionary containing Name, Age, Salary, and City.
3. Read a CSV file using `pd.read_csv()`.
4. Display the first 10 and last 5 rows.
5. Find the shape and data types of the dataset.
6. Display descriptive statistics.
7. Select one column and then select two columns.
8. Select rows using both `loc` and `iloc`.
9. Filter employees whose salary is above 50,000.
10. Filter employees whose salary is above 50,000 and performance is `"Fully Meets"`.
11. Create an annual salary column.
12. Create a High/Low salary category using `np.where()`.
13. Calculate average salary by recruitment source.
14. Group by performance score and recruitment source, then calculate mean, min, max, sum, and count.
15. Check for missing values and duplicate rows.

---

## 29. Quick revision sheet

| Topic | What to remember |
|---|---|
| NumPy | Numerical computing library |
| `ndarray` | NumPy's N-dimensional array |
| `ndim` | Number of dimensions |
| `shape` | Size of each dimension |
| `size` | Total number of elements |
| `zeros()` / `ones()` | Create arrays filled with 0 / 1 |
| `arange()` | Generate values using a step |
| `linspace()` | Generate a fixed number of evenly spaced values |
| Indexing | Select a particular value or row |
| Slicing | Select a range of values |
| Boolean mask | Filter values using conditions |
| `axis=0` | Aggregate down rows, giving one result per column |
| `axis=1` | Aggregate across columns, giving one result per row |
| `reshape()` | Change array shape without changing element count |
| `flatten()` | Convert to 1D copy |
| Min-Max scaling | Map values using minimum and maximum |
| `column_stack()` | Combine 1D feature arrays into columns |
| Pandas Series | One-dimensional labelled data |
| Pandas DataFrame | Two-dimensional labelled table |
| `read_csv()` | Load CSV data |
| `head()` / `tail()` | Inspect first / last rows |
| `info()` | Inspect columns, non-null counts and dtypes |
| `describe()` | Descriptive statistics |
| `loc` | Label-based selection |
| `iloc` | Integer-position-based selection |
| Boolean filtering | Select rows that satisfy conditions |
| `groupby()` | Group observations for analysis |
| `agg()` | Apply multiple summary functions |

## 30. Final takeaway from 13 December

The most important practical lesson is knowing when to use each library:

- Use **NumPy** when you need numerical arrays, mathematical operations, statistics, reshaping, filtering, and feature matrices.
- Use **Pandas** when you need to load, inspect, clean, select, filter, transform, and summarise tabular datasets.
- Use **scikit-learn preprocessing tools** when you are ready to prepare clean training and test data for ML models.

The notebook's path was:

```text
NumPy arrays
    |
    +--> Dimensions and shapes
    +--> Array creation
    +--> Indexing and Boolean filtering
    +--> Statistics and axis
    +--> Reshape and flatten
    +--> Normalization
    +--> Feature matrix construction
    |
    v
Pandas
    |
    +--> Series and DataFrame
    +--> Read CSV
    +--> Inspect dataset
    +--> Select rows and columns
    +--> Filter observations
    +--> Create new columns
    +--> Group and aggregate
    |
    v
AI/ML data preparation
    |
    +--> Clean data
    +--> Prepare features X and target y
    +--> Scale and encode
    +--> Train/test split
    +--> Model training
```
