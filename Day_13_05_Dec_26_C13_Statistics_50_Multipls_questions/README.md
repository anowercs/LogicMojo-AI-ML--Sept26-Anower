# 05 December 2026 — Statistics: Correlation, Covariance & Linear Regression

> **Course:** AI / ML Foundations  
> **Class date:** 05 December 2026  
> **Source material:** `pdf24_converted.pdf` (8 pages of handwritten class notes) and `AI_ML_Class_50_MCQ_Assessment.docx` (50-question assessment)  
> **Purpose:** Detailed revision notes followed by all 50 assessment questions, answer keys, and explanations for every option.

---

## Table of Contents

1. [Correlation](#1-correlation)
2. [Covariance](#2-covariance)
3. [Worked Example: Study Hours and Marks](#3-worked-example-study-hours-and-marks)
4. [Linear Regression](#4-linear-regression)
5. [Predicted Values, Residuals and SSE](#5-predicted-values-residuals-and-sse)
6. [Quick Revision Tables](#6-quick-revision-tables)
7. [Python Practice](#7-python-practice)
8. [Class Assessment — 50 MCQs with Answers and Full Option Explanations](#8-class-assessment--50-mcqs-with-answers-and-full-option-explanations)

---

# 1. Correlation

## 1.1 What is correlation?

**Correlation** measures the strength and direction of the relationship between two variables.

For example, consider:

- Number of hours a student studies.
- Marks obtained by that student.

We may want to know whether students who study more hours tend to obtain higher marks.

Correlation helps describe how two variables move in relation to each other.

## 1.2 Positive correlation

A **positive correlation** means that when one variable increases, the other variable tends to increase as well.

Example:

- Study hours increase.
- Exam marks tend to increase.

This does not mean every individual observation must follow the same pattern. Correlation describes the overall tendency in the data.

## 1.3 Negative correlation

A **negative correlation** means that when one variable increases, the other variable tends to decrease.

Example:

- The number of hours spent procrastinating increases.
- The time available for studying tends to decrease.

## 1.4 Zero correlation

A correlation close to zero indicates little or no **linear relationship** between the two variables.

Important: zero Pearson correlation does not necessarily mean that the variables have no relationship at all. A strong nonlinear relationship can still have a Pearson correlation close to zero.

## 1.5 Understanding the correlation coefficient

The Pearson correlation coefficient is commonly represented by $r$.

Its value always lies between -1 and +1:

$$
-1 \leq r \leq +1
$$

The handwritten class notes give the following guide:

| Correlation coefficient | Interpretation |
|---:|---|
| $+1.0$ | Perfect positive correlation |
| $+0.8$ | Strong positive correlation |
| $+0.5$ | Moderate positive correlation |
| $0$ | No linear correlation |
| $-0.5$ | Moderate negative correlation |
| $-0.8$ | Strong negative correlation |
| $-1.0$ | Perfect negative correlation |

These strength labels are general guidelines, not universal cut-offs. Context and the data matter.

### How to interpret the sign

- Positive sign (`+`): the variables tend to move in the same direction.
- Negative sign (`−`): the variables tend to move in opposite directions.
- Value near zero: weak linear association.
- Value near +1 or −1: strong linear association.

### How to interpret example values

**Example 1: $r=+0.8$**

There is a strong positive linear relationship. Higher values of one variable tend to be associated with higher values of the other.

**Example 2: $r=-0.8$**

There is a strong negative linear relationship. Higher values of one variable tend to be associated with lower values of the other.

**Example 3: $r=0$**

There is no linear association measured by Pearson correlation. A nonlinear relationship may still exist.

## 1.6 Pearson correlation formula

The Pearson correlation coefficient can be calculated using covariance and standard deviations:

$$
r_{XY} = \frac{\operatorname{Cov}(X,Y)}{\sigma_X \sigma_Y}
$$

Where:

- $r_{XY}$ = Pearson correlation between X and Y.
- $\operatorname{Cov}(X,Y)$ = covariance between X and Y.
- $\sigma_X$ = standard deviation of X.
- $\sigma_Y$ = standard deviation of Y.

Correlation is a **standardized form of covariance**. Dividing by the two standard deviations removes the measurement units, so the coefficient is always between -1 and +1.

## 1.7 What correlation does not tell us

Correlation does not by itself establish:

- That one variable causes the other.
- Which variable is responsible for a change.
- Whether a third variable influences both variables.
- Whether the relationship is linear if we only look at a single coefficient.

Always inspect the data and the research context.

---

# 2. Covariance

## 2.1 What is covariance?

**Covariance** describes whether two variables tend to move together relative to their respective means.

It helps us understand the direction of their joint variation.

- Positive covariance: the variables tend to be above their means together and below their means together.
- Negative covariance: when one variable is above its mean, the other tends to be below its mean.
- Covariance near zero: little linear joint variation is indicated.

## 2.2 Sample covariance formula

The handwritten notes use the sample covariance formula:

$$
\operatorname{Cov}(X,Y) =
\frac{\sum_{i=1}^{n}(X_i-\bar X)(Y_i-\bar Y)}{n-1}
$$

Where:

| Symbol | Meaning |
|---|---|
| $X_i$ | The i-th observation of variable X |
| $Y_i$ | The i-th observation of variable Y |
| $\bar X$ | Mean of X |
| $\bar Y$ | Mean of Y |
| $n$ | Number of paired observations |
| $n-1$ | Sample covariance denominator |

### What does the formula do?

For each observation:

1. Subtract the mean of X from the X value.
2. Subtract the mean of Y from the Y value.
3. Multiply the two deviations.
4. Add all the products.
5. Divide by $n-1$ to obtain the sample covariance.

The product of deviations is important:

- Two positive deviations produce a positive product.
- Two negative deviations also produce a positive product.
- One positive and one negative deviation produce a negative product.

## 2.3 Why divide by $n-1$?

The formula shown in the notes is for **sample covariance**. It uses $n-1$ in the denominator.

When calculating covariance for an entire population rather than estimating it from a sample, the population formula uses $N$:

$$
\operatorname{Cov}_{population}(X,Y) =
\frac{\sum_{i=1}^{N}(X_i-\mu_X)(Y_i-\mu_Y)}{N}
$$

Do not confuse the sample formula with the population formula.

## 2.4 Covariance versus correlation

| Feature | Covariance | Correlation |
|---|---|---|
| What it describes | Direction of joint variation | Direction and strength of linear association |
| Range | Not restricted to -1 and +1 | From -1 to +1 |
| Units | Depends on the units of X and Y | Unit-free |
| Scale-dependent | Yes | No, for positive changes of measurement scale |
| Interpretation | Magnitude depends on units | Easier to compare across variable pairs |

**Remember:** Correlation is standardized covariance:

$$
r_{XY} = \frac{\operatorname{Cov}(X,Y)}{\sigma_X \sigma_Y}
$$

---

# 3. Worked Example: Study Hours and Marks

The handwritten notes provide this small dataset:

| Student | Study hours (X) | Marks (Y) |
|---|---:|---:|
| A | 1 | 20 |
| B | 2 | 30 |
| C | 3 | 40 |

The notes also show:

- Mean study hours = 2.
- Mean marks = 30.

Let's calculate the sample covariance step by step.

## 3.1 Calculate the means

For study hours:

$$
\bar X = \frac{1+2+3}{3} = 2
$$

For marks:

$$
\bar Y = \frac{20+30+40}{3} = 30
$$

## 3.2 Calculate deviations from the means

For every student, calculate $X_i-\bar X$ and $Y_i-\bar Y$.

| Student | X | Y | $X_i-\bar X$ | $Y_i-\bar Y$ |
|---|---:|---:|---:|---:|
| A | 1 | 20 | -1 | -10 |
| B | 2 | 30 | 0 | 0 |
| C | 3 | 40 | +1 | +10 |

## 3.3 Multiply the deviations

Now calculate:

$$
(X_i-\bar X)(Y_i-\bar Y)
$$

| Student | X deviation | Y deviation | Product |
|---|---:|---:|---:|
| A | -1 | -10 | 10 |
| B | 0 | 0 | 0 |
| C | +1 | +10 | 10 |
| **Sum** | | | **20** |

## 3.4 Calculate sample covariance

There are three observations, so $n=3$.

$$
\operatorname{Cov}(X,Y) =
\frac{20}{3-1}
$$

$$
\boxed{\operatorname{Cov}(X,Y)=10}
$$

The covariance is positive. In this small dataset, higher study hours are associated with higher marks.

## 3.5 Calculate Pearson correlation for this example

The values follow a perfectly straight increasing relationship:

- When study hours increase by 1, marks increase by 10.
- All three points lie exactly on a straight line.

Therefore:

$$
\boxed{r=+1}
$$

This is a perfect positive linear correlation in this example.

**Interpretation:** In this dataset, study hours and marks have a perfect positive linear relationship. This tiny illustrative dataset does not establish that studying causes the marks to increase.

---

# 4. Linear Regression

## 4.1 What is regression?

**Linear regression** is a method for describing and predicting the relationship between a dependent variable and one or more independent variables.

The handwritten notes use the straight-line equation:

$$
y = mx+c
$$

In simple linear regression, the same idea is commonly written as:

$$
\hat y = \beta_0 + \beta_1 x
$$

Where:

- $x$ = input / independent variable.
- $y$ = actual outcome.
- $\hat y$ = predicted outcome.
- $\beta_0$ = intercept.
- $\beta_1$ = slope / coefficient.

## 4.2 Understanding slope and intercept

### Slope ($\beta_1$)

The slope tells us how much the predicted outcome changes when X increases by one unit.

For example, if the model is:

$$
\hat y = 50 + 8x
$$

The slope is 8.

This means that for every one-unit increase in X, the predicted Y increases by 8 units.

### Intercept ($\beta_0$)

The intercept is the predicted value of Y when X is zero.

In the example:

$$
\hat y = 50 + 8x
$$

The intercept is 50.

When $x=0$:

$$
\hat y = 50 + 8(0)=50
$$

The intercept is a mathematical part of the fitted line. It may or may not have a meaningful real-world interpretation if X = 0 is outside the observed data range.

## 4.3 Actual value versus predicted value

These two terms are different:

- **Actual value:** The value observed in the real dataset.
- **Predicted value:** The value estimated by the regression model.

For example:

| Student | Actual marks | Predicted marks |
|---|---:|---:|
| A | 80 | 75 |
| B | 60 | 65 |
| C | 90 | 85 |

A regression model tries to produce predictions that are close to the observed values.

## 4.4 Example: predicting salary from experience

The handwritten notes show an example in which salary is modeled as a function of experience:

$$
\text{Salary} = f(\text{Experience in years})
$$

Here:

- Independent variable (X): experience in years.
- Dependent variable (Y): salary.

A simple linear regression model could be written as:

$$
\widehat{\text{Salary}} =
\beta_0 + \beta_1(\text{Experience})
$$

The model estimates an intercept and a coefficient from the available training data.

The same general idea can be applied to other predictors, such as age or educational qualification, although a categorical feature such as qualification needs an appropriate numerical encoding in a regression model.

---

# 5. Predicted Values, Residuals and SSE

## 5.1 What is a residual?

A **residual** is the difference between an actual observed value and the value predicted by the model.

The handwritten notes give the formula:

$$
\boxed{\text{Residual} = \text{Actual} - \text{Predicted}}
$$

Or, for observation $i$:

$$
e_i = y_i-\hat y_i
$$

Where:

- $y_i$ = actual observed value.
- $\hat y_i$ = predicted value.
- $e_i$ = residual.

## 5.2 Interpret the sign of a residual

| Residual | Meaning |
|---:|---|
| Positive | Actual value is greater than predicted |
| Negative | Actual value is less than predicted |
| Zero | Actual value equals predicted |

### Positive residual example

Actual marks = 80  
Predicted marks = 75

$$
e = 80-75=+5
$$

The model underpredicted by 5 marks.

### Negative residual example

Actual marks = 60  
Predicted marks = 65

$$
e = 60-65=-5
$$

The model overpredicted by 5 marks.

## 5.3 Worked residual table from the handwritten notes

| Observation | Actual marks | Predicted marks | Residual = Actual − Predicted |
|---|---:|---:|---:|
| 1 | 80 | 75 | +5 |
| 2 | 60 | 65 | -5 |
| 3 | 90 | 85 | +5 |

The residuals are:

$$
5,\ -5,\ 5
$$

## 5.4 Sum of Squared Errors (SSE)

The notes introduce the sum of squared residuals. This is commonly called **Sum of Squared Errors (SSE)** or **Residual Sum of Squares (RSS)**.

$$
SSE = \sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

In words:

1. Calculate each residual.
2. Square each residual.
3. Add the squared residuals.

Using the example:

$$
SSE = 5^2 + (-5)^2 + 5^2
$$

$$
SSE = 25+25+25
$$

$$
\boxed{SSE=75}
$$

Why square the residuals?

- Negative and positive errors do not cancel each other.
- Larger errors receive a larger penalty.
- The total provides a measure of the model's squared prediction error on these observations.

For the same dataset and target units, a lower SSE means a smaller total squared error. When comparing models, use the same observations and consider the number of observations and model complexity; raw SSE alone is not always enough for a fair comparison.

---

# 6. Quick Revision Tables

## 6.1 Correlation coefficient

| Value of $r$ | Meaning |
|---:|---|
| +1 | Perfect positive linear correlation |
| +0.8 | Strong positive linear correlation |
| +0.5 | Moderate positive linear correlation |
| 0 | No linear correlation |
| -0.5 | Moderate negative linear correlation |
| -0.8 | Strong negative linear correlation |
| -1 | Perfect negative linear correlation |

## 6.2 Covariance and correlation

| Question | Covariance | Correlation |
|---|---|---|
| Can it be positive or negative? | Yes | Yes |
| Is it bounded from -1 to +1? | No | Yes |
| Does it depend on units? | Yes | No |
| Does it describe direction? | Yes | Yes |
| Does it give a standardized strength measure? | No | Yes |

## 6.3 Regression vocabulary

| Term | Meaning |
|---|---|
| Independent variable (X) | Input / predictor |
| Dependent variable (Y) | Outcome to be predicted |
| Slope / coefficient | Predicted change in Y for a one-unit increase in X |
| Intercept | Predicted Y when X is zero |
| Actual value | Observed value in the dataset |
| Predicted value | Model's estimated value |
| Residual | Actual value minus predicted value |
| SSE | Sum of all squared residuals |

## 6.4 Formulas to remember

| Concept | Formula |
|---|---|
| Pearson correlation | $r_{XY}=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}$ |
| Sample covariance | $\operatorname{Cov}(X,Y)=\frac{\sum(X_i-\bar X)(Y_i-\bar Y)}{n-1}$ |
| Straight-line equation | $y=mx+c$ |
| Simple linear regression | $\hat y=\beta_0+\beta_1x$ |
| Residual | $e_i=y_i-\hat y_i$ |
| Sum of Squared Errors | $SSE=\sum(y_i-\hat y_i)^2$ |

---

# 7. Python Practice

## 7.1 Calculate covariance and correlation

```python
import numpy as np

study_hours = np.array([1, 2, 3])
marks = np.array([20, 30, 40])

# Sample covariance matrix
covariance_matrix = np.cov(study_hours, marks)
sample_covariance = covariance_matrix[0, 1]

# Pearson correlation matrix
correlation_matrix = np.corrcoef(study_hours, marks)
pearson_r = correlation_matrix[0, 1]

print("Sample covariance:", sample_covariance)
print("Pearson correlation:", pearson_r)
```

Expected output:

```text
Sample covariance: 10.0
Pearson correlation: 1.0
```

## 7.2 Calculate residuals and SSE

```python
actual = np.array([80, 60, 90])
predicted = np.array([75, 65, 85])

residuals = actual - predicted
squared_errors = residuals ** 2
sse = np.sum(squared_errors)

print("Residuals:", residuals)
print("Squared errors:", squared_errors)
print("SSE:", sse)
```

Expected output:

```text
Residuals: [ 5 -5  5]
Squared errors: [25 25 25]
SSE: 75
```

## 7.3 Fit a simple linear regression model

```python
import numpy as np
from sklearn.linear_model import LinearRegression

# X must be a 2D array for scikit-learn
study_hours = np.array([1, 2, 3]).reshape(-1, 1)
marks = np.array([20, 30, 40])

model = LinearRegression()
model.fit(study_hours, marks)

print("Intercept:", model.intercept_)
print("Slope:", model.coef_[0])

predicted_marks = model.predict(study_hours)
print("Predicted marks:", predicted_marks)
```

For this perfectly linear example, the fitted line is:

$$
\hat y = 10 + 10x
$$

---

## Important note about the source material

The handwritten PDF contains the class material on correlation, covariance, the study-hours/marks example, linear regression, residuals, and squared errors. The 50 MCQs are in the separate assessment DOCX. The question section below is based on that DOCX; it is not content from the handwritten PDF.

---

# 8. Class Assessment — 50 MCQs with Answers and Full Option Explanations

> **Source:** *AI_ML_Class_50_MCQ_Assessment.docx* (50-question assessment, dated 5 December 2026).
>
> **Important exam rule:** This is a multiple-select assessment. **One or more options may be correct** for each question. Do not assume that every question has only one correct answer.
>
> The questions and options below follow the assessment. The answer key and explanations are worked out from Python and statistical principles; the uploaded assessment itself does not include an official answer key.

## Answer key at a glance

| Q | Correct options | Q | Correct options | Q | Correct options | Q | Correct options |
|---:|---|---:|---|---:|---|---:|---|
| 1 | A, C | 14 | A, B, D | 27 | A, B, C | 40 | A, C, D |
| 2 | A, B | 15 | A, B, D | 28 | A | 41 | A |
| 3 | A, B | 16 | A, B, D | 29 | A | 42 | A, B, D |
| 4 | A | 17 | A | 30 | A | 43 | A, B, D |
| 5 | A, C | 18 | A, C, D | 31 | A | 44 | A |
| 6 | A | 19 | A, B | 32 | A, C | 45 | A, C |
| 7 | A, B | 20 | A, B, C | 33 | A, D | 46 | A, B, D |
| 8 | A, B, C | 21 | A, B, D | 34 | A, B, C | 47 | A, B, D |
| 9 | A, C | 22 | A, C | 35 | A, B, C | 48 | A, C |
| 10 | A, C | 23 | A, C, D | 36 | A, B, C | 49 | A, C |
| 11 | A, B | 24 | A, B, D | 37 | A, B, D | 50 | A, B, D |
| 12 | A, B, D | 25 | A, C | 38 | A, B, C | | |
| 13 | A, B | 26 | A, B, C | 39 | A | | |

---

## Section A — Python programming and software foundations (Q1–Q26)

### Q1. Python variables and data types

A model-training pipeline stores the number of rows in `n_rows = 1250`, the learning rate in `lr = 0.015`, and the model name in `model_name = "XGBoost"`. Which statements are correct?

- A. `n_rows` is an integer.
- B. `lr` is a string because it contains a decimal point.
- C. `model_name` is a string.
- D. Python requires you to declare each variable's type before assignment.

**Correct answer: A, C**

**Explanation:** `1250` is an integer (`int`), `0.015` is a floating-point number (`float`), and `"XGBoost"` is a string (`str`). Python is dynamically typed: the type is associated with the value and does not need to be declared before assignment.

- **A — Correct:** `type(n_rows)` returns `int`.
- **B — Incorrect:** A decimal numeric literal is a `float`, not a string. Strings need quotes, such as `"0.015"`.
- **C — Correct:** Text enclosed in quotes is a string.
- **D — Incorrect:** Python does not require declarations such as `int n_rows` before assignment.

### Q2. Type conversion

A dataset column contains values `[1, 2, 3]`. You run `x = float("3.5")` and `y = int(3.9)`. What are the resulting values and types?

- A. `x` is `3.5` of type `float`.
- B. `y` is `3` of type `int`.
- C. `y` is rounded to `4`.
- D. `float("3.5")` causes a `TypeError`.

**Correct answer: A, B**

**Explanation:** `float("3.5")` parses a valid numeric string into the floating-point value `3.5`. `int(3.9)` truncates the fractional part toward zero, giving `3`; it does not round to the nearest integer.

- **A — Correct:** The string `"3.5"` can be converted to the float `3.5`.
- **B — Correct:** `int(3.9)` returns integer `3`.
- **C — Incorrect:** Rounding would require a function such as `round(3.9)`, which returns `4`.
- **D — Incorrect:** This is a valid conversion. A `ValueError` would occur for an invalid numeric string such as `"three"`.

### Q3. Boolean expressions

A binary classifier predicts probabilities in an array. Which expressions evaluate to `True` in Python?

- A. `0.7 > 0.5 and 0.7 < 1`
- B. `not (0.2 >= 0.5)`
- C. `0.4 == 0.5 or 0.4 > 0.5`
- D. `0.8 < 0.5 and 0.8 > 0.1`

**Correct answer: A, B**

**Explanation:** `and` requires both conditions to be true; `or` requires at least one; `not` reverses a Boolean result.

- **A — Correct:** Both `0.7 > 0.5` and `0.7 < 1` are true.
- **B — Correct:** `0.2 >= 0.5` is false, and `not False` is true.
- **C — Incorrect:** Both comparisons are false, so `False or False` is false.
- **D — Incorrect:** The first comparison is false, so the complete `and` expression is false.

### Q4. Ordering conditional rules

A data-cleaning rule should label a record as `'review'` if `missing_count` is positive, `'reject'` if it exceeds 5, and `'accept'` otherwise. Which ordering correctly implements this logic?

- A. Check `missing_count > 5` first, then `missing_count > 0`, then `else`.
- B. Check `missing_count > 0` first, then `missing_count > 5`, then `else`.
- C. Use two independent `if` statements and no `else`.
- D. Check `missing_count == 0` first, then `else`.

**Correct answer: A**

**Explanation:** The more specific / severe condition must be checked first. A value greater than 5 is also greater than 0. If `missing_count > 0` is checked first in an `if/elif` chain, values greater than 5 would be labelled `review` and never reach the `reject` condition.

- **A — Correct:** First reject values above 5; next review positive values up to and including 5; otherwise accept.
- **B — Incorrect:** `missing_count > 0` catches values above 5 first, so the reject branch is unreachable.
- **C — Incorrect:** Independent `if` statements can assign multiple labels or allow later logic to overwrite earlier decisions; the rule needs a mutually exclusive decision chain.
- **D — Incorrect:** It can separate zero from nonzero, but the `else` branch does not distinguish values above 5 from values between 1 and 5.

Correct implementation:

```python
if missing_count > 5:
    label = "reject"
elif missing_count > 0:
    label = "review"
else:
    label = "accept"
```

### Q5. Python `range()`

You want to process only the first 100 records from a dataset using `range()`. Which statements are correct?

- A. `range(100)` produces integers 0 through 99.
- B. `range(1, 100)` produces 1 through 100.
- C. `range(2, 10, 2)` produces 2, 4, 6, 8.
- D. `range(100)` creates a list containing 100 integers immediately.

**Correct answer: A, C**

**Explanation:** The stop value is excluded. The optional third argument is the step. In Python 3, `range` is a range object, not a list.

- **A — Correct:** The sequence starts at 0 and stops before 100.
- **B — Incorrect:** It produces 1 through 99; 100 is excluded.
- **C — Correct:** Starting at 2, stepping by 2, and stopping before 10 gives 2, 4, 6, 8.
- **D — Incorrect:** `range(100)` creates a range object. Use `list(range(100))` to materialize a list.

### Q6. Choosing a loop

A training loop should stop when validation loss falls below 0.01, otherwise continue while the epoch count is below 100. Which loop construct is most appropriate?

- A. `while` loop with a stopping condition.
- B. `if` statement alone.
- C. `for` loop over a fixed list of filenames only.
- D. `break` outside a loop.

**Correct answer: A**

**Explanation:** A `while` loop is suitable when repetition continues while a condition remains true and may stop early when a target is reached.

- **A — Correct:** A `while` loop can check the validation loss and epoch limit on each iteration.
- **B — Incorrect:** An `if` statement makes a decision once; it does not repeat training.
- **C — Incorrect:** A `for` loop can be useful for a known sequence, but iterating over filenames is unrelated to the stated stopping-condition requirement.
- **D — Incorrect:** `break` is used inside a loop. Outside a loop it raises a `SyntaxError`.

### Q7. `continue` vs. `break`

Inside a loop over batches, a batch with no valid rows should be skipped, while a batch with a fatal schema error should stop processing. Which control statements fit these requirements?

- A. `continue` for the empty batch.
- B. `break` for the fatal schema error.
- C. `break` for the empty batch and `continue` for the fatal error.
- D. `return` always means skip only the current iteration.

**Correct answer: A, B**

**Explanation:** `continue` skips the remainder of the current iteration and proceeds to the next one. `break` exits the loop entirely. `return` exits the whole function.

- **A — Correct:** An empty batch can be skipped while processing continues with the next batch.
- **B — Correct:** A fatal schema problem can stop the loop.
- **C — Incorrect:** It reverses the intended behavior.
- **D — Incorrect:** `return` exits the function, not merely the current loop iteration.

### Q8. Function arguments and defaults

Consider `def normalize(x, mean, sd=1): return (x-mean)/sd`. Which calls are valid?

- A. `normalize(5, 2)`
- B. `normalize(x=5, mean=2, sd=3)`
- C. `normalize(5, sd=3, mean=2)`
- D. `normalize(mean=2, 5)`

**Correct answer: A, B, C**

**Explanation:** The function requires `x` and `mean`; `sd` is optional and defaults to 1. Positional arguments must appear before keyword arguments in a call.

- **A — Correct:** `x=5`, `mean=2`, and default `sd=1`.
- **B — Correct:** All three parameters are supplied by keyword.
- **C — Correct:** The first positional argument supplies `x`; the other two are supplied by keyword. Keyword order does not matter.
- **D — Incorrect:** A positional argument (`5`) follows a keyword argument, which is invalid syntax.

### Q9. `return` vs. `print`

A function calculates a metric. Which statement best describes `return` compared with `print`?

- A. `return` sends a value back to the caller so it can be reused.
- B. `print` always returns the displayed value.
- C. A function can return a value and that value can be assigned to a variable.
- D. `return` can only be used in the global scope.

**Correct answer: A, C**

**Explanation:** `return` provides a function result to the calling code. `print` displays information and itself returns `None`.

- **A — Correct:** The caller receives the returned object.
- **B — Incorrect:** `print()` returns `None`, not the displayed value.
- **C — Correct:** Example: `score = calculate_metric()`.
- **D — Incorrect:** `return` is used inside a function, not in global scope.

### Q10. Local and global variables

A function assigns `threshold = 0.5` locally, while a global variable also has the name `threshold`. Which statements are correct?

- A. The local assignment normally creates a local name inside the function.
- B. Reading the global name is always impossible inside a function.
- C. The `global` keyword is needed to rebind the module-level variable from inside the function.
- D. Local variables automatically overwrite global variables with the same name.

**Correct answer: A, C**

**Explanation:** Assigning to a name inside a function makes it local by default, unless declared `global` (or `nonlocal` for an enclosing function scope).

- **A — Correct:** The assignment creates a local binding.
- **B — Incorrect:** A function can read a global variable if no local binding shadows it.
- **C — Correct:** Use `global threshold` if the function must reassign the module-level variable.
- **D — Incorrect:** A local variable does not overwrite the global variable.

### Q11. Lambda expressions

Which lambda expression correctly represents a function that squares a value and can be used as a sorting key for tuples by their second item?

- A. `lambda x: x**2`
- B. `lambda pair: pair[1]`
- C. `lambda: x**2`
- D. `lambda pair: return pair[1]`

**Correct answer: A, B**

**Explanation:** The question describes two useful lambda functions: one that squares a value and one that extracts the second tuple item as a sorting key.

- **A — Correct:** It accepts one value and returns its square.
- **B — Correct:** It accepts a tuple-like item and returns its second element; this can be used as `key=lambda pair: pair[1]`.
- **C — Incorrect:** It has no parameter. It also depends on an external name `x`, which may not exist when called.
- **D — Incorrect:** A lambda body is an expression; `return` is not allowed inside a lambda.

Example:

```python
numbers = [3, 1, 2]
print(list(map(lambda x: x**2, numbers)))

records = [("A", 20), ("B", 10), ("C", 30)]
print(sorted(records, key=lambda pair: pair[1]))
```

### Q12. Decorators

A decorator is used to log function execution time. Which statements about decorators are correct?

- A. A decorator typically accepts a function and returns a wrapped function.
- B. `@timer` above a function is syntactic shorthand for rebinding that function through `timer`.
- C. Decorators can never accept arguments.
- D. A wrapper often uses `*args` and `**kwargs` to pass through different call signatures.

**Correct answer: A, B, D**

**Explanation:** A decorator modifies or extends a callable's behavior, commonly by returning a wrapper function.

- **A — Correct:** This is the common decorator pattern.
- **B — Correct:** `@timer` is broadly equivalent to `function = timer(function)`.
- **C — Incorrect:** Decorators can be parameterized; a decorator factory can accept configuration arguments.
- **D — Correct:** `*args` and `**kwargs` allow the wrapper to forward positional and keyword arguments to the original function.

### Q13. `*args` and `**kwargs`

A prediction function should accept any number of positional feature values and optional named settings. Which statements are correct?

- A. `*args` collects extra positional arguments into a tuple.
- B. `**kwargs` collects extra keyword arguments into a dictionary.
- C. `*args` collects keyword arguments into a dictionary.
- D. `**kwargs` must always be the first parameter.

**Correct answer: A, B**

**Explanation:** These are two different mechanisms for collecting variable numbers of arguments.

- **A — Correct:** `args` is a tuple of extra positional arguments.
- **B — Correct:** `kwargs` is a dictionary of extra keyword arguments.
- **C — Incorrect:** Keyword arguments are collected by `**kwargs`, not `*args`.
- **D — Incorrect:** `**kwargs` is normally placed after other parameters and after `*args` if both are used.

### Q14. Lists, tuples, and data structures

A dataset is represented as `records = [["A", 10], ["B", 20]]`. Which statements are correct?

- A. `records[0][1]` is `10`.
- B. Lists are mutable.
- C. Tuples can be modified in place in the same way as lists.
- D. A dictionary is useful for mapping a feature name to its value.

**Correct answer: A, B, D**

**Explanation:** `records[0]` is `["A", 10]`; index 1 of that inner list is `10`. Lists are mutable; tuples are immutable; dictionaries store key-value mappings.

- **A — Correct:** Nested indexing selects the first inner list, then its second item.
- **B — Correct:** List elements can be changed, appended, or removed.
- **C — Incorrect:** Tuples cannot be modified in place.
- **D — Correct:** For example, `{"age": 30, "income": 50000}` maps feature names to values.

### Q15. Dictionary operations

A pipeline uses `d = {"age": 30, "income": 50000}`. Which operations are valid?

- A. `d["age"]`
- B. `d.get("city", "unknown")`
- C. `d[0]` retrieves the first inserted value by position.
- D. `d["age"] = 31`

**Correct answer: A, B, D**

**Explanation:** Dictionaries are accessed by keys, not by positional indexes.

- **A — Correct:** Returns the value associated with key `"age"`, namely `30`.
- **B — Correct:** Returns the default `"unknown"` because `"city"` is not present.
- **C — Incorrect:** `d[0]` looks for the key `0`; it does not retrieve the first inserted value by position.
- **D — Correct:** It updates the value for `"age"` to `31`.

### Q16. Exception handling

A data ingestion function opens a file and may encounter malformed content. Which statements about exception handling are correct?

- A. `finally` runs whether an exception occurred or not, in ordinary control flow.
- B. A specific exception such as `ValueError` is usually preferable to catching every exception blindly.
- C. `except` must always be followed by `finally`.
- D. `finally` is commonly used for cleanup.

**Correct answer: A, B, D**

**Explanation:** `try`, `except`, and `finally` support controlled error handling and cleanup.

- **A — Correct:** A `finally` block normally runs whether the `try` block succeeds or raises an exception.
- **B — Correct:** Catching expected exceptions makes errors easier to understand and avoids hiding unrelated bugs.
- **C — Incorrect:** `finally` is optional. A `try` statement can use `except` without `finally`.
- **D — Correct:** It is commonly used to close resources or perform cleanup. Context managers (`with`) are often even better for files.

### Q17. JSON loading

A JSON file contains `{"model": "rf", "depth": 5}`. After `json.load(file)`, what is normally returned?

- A. A Python dictionary
- B. A Python tuple
- C. A Python string containing the raw JSON text in all cases
- D. A NumPy array

**Correct answer: A**

**Explanation:** A JSON object is decoded into a Python dictionary.

- **A — Correct:** The keys `"model"` and `"depth"` map to `"rf"` and `5`.
- **B — Incorrect:** JSON objects do not normally decode into tuples.
- **C — Incorrect:** `json.load()` parses the JSON; `json.loads()` also parses a string. It does not simply return the raw text.
- **D — Incorrect:** A JSON object is not automatically converted into a NumPy array.

### Q18. CSV files

You are reading a CSV file of model predictions. Which statements are correct?

- A. Python's `csv.DictReader` can expose each row as a dictionary keyed by column names.
- B. CSV files inherently preserve Python integer and float types without parsing.
- C. A CSV reader commonly returns field values as strings, so conversion may be needed.
- D. A comma inside a quoted field can be handled by a CSV-aware parser.

**Correct answer: A, C, D**

**Explanation:** CSV is a text format. It does not inherently store Python types.

- **A — Correct:** `DictReader` uses the header row as dictionary keys.
- **B — Incorrect:** Values are text fields in the file; code generally parses them into numbers or other types.
- **C — Correct:** The standard `csv` module normally returns strings for fields.
- **D — Correct:** A CSV parser understands quoting rules, including commas inside quoted fields.

### Q19. Formatting numbers

Which f-string formats a metric to three digits after the decimal point?

- A. `f"AUC: {auc:.3f}"`
- B. `"AUC: %.3f" % auc`
- C. `f"AUC: {auc:3}"`
- D. `f"AUC: {auc:.3}"`

**Correct answer: A, B**

**Explanation:** `.3f` means fixed-point formatting with three digits after the decimal point. The older `%` formatting syntax can do the same.

- **A — Correct:** F-string format specification `.3f` gives three decimal places.
- **B — Correct:** `%.3f` is valid old-style string formatting and also gives three decimal places.
- **C — Incorrect:** `3` specifies a minimum field width, not three decimal places.
- **D — Incorrect:** `.3` without `f` uses general formatting with precision 3 significant digits, not necessarily three digits after the decimal point.

### Q20. Classes and objects

In an ML application, which statements about classes and objects are correct?

- A. A class defines a blueprint for creating objects.
- B. An object is an instance of a class.
- C. `__init__` is commonly used to initialize instance attributes.
- D. Every class must inherit explicitly from a user-defined parent class.

**Correct answer: A, B, C**

**Explanation:** Classes define structure and behavior; objects are instances created from classes.

- **A — Correct:** A class defines attributes and methods for its instances.
- **B — Correct:** An object is an instance of a class.
- **C — Correct:** `__init__` commonly initializes an object's attributes after it is created.
- **D — Incorrect:** A class can be defined without explicitly inheriting from a user-defined parent class.

### Q21. Inheritance

A `RandomForestModel` class inherits from `BaseModel`. Which statements are generally correct?

- A. The child class can reuse accessible methods from the parent.
- B. The child class may override an inherited method.
- C. Inheritance means the child object can never define its own attributes.
- D. `super()` can be used to call parent-class behavior.

**Correct answer: A, B, D**

**Explanation:** Inheritance allows a subclass to reuse and customize parent-class behavior.

- **A — Correct:** Accessible inherited methods can be used by the child class.
- **B — Correct:** A child class can define a method with the same name to override inherited behavior.
- **C — Incorrect:** Child instances can have their own attributes.
- **D — Correct:** `super()` provides a way to call methods from the parent class according to Python's method resolution order.

### Q22. Regular expressions

Which regular expression pattern matches a string containing exactly 5 digits?

- A. `r"\d{5}"` with `fullmatch`
- B. `r"\d+"` with `fullmatch`
- C. `r"[0-9]{5}"` with `fullmatch`
- D. `r"\d{5}"` with `search` always guarantees the whole string is five digits.

**Correct answer: A, C**

**Explanation:** `fullmatch` requires the entire string to match the pattern. `\d` matches a digit; `{5}` means exactly five repetitions.

- **A — Correct:** The entire input must contain exactly five digits.
- **B — Incorrect:** `\d+` matches one or more digits, so it allows lengths other than five.
- **C — Correct:** `[0-9]{5}` also matches exactly five ASCII digits with `fullmatch`.
- **D — Incorrect:** `search` finds a matching substring anywhere in the input; other characters may exist before or after it.

### Q23. Assertions

An assertion is added to ensure a probability threshold lies between 0 and 1. Which statements are correct?

- A. `assert 0 <= threshold <= 1` checks the condition.
- B. An assertion is a substitute for handling expected user-input errors in production.
- C. If the condition is false, Python raises `AssertionError`.
- D. Assertions can help catch violated assumptions during development and testing.

**Correct answer: A, C, D**

**Explanation:** Assertions check assumptions and raise `AssertionError` when the condition is false. They are not a replacement for robust validation of external input.

- **A — Correct:** This chained comparison checks that the threshold is within the inclusive interval [0, 1].
- **B — Incorrect:** Production input validation should use explicit checks and appropriate exceptions. Assertions can be disabled with optimized Python execution.
- **C — Correct:** A failed assertion raises `AssertionError`.
- **D — Correct:** Assertions help reveal programming mistakes and violated internal assumptions during development and testing.

### Q24. pytest

Which statements describe good basic `pytest` practice?

- A. Test functions commonly start with `test_`.
- B. `assert actual == expected` is a common way to check results.
- C. pytest automatically knows every expected business outcome without assertions.
- D. Tests should cover normal cases and edge cases.

**Correct answer: A, B, D**

**Explanation:** pytest discovers tests by naming conventions and evaluates assertions.

- **A — Correct:** Test functions commonly use the `test_` prefix.
- **B — Correct:** Python `assert` statements are a standard way to verify expected results.
- **C — Incorrect:** The developer must define the expected behavior; pytest cannot infer business requirements automatically.
- **D — Correct:** Normal cases verify expected behavior, while edge cases test boundaries and unusual inputs.

### Q25. Standard deviation vs. variance

Why is standard deviation often easier to interpret than variance when describing a feature?

- A. It is expressed in the original unit of the feature.
- B. It is always between 0 and 1.
- C. It is the square root of variance.
- D. It is unaffected by outliers.

**Correct answer: A, C**

**Explanation:** Variance is expressed in squared units, while standard deviation is expressed in the same unit as the original feature.

- **A — Correct:** If height is measured in centimeters, standard deviation is also in centimeters.
- **B — Incorrect:** Standard deviation can be any non-negative value; it is not restricted to 0–1.
- **C — Correct:** Standard deviation is the square root of variance.
- **D — Incorrect:** Standard deviation is sensitive to outliers because it is based on squared deviations from the mean.

### Q26. Probability distributions

Which distribution-to-use-case matches are reasonable?

- A. Binomial: number of successes in a fixed number of independent trials with constant success probability.
- B. Poisson: event counts in a fixed interval under a suitable constant-rate model.
- C. Normal: a continuous, symmetric bell-shaped model.
- D. Binomial: waiting time until the next event in a continuous-time process.

**Correct answer: A, B, C**

**Explanation:** Binomial models counts of successes in a fixed number of Bernoulli trials; Poisson models counts of events in an interval under suitable assumptions; Normal is a continuous symmetric distribution.

- **A — Correct:** This is the standard binomial setting.
- **B — Correct:** The Poisson distribution models event counts in a fixed interval when its assumptions are reasonable.
- **C — Correct:** The normal distribution is continuous and symmetric, with a bell-shaped density.
- **D — Incorrect:** Waiting time until the next event in a Poisson process is modeled by an exponential distribution, not a binomial distribution.

---

## Section B — Statistics, inference and ML reasoning (Q27–Q50)

### Q27. PDF vs. CDF

Which statements correctly distinguish a PDF from a CDF for a continuous random variable?

- A. A PDF's height at a point is not itself the probability of that exact point.
- B. The area under a PDF over an interval gives the probability in that interval.
- C. The CDF gives P(X ≤ x).
- D. A CDF must decrease as x increases.

**Correct answer: A, B, C**

**Explanation:** For a continuous variable, probability is area under the probability density function (PDF). The cumulative distribution function (CDF) accumulates probability up to a value and is non-decreasing.

- **A — Correct:** For a continuous variable, the probability at one exact point is 0; PDF height is density, not point probability.
- **B — Correct:** Integrating the PDF over an interval gives the probability that the variable lies in that interval.
- **C — Correct:** By definition, `F(x) = P(X ≤ x)`.
- **D — Incorrect:** A CDF is non-decreasing; it can stay flat or increase, but it cannot decrease.

### Q28. Z-score

A feature value is 86, with population mean 70 and population standard deviation 8. What is its z-score, and what does it indicate?

- A. 2; two standard deviations above the mean.
- B. -2; two standard deviations below the mean.
- C. 16; sixteen standard deviations above the mean.
- D. 0.5; half a standard deviation above the mean.

**Correct answer: A**

**Explanation:**

$$
z = \frac{x-\mu}{\sigma} = \frac{86-70}{8} = \frac{16}{8}=2
$$

- **A — Correct:** The value is 2 standard deviations above the population mean.
- **B — Incorrect:** The difference is positive, not negative.
- **C — Incorrect:** 16 is the raw difference from the mean, not the standardized z-score.
- **D — Incorrect:** The standardized difference is 2, not 0.5.

### Q29. Choosing a one-sample test

A team tests whether the mean inference latency differs from 100 ms. The population standard deviation is known and the sample is sufficiently suitable for a z procedure. Which test framing is appropriate?

- A. Two-sided one-sample z-test
- B. Chi-square goodness-of-fit test
- C. Paired t-test regardless of the data
- D. One-sided test that the mean is greater than 100 ms, even though the question says differs

**Correct answer: A**

**Explanation:** The question compares one sample mean with a reference mean, the population standard deviation is known, and "differs" means either higher or lower.

- **A — Correct:** A two-sided one-sample z-test matches the question and stated assumptions.
- **B — Incorrect:** A chi-square goodness-of-fit test compares categorical counts with expected counts.
- **C — Incorrect:** A paired t-test requires paired measurements and is not appropriate regardless of data.
- **D — Incorrect:** "Differs" is two-sided. A greater-than alternative would only be appropriate if the research question specifically predicted an increase.

### Q30. Comparing two independent means

A researcher compares average model scores for two independent groups, population standard deviations are unknown, and data assumptions are reasonably met. Which is a suitable starting point?

- A. Independent two-sample t-test
- B. Chi-square test of independence
- C. One-sample z-test with known population SD
- D. Pearson correlation only

**Correct answer: A**

**Explanation:** The outcome is numerical, there are two independent groups, and population standard deviations are unknown.

- **A — Correct:** An independent two-sample t-test compares the means of two independent groups. Welch's version is useful when equal variances should not be assumed.
- **B — Incorrect:** Chi-square tests are used for categorical counts, not a comparison of numerical means.
- **C — Incorrect:** This is not a one-sample problem, and the population standard deviation is not known.
- **D — Incorrect:** Correlation measures association between variables; it is not the standard test for comparing two independent group means.

### Q31. Association between predicted and actual classes

A team checks whether predicted class (A/B/C) is associated with actual class (A/B/C) using a contingency table. Which test is commonly appropriate?

- A. Chi-square test of independence
- B. One-sample t-test
- C. Paired z-test
- D. Linear regression slope test only

**Correct answer: A**

**Explanation:** Both variables are categorical, and the data are arranged as counts in a contingency table.

- **A — Correct:** The chi-square test of independence assesses whether the two categorical variables are associated.
- **B — Incorrect:** A one-sample t-test compares a numerical sample mean with a reference mean.
- **C — Incorrect:** "Paired z-test" is not the standard test for this categorical contingency-table question.
- **D — Incorrect:** A linear regression slope test is not the usual method for testing association between two categorical class labels.

### Q32. Interpreting a p-value

A p-value of 0.03 is reported for a test at significance level 0.05. Which interpretations are correct?

- A. If the null hypothesis and model assumptions were true, results at least this extreme would have probability 0.03.
- B. There is a 97% probability that the alternative hypothesis is true.
- C. Under the stated decision rule, the result is statistically significant.
- D. The effect must be practically important.

**Correct answer: A, C**

**Explanation:** Since 0.03 is below 0.05, the result is statistically significant at the 5% level. The p-value is calculated under the null hypothesis; it is not the probability that a hypothesis is true.

- **A — Correct:** This is the standard conditional interpretation of a p-value, assuming the null model and test assumptions.
- **B — Incorrect:** A p-value does not give the probability that the alternative hypothesis is true.
- **C — Correct:** `0.03 < 0.05`, so the null hypothesis is rejected under this decision rule.
- **D — Incorrect:** Statistical significance does not guarantee a large or practically important effect.

### Q33. Confidence interval

A 95% confidence interval for a population mean is [12, 18]. Which interpretation is most defensible in the frequentist framework?

- A. The procedure used to construct such intervals captures the true parameter in about 95% of repeated samples.
- B. There is exactly a 95% probability that this fixed parameter lies in this already-computed interval.
- C. Values outside the interval are impossible.
- D. The interval communicates estimation uncertainty.

**Correct answer: A, D**

**Explanation:** In frequentist statistics, the population parameter is fixed and the interval is random before sampling. The 95% refers to the long-run coverage of the procedure.

- **A — Correct:** Over many repeated samples, about 95% of intervals constructed by this method would contain the true parameter, under the assumptions.
- **B — Incorrect:** This is not the standard frequentist interpretation of a particular computed interval. A Bayesian credible interval has a different probability interpretation.
- **C — Incorrect:** Values outside the interval are not impossible; they are simply outside this interval estimate.
- **D — Correct:** The interval shows a range of parameter values compatible with the data and method, conveying uncertainty.

### Q34. Multiple hypothesis testing

A team runs 100 independent hypothesis tests, each at α = 0.05, when all null hypotheses are true. Which statements are correct?

- A. The expected number of false positives is 5.
- B. The probability of at least one false positive is generally greater than 5% under independence.
- C. Bonferroni controls family-wise error by testing each at α/100.
- D. Multiple-testing correction is never needed for model feature screening.

**Correct answer: A, B, C**

**Explanation:** When all null hypotheses are true, each test has a 5% Type I error probability. With 100 independent tests, the expected false-positive count is 100 × 0.05 = 5.

- **A — Correct:** Expected number = `100 × 0.05 = 5`.
- **B — Correct:** Probability of at least one false positive is `1 - (1 - 0.05)^100`, which is much greater than 5%.
- **C — Correct:** Bonferroni uses per-test alpha `0.05/100 = 0.0005` to control family-wise error at no more than 0.05.
- **D — Incorrect:** Feature screening may involve many tests and can generate false discoveries; correction or other validation strategies may be important.

### Q35. Bayesian inference

In Bayesian inference, which statements are correct?

- A. Posterior is proportional to likelihood multiplied by prior.
- B. A prior represents information or beliefs before observing the current data.
- C. Bayesian updating combines prior information with observed evidence.
- D. The posterior must always equal the maximum-likelihood estimate.

**Correct answer: A, B, C**

**Explanation:** Bayes' theorem updates prior information using the likelihood of observed data.

- **A — Correct:** `Posterior ∝ Likelihood × Prior`; normalization makes the posterior probabilities sum or integrate to 1.
- **B — Correct:** The prior represents information or beliefs before considering the current data.
- **C — Correct:** Bayesian updating combines the prior and the evidence through the likelihood.
- **D — Incorrect:** A posterior distribution is not generally equal to a maximum-likelihood point estimate. A posterior mode may coincide with an MLE only in particular cases, such as a suitable flat prior.

### Q36. Association and causation

A company introduces a new recommendation system and observes that users exposed to it spend more. Why does this alone not prove the system caused the increase?

- A. Exposed users may differ systematically from unexposed users.
- B. Confounding variables may influence both exposure and spending.
- C. Correlation or association alone does not establish causation.
- D. A larger sample automatically removes all confounding.

**Correct answer: A, B, C**

**Explanation:** Users who receive the new system may differ in ways that also affect spending. A larger sample can reduce random uncertainty but does not automatically remove systematic bias or confounding.

- **A — Correct:** The exposed and unexposed groups may differ before the recommendation system is introduced.
- **B — Correct:** Variables such as customer activity or purchasing history may affect both exposure and spending.
- **C — Correct:** An observed association is not enough to establish a causal effect.
- **D — Incorrect:** Increasing sample size does not automatically balance groups or eliminate confounding.

### Q37. Simpson's paradox

Simpson's paradox occurs when:

- A. A trend appears in separate groups but reverses or changes after groups are combined.
- B. Aggregated data can tell a different story from subgroup data due to group composition.
- C. Every subgroup must have identical sample sizes.
- D. It can arise when a third variable is related to both group membership and outcome.

**Correct answer: A, B, D**

**Explanation:** Different group sizes or different distributions of a third variable can cause an aggregate pattern to differ from subgroup patterns.

- **A — Correct:** This describes the central feature of Simpson's paradox.
- **B — Correct:** The composition of the groups can change the aggregate comparison.
- **C — Incorrect:** Equal subgroup sizes are not required. Unequal sizes can contribute to the paradox.
- **D — Correct:** A third variable associated with group membership and outcome can help explain the reversal.

### Q38. Statistical power

A study is designed to detect a small improvement in model accuracy. Which changes generally increase statistical power, all else equal?

- A. Increase sample size.
- B. Increase the true effect size.
- C. Reduce measurement noise / variability.
- D. Make the significance threshold more stringent.

**Correct answer: A, B, C**

**Explanation:** Power is the probability of rejecting a false null hypothesis under a specified alternative. More information, a larger effect, or less noise generally makes an effect easier to detect.

- **A — Correct:** Larger samples generally reduce standard errors and increase power.
- **B — Correct:** A larger true effect is easier to distinguish from random variation.
- **C — Correct:** Lower variability makes the signal easier to detect.
- **D — Incorrect:** A more stringent alpha makes rejection harder and generally reduces power, all else equal.

### Q39. Definition of statistical power

Which statement best describes statistical power?

- A. Probability of rejecting a false null hypothesis under a specified alternative.
- B. Probability that the null hypothesis is true.
- C. Always equal to the p-value.
- D. Probability of a Type I error.

**Correct answer: A**

**Explanation:** Power is $1 - \beta$, where $\beta$ is the probability of a Type II error for a specified alternative.

- **A — Correct:** It is the probability that the test detects an effect when the null hypothesis is false in the specified way.
- **B — Incorrect:** A frequentist test does not assign this probability to the null hypothesis being true.
- **C — Incorrect:** Power is a design property under an alternative; the p-value is calculated from observed data.
- **D — Incorrect:** Type I error probability is alpha, not power.

### Q40. Pearson correlation near zero

A feature and target have a Pearson correlation near zero. Which statements are correct?

- A. There may still be a nonlinear relationship.
- B. The variables must be independent.
- C. Pearson correlation measures linear association.
- D. Outliers can substantially affect Pearson correlation.

**Correct answer: A, C, D**

**Explanation:** Pearson correlation measures linear association. A value near zero does not rule out nonlinear dependence, and outliers can strongly influence the statistic.

- **A — Correct:** For example, a symmetric U-shaped relationship can have Pearson correlation near zero.
- **B — Incorrect:** Zero correlation does not generally imply independence. It does imply independence in some special settings, such as jointly normal variables.
- **C — Correct:** Pearson's coefficient measures the strength and direction of linear association.
- **D — Correct:** Pearson correlation is sensitive to extreme observations.

### Q41. Spearman correlation

A feature is monotonically related to a target but the relationship is nonlinear and includes outliers. Which correlation measure may be more appropriate as a first check?

- A. Spearman rank correlation
- B. Pearson correlation only
- C. Covariance only
- D. R-squared from an unrelated model

**Correct answer: A**

**Explanation:** Spearman correlation works on ranks and measures monotonic association. It can be less sensitive to outliers than Pearson correlation, although it is not immune to all outlier effects.

- **A — Correct:** It is a useful first measure for monotonic, potentially nonlinear relationships.
- **B — Incorrect:** Pearson focuses on linear association and can be strongly affected by outliers.
- **C — Incorrect:** Covariance is scale-dependent and does not provide the same standardized rank-based measure.
- **D — Incorrect:** An unrelated model's R-squared does not measure the association between the two variables in question.

### Q42. Covariance

Which statements about covariance are correct?

- A. Positive covariance indicates that variables tend to move together relative to their means.
- B. Covariance is scale-dependent.
- C. Covariance is always bounded between -1 and +1.
- D. Correlation is standardized covariance.

**Correct answer: A, B, D**

**Explanation:** Covariance describes the direction of joint variation, but its magnitude depends on the units and scales of the variables. Correlation standardizes covariance.

- **A — Correct:** Positive covariance means values above their respective means tend to occur together, as do values below their means.
- **B — Correct:** Changing units (for example, meters to centimeters) changes covariance.
- **C — Incorrect:** Covariance is not bounded between -1 and +1.
- **D — Correct:** Pearson correlation is covariance divided by the product of the standard deviations.

### Q43. Simple linear regression

In simple linear regression predicting house price from area, which statements are correct?

- A. The slope estimates the expected change in predicted price for a one-unit increase in area.
- B. The intercept is the predicted outcome when area is zero.
- C. A high R-squared proves the predictor causes the outcome.
- D. Residuals are observed outcomes minus fitted outcomes.

**Correct answer: A, B, D**

**Explanation:** In simple linear regression, the fitted line is often written as `ŷ = β₀ + β₁x`. The slope describes the fitted change per unit of x, the intercept is the fitted value at x = 0, and residuals are actual minus predicted values.

- **A — Correct:** $\beta_1$ is the estimated change in predicted price for one additional unit of area.
- **B — Correct:** $\beta_0$ is the model's predicted price when area equals zero, although this may not be meaningful if zero area is outside the data range.
- **C — Incorrect:** High R-squared describes explained variation in the fitted data; it does not prove causation.
- **D — Correct:** Residual $e_i = y_i - \hat y_i$.

### Q44. Identifying a confounder

A model estimates the effect of exercise on health, but age affects both exercise habits and health outcomes. Age is a likely:

- A. Confounder
- B. Target label
- C. Random seed
- D. Residual

**Correct answer: A**

**Explanation:** Age is associated with both the exposure (exercise habits) and the outcome (health), so it may confound the observed relationship.

- **A — Correct:** Age is a potential confounding variable.
- **B — Incorrect:** The target label is the outcome being predicted or explained, such as a health measure.
- **C — Incorrect:** A random seed controls pseudo-random number generation; it is unrelated to this causal role.
- **D — Incorrect:** A residual is the difference between an observed outcome and a model's fitted outcome.

### Q45. Interaction terms in regression

A regression model includes `hours_studied`, `course_type`, and their product term. What does the interaction term allow the model to represent?

- A. The effect of study hours can differ by course type.
- B. Course type must be a confounder.
- C. The slope for hours studied can vary across course types.
- D. It automatically proves a causal mechanism.

**Correct answer: A, C**

**Explanation:** An interaction allows the relationship between one predictor and the outcome to depend on another predictor.

- **A — Correct:** The association between study hours and the outcome may be different for different course types.
- **B — Incorrect:** Including an interaction does not establish that course type is a confounder.
- **C — Correct:** With a suitable coding of course type, the interaction changes the slope for study hours across course categories.
- **D — Incorrect:** A statistical interaction does not automatically prove a causal mechanism.

### Q46. Overfitting

A model has excellent training performance but much worse validation performance. Which Python or ML workflow practices could help investigate or reduce the issue?

- A. Use a held-out validation set or cross-validation appropriately.
- B. Check for data leakage.
- C. Increase model complexity without evaluation.
- D. Consider regularization or simpler models.

**Correct answer: A, B, D**

**Explanation:** A large gap between training and validation performance can indicate overfitting, leakage, or a mismatch between training and validation data.

- **A — Correct:** Validation or cross-validation helps estimate generalization performance and compare model choices.
- **B — Correct:** Leakage can make training or validation results misleading; checking for it is important.
- **C — Incorrect:** Increasing complexity without evaluation can make overfitting worse.
- **D — Correct:** Regularization and simpler models can reduce variance and improve generalization.

### Q47. Predicted probabilities and thresholds

A fraud model's predicted probability is 0.82. Which statements are correct?

- A. It is a model-estimated probability or score, not a guarantee that the case is fraud.
- B. A classification decision depends on the chosen threshold and business costs.
- C. The threshold must always be 0.50 in every application.
- D. Precision and recall may trade off as the threshold changes.

**Correct answer: A, B, D**

**Explanation:** A predicted probability is an estimate. A classification threshold turns that score into a decision, and the threshold should reflect the use case and costs of errors.

- **A — Correct:** A score of 0.82 does not guarantee the case is fraud.
- **B — Correct:** False positives and false negatives can have different costs, so the threshold should reflect those costs.
- **C — Incorrect:** 0.50 is not mandatory. Applications may use higher or lower thresholds.
- **D — Correct:** Changing the threshold often changes precision and recall in opposite directions.

### Q48. Repeated use of the test set

A data scientist evaluates a model on a test set repeatedly while tuning hyperparameters. What is the main risk?

- A. The test set information leaks into model selection, making the final estimate optimistic.
- B. The test set becomes a training set automatically in Python.
- C. Repeated test-set use can undermine its role as an unbiased final evaluation.
- D. The model's Python data type changes.

**Correct answer: A, C**

**Explanation:** A test set should be reserved for final evaluation. Repeatedly choosing models based on test performance indirectly uses the test data during model selection.

- **A — Correct:** Repeated tuning against the test set can cause selection bias and an overly optimistic final estimate.
- **B — Incorrect:** Python does not automatically turn a test set into training data; the problem is how the scientist uses its feedback.
- **C — Correct:** The test set no longer provides a clean, independent final evaluation after repeated model selection.
- **D — Incorrect:** Evaluating on a test set does not automatically change Python data types.

### Q49. Parsing numeric data

A pipeline receives a numeric column as strings such as `"12.5"`, `"8.0"`, and `"missing"`. Which approach is most robust?

- A. Convert valid numeric strings explicitly and handle invalid/missing values deliberately.
- B. Assume Python will infer and convert all strings during arithmetic.
- C. Use exception handling or a parsing strategy to manage invalid values.
- D. Silently replace every invalid value with zero without considering its meaning.

**Correct answer: A, C**

**Explanation:** Numeric text should be parsed explicitly. Invalid tokens such as `"missing"` require a deliberate policy, such as marking them missing, reporting an error, or applying a justified imputation strategy.

- **A — Correct:** Explicit conversion and deliberate missing-value handling make the pipeline reliable.
- **B — Incorrect:** Python does not automatically convert arbitrary strings to numbers during arithmetic; operations may raise `TypeError`.
- **C — Correct:** A parsing function or exception handling can identify and manage invalid values.
- **D — Incorrect:** Replacing all invalid values with zero without justification can introduce bias and distort the data.

### Q50. Decorators and function metadata

A function `def predict_one(x, threshold=0.5): ...` is wrapped by a logging decorator. Which implementation choices are sound?

- A. The wrapper can accept `*args, **kwargs` and forward them to the original function.
- B. `functools.wraps` helps preserve metadata such as the original function name.
- C. The decorator must change the function's return value to a string.
- D. The decorator can log inputs, execution, or outputs while preserving behavior.

**Correct answer: A, B, D**

**Explanation:** A well-designed logging decorator should accept the same calls as the wrapped function and normally preserve its return value.

- **A — Correct:** `*args` and `**kwargs` let the wrapper forward positional and keyword arguments.
- **B — Correct:** `@functools.wraps(func)` copies useful metadata and sets `__wrapped__`.
- **C — Incorrect:** A logging decorator does not need to change the return type; it should normally return the original result.
- **D — Correct:** It can log arguments, start/end time, execution duration, or output while retaining the wrapped function's behavior.

Example:

```python
from functools import wraps
from time import perf_counter

def log_execution(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = perf_counter()
        result = func(*args, **kwargs)
        elapsed = perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f} seconds")
        return result
    return wrapper

@log_execution
def predict_one(x, threshold=0.5):
    return x >= threshold

print(predict_one(0.82))
```

---

## 8.1 Important lessons from the assessment

1. **Read the instruction carefully:** Multiple options may be correct. Evaluate A, B, C, and D independently.
2. **Python syntax matters:** `range()` excludes its stop value; `int()` truncates; `return` exits a function; `continue` skips one iteration; `break` exits a loop.
3. **Choose statistical tests from the research design:** One mean vs. a reference, two independent means, paired measurements, and categorical associations require different methods.
4. **Do not misinterpret p-values:** A p-value is not the probability that the null hypothesis is true.
5. **Statistical significance is not practical importance:** Check effect size and context.
6. **Association is not causation:** Confounding and selection effects can explain observed differences.
7. **Correlation is not independence:** Zero Pearson correlation does not rule out a nonlinear relationship.
8. **Protect the test set:** Repeated tuning on test results compromises the final evaluation.
9. **Validate input data:** Parse numeric strings deliberately and handle missing or invalid values explicitly.
10. **Explain every decision:** In an ML workflow, understanding why an option is wrong is as important as remembering the correct option.
