# 19 December 2026 — Pandas Data Integration and Data Cleaning for AI/ML

> **Class source:** `19 dec.ipynb` (Jupyter Notebook).
>
> This README follows the notebook exercises: combining customer and order tables, reading a data-cleaning dataset, handling missing values, encoding categorical features, detecting outliers with the IQR method, and visualising outliers with a boxplot. The final section adds important AI/ML best practices and useful library functions.

## 1. What was taught in this class?

The notebook focuses on preparing real-world tabular data before machine learning.

1. Creating customer and order DataFrames.
2. Joining two DataFrames using `pd.merge()`.
3. Understanding inner, right, left, and outer joins.
4. Loading a CSV dataset with `pd.read_csv()`.
5. Finding missing values with `isnull().sum()`.
6. Handling missing values using row deletion, mean imputation, and median imputation.
7. Encoding categorical variables using label mapping and one-hot encoding.
8. Detecting outliers with the Interquartile Range (IQR).
9. Visualising outliers using a Seaborn boxplot.

---

# Part A — Combining datasets with Pandas

## 2. Why do we join datasets?

In real projects, information is often stored in multiple tables.

For example:
- A **customers** table stores customer information.
- An **orders** table stores each customer's purchases.

To analyse customer purchases, we need to combine information from both tables. Pandas provides `pd.merge()` for this.

## 3. Create the customer DataFrame

The notebook creates this customer dictionary:

```python
customers = {
    "customer_id": [101, 102, 103, 104, 105, 106],
    "customer_name": ["Amit", "Rahul", "Priya", "Sneha", "Vikas", "Neha"],
    "city": ["Delhi", "Mumbai", "Jaipur", "Delhi", "Pune", "Mumbai"],
    "gender": ["Male", "Male", "Female", "Female", "Male", "Female"],
    "age": [25, 32, 28, 35, 40, 29]
}

df_customers = pd.DataFrame(customers)
```

The resulting table contains 6 customers.

| customer_id | customer_name | city | gender | age |
|---:|---|---|---|---:|
| 101 | Amit | Delhi | Male | 25 |
| 102 | Rahul | Mumbai | Male | 32 |
| 103 | Priya | Jaipur | Female | 28 |
| 104 | Sneha | Delhi | Female | 35 |
| 105 | Vikas | Pune | Male | 40 |
| 106 | Neha | Mumbai | Female | 29 |

## 4. Create the orders DataFrame

The notebook creates an orders table:

```python
orders = {
    "order_id": [1001, 1002, 1003, 1004, 1005, 1006, 1007, 1008],
    "customer_id": [101, 102, 101, 103, 104, 105, 107, 102],
    "product": [
        "Laptop", "Mobile", "Mouse", "Laptop",
        "Tablet", "Mobile", "Keyboard", "Laptop"
    ],
    "amount": [55000, 25000, 1500, 60000, 18000, 22000, 3000, 58000],
    "order_date": [
        "2026-01-05", "2026-01-07", "2026-01-10", "2026-02-02",
        "2026-02-05", "2026-02-12", "2026-03-01", "2026-03-05"
    ]
}

df_orders = pd.DataFrame(orders)
```

Notice two important details:

- Customer `101` has two orders.
- Customer `102` also has two orders.
- Customer `107` appears in the orders table but does not appear in the customers table.
- Customer `106` appears in the customers table but has no order.

These differences help us understand the four types of joins.

## 5. `pd.merge()` — joining DataFrames

General syntax:

```python
pd.merge(
    left_dataframe,
    right_dataframe,
    on="common_column",
    how="join_type"
)
```

In the class example, the common key is `customer_id`.

### 5.1 Inner join

```python
inner_join = pd.merge(
    df_customers,
    df_orders,
    on="customer_id",
    how="inner"
)
```

An inner join keeps only keys that exist in **both** DataFrames.

In this example:
- Customer IDs 101, 102, 103, 104, and 105 match.
- Customer 106 is excluded because there is no order for 106.
- Customer 107 is excluded because there is no customer record for 107.

The result has 7 rows because customers 101 and 102 each have two orders.

**Remember:** inner join = matching records from both tables.

### 5.2 Right join

```python
right_join = pd.merge(
    df_customers,
    df_orders,
    on="customer_id",
    how="right"
)
```

A right join keeps every key from the **right DataFrame**, which is `df_orders`.

- All 8 orders remain.
- Customer 107's order remains even though customer details are missing.
- Customer fields for ID 107 become `NaN`.

**Remember:** right join = keep all rows from the right table.

### 5.3 Left join

```python
left_join = pd.merge(
    df_customers,
    df_orders,
    on="customer_id",
    how="left"
)
```

A left join keeps every key from the **left DataFrame**, which is `df_customers`.

- All 6 customer records remain.
- Customer 106 remains even though no matching order exists.
- Order-related fields for customer 106 become missing (`NaN`).
- Customer 107 is not included because it is not in the left table.

**Remember:** left join = keep all rows from the left table.

### 5.4 Outer join (full outer join)

```python
outer_join = pd.merge(
    df_customers,
    df_orders,
    on="customer_id",
    how="outer"
)
```

An outer join keeps all keys from both DataFrames.

- Matching customer/order records are combined.
- Customer 106 remains with missing order details.
- Customer 107 remains with missing customer details.

**Remember:** outer join = keep all records from both tables.

### 5.5 Join comparison

| Join type | What is retained? | Class example |
|---|---|---|
| `inner` | Matching keys in both tables | IDs 101–105 |
| `left` | Every key in the left table | Includes customer 106 |
| `right` | Every key in the right table | Includes order for customer 107 |
| `outer` | Every key from both tables | Includes customers 106 and 107 |

### 5.6 Visual mental model

```text
CUSTOMERS (left)                  ORDERS (right)
101, 102, 103, 104, 105, 106      101, 102, 103, 104, 105, 107

INNER  -> keys present in both
LEFT   -> all customer keys, plus matching orders
RIGHT  -> all order keys, plus matching customer details
OUTER  -> all keys from both tables
```

### 5.7 Why do row counts sometimes increase after a merge?

A customer can have multiple orders. When one customer row matches two order rows, the customer details are repeated in the result.

For example, customer 101 has two orders, so customer 101 appears twice after merging.

This is expected for a one-to-many relationship. It is not automatically a duplicate-data problem.

### 5.8 Useful merge options

```python
# Use different key names in the two DataFrames
pd.merge(
    customers_df,
    orders_df,
    left_on="customer_id",
    right_on="cust_id",
    how="inner"
)

# Add an indicator column to show where each row came from
pd.merge(
    df_customers,
    df_orders,
    on="customer_id",
    how="outer",
    indicator=True
)

# Validate an expected relationship
pd.merge(
    df_customers,
    df_orders,
    on="customer_id",
    how="left",
    validate="one_to_many"
)
```

`validate` is useful for catching unexpected key relationships. Use the relationship that actually matches the data.

---

# Part B — Missing-value handling

## 6. Load the data-cleaning dataset

The notebook loads:

```python
df = pd.read_csv("data_cleaning_dataset.csv")
```

The displayed dataset has **470 rows and 6 columns**:

| Column | Meaning |
|---|---|
| `CustomerID` | Customer identifier |
| `Age` | Customer age |
| `Gender` | Gender category |
| `City` | City category |
| `Monthly_Income` | Monthly income |
| `Purchase_Amount` | Purchase amount |

The notebook's data is a practice dataset. Its displayed values include some unusually large repeated income and purchase values, which become relevant in the outlier exercise.

## 7. Find missing values

The notebook runs:

```python
df.isnull().sum()
```

The output is:

| Column | Missing values |
|---|---:|
| `CustomerID` | 0 |
| `Age` | 46 |
| `Gender` | 0 |
| `City` | 0 |
| `Monthly_Income` | 45 |
| `Purchase_Amount` | 44 |

### 7.1 What does `isnull()` do?

`isnull()` checks each cell:
- `True` means the value is missing.
- `False` means the value is present.

### 7.2 What does `sum()` do here?

In Pandas, Boolean `True` values are counted as 1 and `False` values as 0. Therefore:

```python
df.isnull().sum()
```

counts missing values in each column.

Useful alternatives:

```python
df.isna().sum()                 # Same missing-value count
df.isna().sum().sum()           # Total missing cells in the entire DataFrame
df.notna().sum()                # Non-missing count in each column
df.isna().mean() * 100          # Percentage missing in each column
```

## 8. Method 1 — Remove rows with missing values: `dropna()`

The notebook uses:

```python
clean_df_drop = df.dropna()
```

`dropna()` removes rows that contain at least one missing value by default.

The notebook output changes from:

- Original: 470 rows.
- After `dropna()`: 350 rows.

So 120 rows were removed because at least one field was missing.

### Advantages

- Simple.
- Produces a dataset with no missing cells in the retained rows.

### Disadvantages

- Removes potentially useful observations.
- Can reduce the dataset significantly.
- Can introduce bias if missingness is not random.

**Important:** `dropna()` returns a new DataFrame by default. It does not replace `df` unless you assign the result.

```python
clean_df_drop = df.dropna()
```

## 9. Method 2 — Fill missing values with the mean

The notebook fills missing `Age` values with the column mean:

```python
df["Age"] = df["Age"].fillna(df["Age"].mean())
```

Step by step:

1. `df["Age"]` selects the Age column.
2. `.mean()` calculates the mean of available age values.
3. `.fillna(...)` replaces missing Age values with that mean.
4. The assignment stores the filled values back in the Age column.

The notebook output shows the imputed age value as approximately `44.063679`.

### When is mean imputation appropriate?

Mean imputation can be useful for numerical data when:
- The feature is reasonably symmetric.
- Extreme outliers are not strongly affecting the mean.
- A simple baseline treatment is appropriate.

### Limitation

The mean is sensitive to outliers. If a column contains extreme values, the mean can be pulled away from the typical observation.

## 10. Method 3 — Fill missing values with the median

The notebook fills missing monthly income using the median:

```python
df["Monthly_Income"] = df["Monthly_Income"].fillna(
    df["Monthly_Income"].median()
)
```

The median is the middle value after sorting the available observations.

### Why use the median for income?

Income distributions are often skewed and can contain unusually large values. The median is less sensitive to extreme values than the mean.

### Mean vs median

| Mean | Median |
|---|---|
| Arithmetic average | Middle sorted value |
| Sensitive to extreme values | More robust to extreme values |
| Often useful for fairly symmetric data | Often useful for skewed data |

### 10.1 What remains missing?

After the notebook fills Age and Monthly_Income, its next missing-value check shows:

| Column | Missing values remaining |
|---|---:|
| `CustomerID` | 0 |
| `Age` | 0 |
| `Gender` | 0 |
| `City` | 0 |
| `Monthly_Income` | 0 |
| `Purchase_Amount` | 44 |

**Important observation:** the notebook does not fill or remove the remaining 44 missing `Purchase_Amount` values after these steps. Therefore, the DataFrame is not yet completely free of missing values.

Before training an ML model, decide how to handle this remaining column based on its meaning and the modelling task.

---

# Part C — Categorical encoding

## 11. Why do we encode categorical data?

Many machine-learning algorithms require numerical input. But real datasets often contain text categories such as:

- Gender: Male, Female.
- City: Delhi, Mumbai, Chennai, Bangalore.

Encoding converts categories into numerical representations.

The notebook demonstrates label mapping and one-hot encoding.

## 12. Label encoding using `map()`

The notebook maps gender values:

```python
df["gender_encoded"] = df["Gender"].map({
    "Male": 1,
    "Female": 0
})
```

Result:

| Gender | gender_encoded |
|---|---:|
| Male | 1 |
| Female | 0 |
| Female | 0 |
| Male | 1 |

### How does `map()` work?

It uses the dictionary to replace each category with its corresponding value.

```python
{"Male": 1, "Female": 0}
```

### Important limitation

If a value is not present in the mapping dictionary, `map()` returns a missing value for that row.

```python
df["Gender"].map({
    "Male": 1,
    "Female": 0
})
```

Check the output for unexpected missing values after mapping.

### Is this always the right encoding?

Binary mapping is convenient for two categories. For nominal categories with no natural order, assigning arbitrary integer values can accidentally suggest an order.

For example, mapping cities as Delhi=0, Mumbai=1, Chennai=2 may make some models interpret the numbers as ordered or as having meaningful distances.

For nominal categories, one-hot encoding is often safer.

---

## 13. One-hot encoding with `pd.get_dummies()`

The notebook encodes City:

```python
encoded_df = pd.get_dummies(
    df,
    columns=["City"],
    dtype=int
)
```

Instead of keeping one text column, Pandas creates separate indicator columns:

- `City_Bangalore`
- `City_Chennai`
- `City_Delhi`
- `City_Mumbai`

Example:

| City | City_Bangalore | City_Chennai | City_Delhi | City_Mumbai |
|---|---:|---:|---:|---:|
| Chennai | 0 | 1 | 0 | 0 |
| Delhi | 0 | 0 | 1 | 0 |
| Mumbai | 0 | 0 | 0 | 1 |
| Bangalore | 1 | 0 | 0 | 0 |

A value of 1 means the row belongs to that category; 0 means it does not.

## 14. One-hot encoding Gender

The notebook also runs:

```python
encoded_df = pd.get_dummies(
    df,
    columns=["Gender"],
    dtype=int
)
```

This creates:

- `Gender_Female`
- `Gender_Male`

Example:

| Gender_Female | Gender_Male | Original category |
|---:|---:|---|
| 1 | 0 | Female |
| 0 | 1 | Male |

### Label mapping vs one-hot encoding

| Method | Example | Best suited for |
|---|---|---|
| Binary mapping | Male=1, Female=0 | Two-category variables when a binary representation is suitable |
| One-hot encoding | City_Delhi, City_Mumbai, etc. | Nominal categories without a natural order |

### Important notebook detail

In cell 15, the notebook creates `encoded_df` from `df` with City encoded.

In cell 16, it creates `encoded_df` again from `df` with Gender encoded. This second assignment replaces the previous `encoded_df` variable; it does not add Gender encoding to the earlier City-encoded result.

To encode both columns together:

```python
encoded_df = pd.get_dummies(
    df,
    columns=["City", "Gender"],
    dtype=int
)
```

---

# Part D — Outlier detection

## 15. What is an outlier?

An outlier is an observation that is unusually far from the majority of values in a dataset.

Examples:
- Most monthly incomes are between 30,000 and 120,000, but one value is 350,000.
- Most customer ages are between 20 and 60, but one age is 150.

An outlier may be:
- A data-entry error.
- A measurement error.
- A rare but valid observation.
- A meaningful unusual case.

**Never remove an outlier automatically.** First investigate whether it is an error or a genuine observation.

## 16. Interquartile Range (IQR) method

The notebook uses the IQR method to detect outliers in `Monthly_Income`.

### 16.1 Quartiles

- **Q1 (first quartile):** 25th percentile.
- **Q2:** 50th percentile, or median.
- **Q3 (third quartile):** 75th percentile.

The Interquartile Range is:

$$
IQR=Q3-Q1
$$

It measures the spread of the middle 50% of observations.

### 16.2 Calculate the lower and upper bounds

The notebook uses:

```python
Q1 = df["Monthly_Income"].quantile(0.25)
Q3 = df["Monthly_Income"].quantile(0.75)

IQR = Q3 - Q1

lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
```

Formulas:

$$
\text{Lower Bound}=Q1-1.5(IQR)
$$

$$
\text{Upper Bound}=Q3+1.5(IQR)
$$

Values outside these limits are flagged as potential outliers.

### 16.3 Filter outliers

The notebook uses:

```python
outliers = df[
    (df["Monthly_Income"] < lower_bound)
    |
    (df["Monthly_Income"] > upper_bound)
]

outliers
```

The logic is:

- Income below the lower bound **OR**
- Income above the upper bound.

The `|` operator means OR for Pandas Boolean conditions.

The notebook output flags 10 rows. Their displayed `Monthly_Income` values are `350238.408019`.

### 16.4 Why multiply IQR by 1.5?

The 1.5 × IQR rule is a conventional statistical rule for flagging potential outliers. It is not a guarantee that every flagged value is wrong.

Use it as a way to identify observations for investigation.

---

## 17. Boxplot for outlier detection

The notebook imports Matplotlib and Seaborn:

```python
import matplotlib.pyplot as plt
import seaborn as sns

sns.boxplot(x=df["Monthly_Income"])

plt.title("Monthly income outlier detection")
plt.xlabel("Monthly income")
plt.show()
```

A boxplot displays:

- The median (line inside the box).
- Q1 and Q3 (the box edges).
- The interquartile range (box length).
- Whiskers (the range of non-outlier observations under the plotting rule).
- Individual points beyond the whiskers (potential outliers).

The boxplot provides a visual way to inspect the same kind of unusual values that the IQR calculation flags.

![Monthly income outlier detection boxplot](images/monthly_income_outlier_boxplot.png)

If the notebook image is not available in a different environment, rerun the plotting cell to generate it.

---

# Part E — Important AI/ML data-cleaning knowledge

> **Extra learning:** This section extends the notebook topics with practical considerations that matter when preparing datasets for ML.

## 18. A reliable data-cleaning workflow

```text
Raw dataset
    |
    v
Inspect data
    |
    +--> shape
    +--> info()
    +--> describe()
    +--> isna().sum()
    |
    v
Handle missing values
    |
    +--> remove rows only when justified
    +--> mean / median imputation
    +--> categorical imputation
    |
    v
Encode categorical features
    |
    +--> binary mapping
    +--> one-hot encoding
    |
    v
Investigate outliers
    |
    +--> IQR calculation
    +--> boxplot
    +--> domain validation
    |
    v
Prepare X (features) and y (target)
    |
    v
Train / validation / test split
    |
    v
Fit preprocessing on training data
    |
    v
Transform validation and test data
    |
    v
Train and evaluate the ML model
```

## 19. Missing-value functions to know

| Function | Purpose | Example |
|---|---|---|
| `isna()` / `isnull()` | Identify missing values | `df.isna()` |
| `notna()` | Identify present values | `df.notna()` |
| `isna().sum()` | Count missing values per column | `df.isna().sum()` |
| `dropna()` | Remove missing rows/columns | `df.dropna()` |
| `fillna()` | Fill missing values | `df["Age"].fillna(30)` |
| `interpolate()` | Estimate missing values from nearby values | `df["Value"].interpolate()` |

### Categorical missing-value example

```python
df["City"] = df["City"].fillna(df["City"].mode()[0])
```

`mode()` returns the most frequent value(s). `[0]` selects the first mode.

## 20. Outlier-related NumPy/Pandas functions

```python
# Quartiles
q1 = df["Monthly_Income"].quantile(0.25)
q2 = df["Monthly_Income"].quantile(0.50)
q3 = df["Monthly_Income"].quantile(0.75)

# IQR
iqr = q3 - q1

# Bounds
lower = q1 - 1.5 * iqr
upper = q3 + 1.5 * iqr

# Boolean mask for values inside the bounds
inside = df["Monthly_Income"].between(lower, upper)

# Potential outliers
potential_outliers = df.loc[~inside]
```

Other useful methods:

| Method | Purpose |
|---|---|
| `.quantile()` | Calculate percentiles/quartiles |
| `.median()` | Calculate median |
| `.mean()` | Calculate mean |
| `.std()` | Calculate standard deviation |
| `.between()` | Check whether values lie within a range |
| `.clip()` | Cap values at lower/upper limits |

`clip()` changes extreme values to the chosen limits. This is called capping or winsorisation in some contexts. Do not apply it without understanding the data.

## 21. Encoding tools to know

| Tool | Purpose |
|---|---|
| `Series.map()` | Map values using a dictionary or function |
| `pd.get_dummies()` | One-hot encode categories |
| `Series.astype("category")` | Represent a column as categorical data |
| `sklearn.preprocessing.OneHotEncoder` | One-hot encoding in an ML preprocessing pipeline |
| `sklearn.preprocessing.OrdinalEncoder` | Encode categories with integer codes when an order is meaningful or intentionally defined |
| `sklearn.preprocessing.LabelEncoder` | Encode target labels (commonly `y`), not generally the input feature columns |

Example with scikit-learn:

```python
from sklearn.preprocessing import OneHotEncoder

encoder = OneHotEncoder(handle_unknown="ignore")

city_encoded = encoder.fit_transform(
    df[["City"]]
)
```

For real ML workflows, fit encoders on training data only, then use the fitted encoder to transform validation and test data.

## 22. Avoid data leakage

Data leakage happens when information from outside the training process improperly influences model training.

For example, if you calculate a median using the entire dataset before splitting into training and test sets, information from the test set has influenced preprocessing.

A safer workflow is:

1. Split into training and test sets.
2. Calculate imputation values using training data only.
3. Fit the encoder using training data only.
4. Fit scaling using training data only.
5. Apply those fitted transformations to test data.

Scikit-learn pipelines help keep these steps consistent.

```python
from sklearn.model_selection import train_test_split
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline

X = df[["Age", "Monthly_Income", "Purchase_Amount"]]
y = df["Gender"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)

numeric_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

X_train_ready = numeric_pipeline.fit_transform(X_train)
X_test_ready = numeric_pipeline.transform(X_test)
```

This is an illustrative numeric-feature pipeline. For a real classification task, choose a meaningful target and include categorical preprocessing as required.

---

# Part F — Python practice

## 23. Practice: merge two tables

```python
import pandas as pd

customers = pd.DataFrame({
    "customer_id": [1, 2, 3],
    "name": ["Asha", "Bilal", "Chen"]
})

orders = pd.DataFrame({
    "order_id": [101, 102, 103],
    "customer_id": [1, 1, 4],
    "amount": [500, 700, 900]
})

inner = pd.merge(customers, orders, on="customer_id", how="inner")
left = pd.merge(customers, orders, on="customer_id", how="left")
right = pd.merge(customers, orders, on="customer_id", how="right")
outer = pd.merge(customers, orders, on="customer_id", how="outer")

print("INNER\n", inner)
print("LEFT\n", left)
print("RIGHT\n", right)
print("OUTER\n", outer)
```

Questions:
- Why does customer 3 appear in the left join but not the inner join?
- Why does customer 4 appear in the right join?
- Why does customer 4 have missing customer details?

## 24. Practice: missing values

```python
df = pd.DataFrame({
    "Age": [20, 25, None, 35, None],
    "Income": [20000, None, 30000, 40000, 50000]
})

print(df.isna().sum())

df["Age"] = df["Age"].fillna(df["Age"].mean())
df["Income"] = df["Income"].fillna(df["Income"].median())

print(df)
print(df.isna().sum())
```

Questions:
- Which column uses mean imputation?
- Which column uses median imputation?
- Why might median be preferable for a skewed income column?

## 25. Practice: categorical encoding

```python
df = pd.DataFrame({
    "Gender": ["Male", "Female", "Female", "Male"],
    "City": ["Rome", "Milan", "Rome", "Naples"]
})

df["Gender_encoded"] = df["Gender"].map({
    "Male": 1,
    "Female": 0
})

encoded = pd.get_dummies(
    df,
    columns=["City"],
    dtype=int
)

print(encoded)
```

Questions:
- What does `map()` do?
- Why does one-hot encoding create multiple City columns?
- What happens if a new category appears that was not in a mapping dictionary?

## 26. Practice: IQR outlier detection

```python
income = pd.Series([
    25000, 30000, 32000, 35000, 37000,
    40000, 42000, 45000, 48000, 350000
])

q1 = income.quantile(0.25)
q3 = income.quantile(0.75)
iqr = q3 - q1

lower = q1 - 1.5 * iqr
upper = q3 + 1.5 * iqr

outliers = income[(income < lower) | (income > upper)]

print("Q1:", q1)
print("Q3:", q3)
print("IQR:", iqr)
print("Lower bound:", lower)
print("Upper bound:", upper)
print("Potential outliers:", outliers.tolist())
```

Questions:
- What does IQR measure?
- Why are the lower and upper bounds calculated?
- Does being flagged as an outlier prove that a value is incorrect?

---

## 27. Quick revision sheet

| Topic | Remember |
|---|---|
| `pd.merge()` | Combine DataFrames using common keys |
| Inner join | Keep matching keys from both tables |
| Left join | Keep all keys from the left table |
| Right join | Keep all keys from the right table |
| Outer join | Keep all keys from both tables |
| One-to-many merge | One row can match multiple rows, increasing result rows |
| `isnull().sum()` | Count missing values in each column |
| `dropna()` | Remove rows/columns with missing values |
| `fillna()` | Replace missing values |
| Mean imputation | Fill with the average |
| Median imputation | Fill with the middle value |
| `map()` | Replace categories using a mapping |
| Label/binary encoding | Represent categories with numeric labels |
| One-hot encoding | Create indicator columns for categories |
| Q1 | 25th percentile |
| Q2 | 50th percentile / median |
| Q3 | 75th percentile |
| IQR | Q3 − Q1 |
| Lower outlier bound | Q1 − 1.5 × IQR |
| Upper outlier bound | Q3 + 1.5 × IQR |
| Boxplot | Visualise median, quartiles, spread and potential outliers |
| Data leakage | Test/validation information improperly influences training |

## 28. What to remember from 19 December

The notebook's learning path is:

```text
Pandas DataFrames
      |
      v
Merge customer and order tables
      |
      +--> Inner join
      +--> Right join
      +--> Left join
      +--> Outer join
      |
      v
Load a real-style CSV dataset
      |
      v
Inspect missing values
      |
      +--> dropna()
      +--> fillna(mean)
      +--> fillna(median)
      |
      v
Encode categorical columns
      |
      +--> map()
      +--> pd.get_dummies()
      |
      v
Detect potential outliers
      |
      +--> Q1 and Q3
      +--> IQR
      +--> Lower and upper bounds
      +--> Boxplot
      |
      v
Prepare cleaner data for AI/ML
```

**Central takeaway:** before training a machine-learning model, you must understand how the data is structured, combine related tables correctly, handle missing values, convert categorical features into numerical representations, and investigate unusual observations. These are core data-preparation skills in practical AI/ML.
