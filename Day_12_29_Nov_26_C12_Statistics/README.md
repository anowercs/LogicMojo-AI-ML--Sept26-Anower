# Statistics for AI/ML — Chi-Square Tests, ANOVA, Bayes' Theorem, Causal Inference & Simpson's Paradox

> **Class notes:** 29 November 2026  
> **Source:** Handwritten one-page theory notes supplied for this class  
> **Goal:** Understand how to choose statistical methods for categorical data, compare group means, update probabilities using evidence, and reason carefully about cause-and-effect.

---

## Table of Contents

1. [Choosing a Statistical Test from the Data Type](#1-choosing-a-statistical-test-from-the-data-type)
2. [Chi-Square Tests](#2-chi-square-tests)
   - [Chi-Square Test of Independence](#21-chi-square-test-of-independence)
   - [Chi-Square Goodness-of-Fit Test](#22-chi-square-goodness-of-fit-test)
3. [ANOVA — Analysis of Variance](#3-anova--analysis-of-variance)
4. [Bayes' Theorem](#4-bayes-theorem)
5. [Causal Inference](#5-causal-inference)
6. [Simpson's Paradox](#6-simpsons-paradox)
7. [Quick Statistical Test Selection Table](#7-quick-statistical-test-selection-table)
8. [Important Formulas and Symbols](#8-important-formulas-and-symbols)
9. [Python Practice](#9-python-practice)
10. [Practice Questions](#10-practice-questions)

---

# 1. Choosing a Statistical Test from the Data Type

Before choosing a statistical test, ask:

1. What kind of data do I have?
2. Am I comparing numerical values or categories?
3. How many groups are involved?
4. Are the groups independent, or are the same people measured more than once?
5. Am I comparing groups, checking an association, or investigating a cause-and-effect relationship?

A useful first distinction is:

- **Continuous / numerical data:** values such as height, salary, temperature, delivery time, or exam score.
- **Categorical data:** labels or groups such as mobile/desktop, purchased/not purchased, beginner/advanced, or product A/B/C.

The handwritten class diagram gives this general direction:

```text
What is your data type?
|
|-- Continuous / numerical
|   |-- 1–2 groups: t-tests
|   |-- 3 or more groups: ANOVA
|   |-- Relationship / prediction: correlation or regression
|
|-- Categorical
    |-- 2 × 2 table: Chi-square test or Fisher's exact test
    |-- R × C table: Chi-square test
```

This is a starting guide. The final choice also depends on the research question and test assumptions.

---

# 2. Chi-Square Tests

The **chi-square ($\chi^2$) test** is used with categorical data. It compares observed counts with counts that would be expected under a specified assumption.

There are two important tests in the class notes:

1. Chi-square test of independence.
2. Chi-square goodness-of-fit test.

## 2.1 Chi-Square Test of Independence

### What is it?

The **chi-square test of independence** checks whether two categorical variables are associated with each other.

In other words, it asks:

> Is the distribution of one categorical variable different depending on the category of another variable?

### Example from the class notes: device type and purchase decision

Suppose we want to investigate whether a customer's purchase decision is associated with the device they use.

The two categorical variables are:

- Device: Mobile or Desktop.
- Purchase decision: Purchased or Not purchased.

The observed frequency table is:

| Device | Purchased | Not purchased | Row total |
|---|---:|---:|---:|
| Mobile | 120 | 280 | 400 |
| Desktop | 180 | 220 | 400 |
| **Column total** | **300** | **500** | **800** |

These are **observed counts**. They tell us what actually happened in the sample.

### Step 1: State the hypotheses

Null hypothesis:

$$
H_0: \text{Device type and purchase decision are independent}
$$

Alternative hypothesis:

$$
H_1: \text{Device type and purchase decision are associated}
$$

- If we fail to reject $H_0$, the sample does not provide sufficient evidence of an association.
- If we reject $H_0$, we have evidence that the two categorical variables are associated.

**Important:** An association does not prove that device type causes a purchase.

### Step 2: Calculate expected frequencies

The expected frequency is the count we would expect in a cell if the two variables were independent.

Formula:

$$
E = \frac{\text{Row total} \times \text{Column total}}{\text{Grand total}}
$$

For Mobile + Purchased:

$$
E = \frac{400 \times 300}{800} = 150
$$

So, if device type and purchase decision were independent, we would expect 150 mobile purchases.

Calculate the other expected counts in the same way:

| Device | Purchased (expected) | Not purchased (expected) |
|---|---:|---:|
| Mobile | $400 \times 300 / 800 = 150$ | $400 \times 500 / 800 = 250$ |
| Desktop | $400 \times 300 / 800 = 150$ | $400 \times 500 / 800 = 250$ |

### Step 3: Compare observed and expected counts

| Device | Purchase outcome | Observed ($O$) | Expected ($E$) |
|---|---|---:|---:|
| Mobile | Purchased | 120 | 150 |
| Mobile | Not purchased | 280 | 250 |
| Desktop | Purchased | 180 | 150 |
| Desktop | Not purchased | 220 | 250 |

The observed counts differ from the expected counts. The chi-square statistic summarizes these differences.

### Step 4: Calculate the chi-square statistic

Formula:

$$
\chi^2 = \sum \frac{(O-E)^2}{E}
$$

Where:

- $O$ = observed frequency.
- $E$ = expected frequency.
- $\sum$ = add the result for every cell.

For the four cells:

$$
\chi^2 =
\frac{(120-150)^2}{150}
+
\frac{(280-250)^2}{250}
+
\frac{(180-150)^2}{150}
+
\frac{(220-250)^2}{250}
$$

$$
\chi^2 = 6 + 3.6 + 6 + 3.6 = 19.2
$$

A larger chi-square statistic means the observed counts are farther from the counts expected under independence.

### Step 5: Degrees of freedom

For a contingency table:

$$
df = (r-1)(c-1)
$$

Where:

- $r$ = number of rows.
- $c$ = number of columns.

This example has 2 rows and 2 columns:

$$
df = (2-1)(2-1)=1
$$

### Step 6: Interpret the result

The chi-square statistic is 19.2 with 1 degree of freedom. Its p-value is much smaller than 0.05.

At $\alpha=0.05$, we reject the null hypothesis.

**Interpretation:** There is evidence of an association between device type and purchase decision in this sample. The test does not establish that using a particular device causes a customer to purchase.

### When should you use this test?

Use a chi-square test of independence when:

- You have two categorical variables.
- You want to investigate whether they are associated.
- Your data are counts in categories.
- Observations are independent.
- Expected cell counts are sufficiently large for the chi-square approximation.

For a 2 × 2 table with small expected counts, Fisher's exact test may be more appropriate.

---

## 2.2 Chi-Square Goodness-of-Fit Test

### What is it?

A **chi-square goodness-of-fit test** checks whether the observed distribution of one categorical variable matches an expected distribution.

It asks:

> Does the observed data follow the distribution we expected?

### Example from the class notes: four product categories

A company expects customers to choose four product categories equally often.

Expected proportions:

| Product | Expected proportion |
|---|---:|
| A | 25% |
| B | 25% |
| C | 25% |
| D | 25% |
| **Total** | **100%** |

Suppose 100 customers are observed:

| Product | Observed count |
|---|---:|
| A | 20 |
| B | 30 |
| C | 25 |
| D | 25 |
| **Total** | **100** |

### Step 1: State the hypotheses

Null hypothesis:

$$
H_0: \text{The four product categories have equal proportions}
$$

Alternative hypothesis:

$$
H_1: \text{The product-category proportions are not all equal}
$$

### Step 2: Calculate expected counts

Each category is expected to receive 25% of 100 customers:

$$
E = 100 \times 0.25 = 25
$$

| Product | Observed ($O$) | Expected ($E$) |
|---|---:|---:|
| A | 20 | 25 |
| B | 30 | 25 |
| C | 25 | 25 |
| D | 25 | 25 |

### Step 3: Calculate the chi-square statistic

$$
\chi^2 = \sum \frac{(O-E)^2}{E}
$$

$$
\chi^2 =
\frac{(20-25)^2}{25}
+
\frac{(30-25)^2}{25}
+
\frac{(25-25)^2}{25}
+
\frac{(25-25)^2}{25}
$$

$$
\chi^2 = 1 + 1 + 0 + 0 = 2
$$

### Step 4: Degrees of freedom

For a goodness-of-fit test with $k$ categories:

$$
df = k-1
$$

There are four categories:

$$
df = 4-1=3
$$

### Step 5: Interpret the result

The statistic is $\chi^2=2$ with 3 degrees of freedom. At the 5% significance level, this is not statistically significant.

We fail to reject $H_0$.

**Interpretation:** The sample does not provide sufficient evidence that the four product categories have unequal proportions. This does not prove that the true proportions are exactly equal.

### Independence vs. goodness-of-fit

| Feature | Chi-square test of independence | Chi-square goodness-of-fit |
|---|---|---|
| Number of categorical variables | Two | One |
| Main question | Are the variables associated? | Does the observed distribution match an expected distribution? |
| Data structure | Contingency table | Observed counts across categories |
| Example | Is device type associated with purchase? | Are four products selected equally often? |
| Degrees of freedom | $(r-1)(c-1)$ | $k-1$ |

---

# 3. ANOVA — Analysis of Variance

## 3.1 What is ANOVA?

**ANOVA** stands for **Analysis of Variance**.

It is used to compare the means of three or more groups.

Example question:

> Do students taught using three different teaching methods have different average exam scores?

Instead of performing many separate t-tests, we can use ANOVA to test whether there is evidence that at least one group mean differs.

## 3.2 Hypotheses

Suppose we have three classes: A, B, and C.

Null hypothesis:

$$
H_0: \mu_A = \mu_B = \mu_C
$$

Alternative hypothesis:

$$
H_1: \text{At least one group mean is different}
$$

The alternative does not mean that every group mean differs. It means at least one mean is not equal to the others.

## 3.3 Example from the class notes

The notes show these exam scores:

| Class A | Class B | Class C |
|---:|---:|---:|
| 70 | 65 | 60 |
| 75 | 72 | 74 |
| 80 | 80 | 82 |
| **Mean = 75** | **Mean ≈ 72.33** | **Mean = 72** |

The goal is to test whether the population mean scores of the three classes are equal.

### Step 1: Understand within-group and between-group variation

ANOVA compares two types of variation:

**Within-group variation**

How much the observations vary inside each group.

For example, how far are the scores in Class A from the average score of Class A?

**Between-group variation**

How much the group means vary from the overall mean.

For example, how far are the average scores of Classes A, B, and C from the overall average?

### Step 2: Understand the F-statistic

The F-statistic compares between-group variation with within-group variation.

$$
F = \frac{\text{Between-group variance}}{\text{Within-group variance}}
$$

Interpretation:

- A small F-statistic suggests that the differences between group means are small relative to the variation inside the groups.
- A large F-statistic suggests that the differences between group means are large relative to the variation inside the groups.

The F-statistic is evaluated using an F-distribution and its degrees of freedom. We then obtain a p-value.

### Step 3: Make a decision

At a chosen significance level, such as $\alpha=0.05$:

- If $p \leq 0.05$, reject $H_0$. There is evidence that at least one group mean differs.
- If $p > 0.05$, fail to reject $H_0$. There is insufficient evidence that the group means differ.

### Important: ANOVA does not identify which groups differ

If ANOVA is statistically significant, it tells us that at least one mean differs. It does not tell us exactly which pairs differ.

A suitable **post-hoc test**, such as Tukey's HSD, can be used to investigate pairwise differences while controlling the family-wise error rate.

## 3.4 Assumptions of one-way ANOVA

1. **Independence:** Observations are independent.
2. **Approximate normality:** The residuals within groups are approximately normally distributed.
3. **Homogeneity of variance:** The population variances are reasonably similar across groups.

If equal variances are not reasonable, Welch's ANOVA may be considered.

## 3.5 Python example

```python
from scipy import stats

class_a = [70, 75, 80]
class_b = [65, 72, 80]
class_c = [60, 74, 82]

f_statistic, p_value = stats.f_oneway(
    class_a,
    class_b,
    class_c
)

print("F-statistic:", f_statistic)
print("P-value:", p_value)

alpha = 0.05

if p_value <= alpha:
    print("Reject H0: at least one group mean differs")
else:
    print("Fail to reject H0: insufficient evidence of a difference")
```

---

# 4. Bayes' Theorem

## 4.1 What is Bayes' Theorem?

**Bayes' Theorem** is a mathematical rule for updating the probability of an event when new evidence becomes available.

It answers questions such as:

> If a medical test is positive, what is the probability that the person actually has the disease?

A common mistake is to confuse:

- The probability of testing positive when a person has a disease.
- The probability of having a disease when the test is positive.

These are different conditional probabilities.

## 4.2 Formula

$$
P(A \mid B) = \frac{P(B \mid A)P(A)}{P(B)}
$$

Where:

| Symbol | Meaning |
|---|---|
| $P(A)$ | Prior probability of event A |
| $P(B \mid A)$ | Likelihood: probability of evidence B when A is true |
| $P(B)$ | Evidence probability / normalizing probability |
| $P(A \mid B)$ | Posterior probability of A after observing B |

### Understand the four terms

- **Prior:** What probability did we assign before seeing the new evidence?
- **Likelihood:** How likely is the evidence if the event is true?
- **Evidence:** How common is the observed evidence overall?
- **Posterior:** What is our updated probability after seeing the evidence?

## 4.3 Medical test example from the class notes

Suppose:

- 1% of people have a disease.
- The test correctly returns positive for 99% of people who have the disease.
- The test has a 5% false-positive rate among people who do not have the disease.

Question:

> A person tests positive. What is the probability that this person actually has the disease?

### Step 1: Imagine testing 10,000 people

The disease prevalence is 1%.

$$
10,000 \times 0.01 = 100
$$

So:

- 100 people have the disease.
- 9,900 people do not have the disease.

### Step 2: Calculate true positives

The test detects the disease correctly 99% of the time when the disease is present.

$$
100 \times 0.99 = 99
$$

Therefore, there are 99 true positives.

### Step 3: Calculate false positives

The false-positive rate is 5% among people without the disease.

$$
9,900 \times 0.05 = 495
$$

Therefore, there are 495 false positives.

### Step 4: Calculate all positive test results

$$
\text{Total positive tests} = 99 + 495 = 594
$$

### Step 5: Calculate the probability of disease given a positive test

$$
P(\text{Disease} \mid \text{Positive}) =
\frac{\text{True positives}}{\text{All positive tests}}
$$

$$
= \frac{99}{594}
$$

$$
\approx 0.1667 = 16.67\%
$$

```text
10,000 people tested
|
|-- 100 have the disease
|   |-- 99 test positive (true positives)
|   |-- 1 tests negative (false negative)
|
|-- 9,900 do not have the disease
    |-- 495 test positive (false positives)
    |-- 9,405 test negative (true negatives)
```

**Interpretation:** Even though the test has 99% sensitivity, a person who tests positive has only about a 16.67% probability of having the disease in this example. The low disease prevalence and the false-positive rate matter.

This is why a positive test result does not always mean that the person probably has the disease.

## 4.4 Calculate the same result directly with Bayes' Theorem

Let:

- $D$ = person has the disease.
- $+$ = test result is positive.

Given:

$$
P(D)=0.01
$$

$$
P(+ \mid D)=0.99
$$

The false-positive rate is:

$$
P(+ \mid \neg D)=0.05
$$

Therefore:

$$
P(+) = P(+ \mid D)P(D) + P(+ \mid \neg D)P(\neg D)
$$

$$
P(+) = (0.99)(0.01)+(0.05)(0.99)
$$

$$
P(+) = 0.0099+0.0495=0.0594
$$

Now apply Bayes' Theorem:

$$
P(D \mid +) = \frac{(0.99)(0.01)}{0.0594}
$$

$$
P(D \mid +) \approx 0.1667=16.67\%
$$

The result matches the count-based calculation.

---

# 5. Causal Inference

## 5.1 Correlation is not causation

The handwritten notes emphasize:

> **Correlation is not causation.**

### Correlation

Correlation means that two variables move or vary together in some way.

For example:

- Ice-cream sales increase during hot weather.
- Swimming-related incidents may also increase during hot weather.

These variables may be correlated.

### Causation

Causation means that a change in one variable produces a change in another under a defined causal setup.

For example, a carefully designed experiment may investigate whether a new website design causes an increase in purchases.

A relationship between two variables alone is not enough to establish cause and effect.

## 5.2 Confounding variables

A **confounder** is a third variable that is related to both the possible cause (exposure or treatment) and the outcome. It can create or distort an observed relationship.

### Example: customer value, emails, and spending

Imagine that high-value customers are more likely to receive promotional emails and also tend to spend more money.

If customers who receive emails spend more, we cannot immediately conclude that the emails caused the higher spending.

Customer value may influence both:

- Whether the customer receives an email.
- How much the customer spends.

Customer value is a potential confounding variable.

A simplified relationship:

```text
             Customer value
              /          \
             v            v
       Email received   Spending
```

To estimate the causal effect of emails, we need to account for the confounder or use a suitable experimental design.

## 5.3 Potential outcomes and individual causal effect

The notes introduce two potential outcomes:

- $Y(1)$: the outcome for a person under treatment.
- $Y(0)$: the outcome for the same person without treatment.

The individual causal effect is:

$$
Y(1)-Y(0)
$$

Example:

- $Y(1)$ = the purchase outcome if a customer sees the new website.
- $Y(0)$ = the purchase outcome if that same customer sees the old website.

The challenge is that we cannot normally observe both potential outcomes for the same person at the same time. We observe one outcome under the treatment actually received.

This is called the **fundamental problem of causal inference**.

## 5.4 Why randomized experiments help

In a randomized experiment, participants are assigned to treatment and control groups by chance.

Random assignment helps make the groups comparable on average, including with respect to measured and unmeasured confounding factors.

For example:

- Treatment group: sees the new website.
- Control group: sees the old website.
- Outcome: whether the visitor makes a purchase.

If the experiment is properly designed and conducted, the difference in average outcomes can provide evidence about the causal effect of the new website.

---

# 6. Simpson's Paradox

## 6.1 What is Simpson's Paradox?

**Simpson's Paradox** occurs when a trend observed in separate groups reverses or changes after those groups are combined.

In simpler words:

> A result that appears true within each individual group can look different—or even reverse—when all groups are combined.

This can happen because the groups have different sizes or different distributions of an important third variable.

## 6.2 Example from the class notes: Course A vs. Course B

Suppose two courses have different beginner and advanced student distributions.

The notes show these figures:

| Course | Beginner students | Beginner pass rate | Advanced students | Advanced pass rate |
|---|---:|---:|---:|---:|
| A | 90 | 80% | 10 | 90% |
| B | 10 | 70% | 90 | 85% |

### Step 1: Compare beginner students

- Course A pass rate = 80%.
- Course B pass rate = 70%.

Course A performs better among beginner students.

### Step 2: Compare advanced students

- Course A pass rate = 90%.
- Course B pass rate = 85%.

Course A also performs better among advanced students.

### Step 3: Calculate Course A's overall pass rate

Beginner students:

$$
90 \times 0.80 = 72
$$

Advanced students:

$$
10 \times 0.90 = 9
$$

Total students:

$$
90+10=100
$$

Total students who pass:

$$
72+9=81
$$

Overall pass rate:

$$
\frac{81}{100}\times100=81\%
$$

### Step 4: Calculate Course B's overall pass rate

Beginner students:

$$
10 \times 0.70 = 7
$$

Advanced students:

$$
90 \times 0.85 = 76.5
$$

Total students:

$$
10+90=100
$$

Expected passes from the given rates:

$$
7+76.5=83.5
$$

Overall pass rate:

$$
\frac{83.5}{100}\times100=83.5\%
$$

The expected pass count is fractional because the example applies rates to group sizes as illustrative expected values.

### Step 5: Compare the results

| Comparison | Course A | Course B | Better observed rate |
|---|---:|---:|---|
| Beginner pass rate | 80% | 70% | Course A |
| Advanced pass rate | 90% | 85% | Course A |
| Overall pass rate | 81% | 83.5% | Course B |

Course A has the higher pass rate in both student groups, but Course B has the higher overall pass rate.

Why?

Because the courses have very different student distributions:

- Course A has 90 beginners and 10 advanced students.
- Course B has 10 beginners and 90 advanced students.

Course B has many more students in the group with the higher pass rate.

This is the reversal illustrated by Simpson's Paradox.

## 6.3 What should we learn?

When comparing groups:

1. Do not look only at the overall average or percentage.
2. Check whether the groups have different compositions.
3. Identify important variables that may explain the difference.
4. Compare both subgroup results and the combined result.
5. Use subject-matter knowledge and a suitable analysis to decide which comparison answers the real question.

**Important:** Simpson's Paradox does not mean that subgroup results are always more correct than overall results. The right comparison depends on the question and the causal structure.

---

# 7. Quick Statistical Test Selection Table

| Research question | Data type / structure | Common test |
|---|---|---|
| Compare one sample mean with a reference value | One numerical sample | One-sample t-test |
| Compare means of two independent groups | Numerical outcome, separate groups | Independent-samples t-test |
| Compare two measurements from the same people | Numerical outcome, paired observations | Paired-samples t-test |
| Compare means of three or more independent groups | Numerical outcome, 3+ groups | One-way ANOVA |
| Compare one observed categorical distribution with expected proportions | One categorical variable | Chi-square goodness-of-fit |
| Check whether two categorical variables are associated | Two categorical variables | Chi-square test of independence |
| Check association in a small 2 × 2 categorical table | Two categorical variables, small expected counts | Fisher's exact test |
| Compare one sample proportion with a reference proportion | One proportion | One-proportion Z-test |
| Compare proportions in two independent groups | Two proportions | Two-proportion Z-test |
| Measure a linear relationship between numerical variables | Two numerical variables | Pearson correlation |
| Measure a monotonic relationship using ranks | Ranked / ordinal or non-normal data | Spearman correlation |
| Estimate the effect of a treatment or intervention | Treatment and outcome, causal design needed | Causal inference methods / randomized experiment |

---

# 8. Important Formulas and Symbols

## 8.1 Chi-square tests

Expected frequency for a contingency-table cell:

$$
E = \frac{\text{Row total}\times\text{Column total}}{\text{Grand total}}
$$

Chi-square statistic:

$$
\chi^2 = \sum \frac{(O-E)^2}{E}
$$

Degrees of freedom for independence:

$$
df=(r-1)(c-1)
$$

Degrees of freedom for goodness-of-fit:

$$
df=k-1
$$

## 8.2 ANOVA

F-statistic:

$$
F=\frac{\text{Between-group variance}}{\text{Within-group variance}}
$$

## 8.3 Bayes' Theorem

$$
P(A \mid B)=\frac{P(B \mid A)P(A)}{P(B)}
$$

For a positive medical test:

$$
P(D \mid +)=
\frac{P(+ \mid D)P(D)}
{P(+ \mid D)P(D)+P(+ \mid \neg D)P(\neg D)}
$$

## 8.4 Causal inference

Individual causal effect:

$$
Y(1)-Y(0)
$$

## 8.5 Important symbols

| Symbol | Meaning |
|---|---|
| $\chi^2$ | Chi-square statistic |
| $O$ | Observed frequency |
| $E$ | Expected frequency |
| $df$ | Degrees of freedom |
| $r$ | Number of rows |
| $c$ | Number of columns |
| $k$ | Number of categories |
| $\mu$ | Population mean |
| $F$ | ANOVA F-statistic |
| $H_0$ | Null hypothesis |
| $H_1$ | Alternative hypothesis |
| $\alpha$ | Significance level |
| $P(A \mid B)$ | Probability of A given B |
| $Y(1)$ | Potential outcome under treatment |
| $Y(0)$ | Potential outcome without treatment |

---

# 9. Python Practice

## 9.1 Chi-square test of independence

```python
import numpy as np
from scipy.stats import chi2_contingency

# Rows: Mobile, Desktop
# Columns: Purchased, Not purchased
observed = np.array([
    [120, 280],
    [180, 220]
])

chi2_stat, p_value, degrees_of_freedom, expected = chi2_contingency(
    observed,
    correction=False
)

print("Chi-square statistic:", chi2_stat)
print("P-value:", p_value)
print("Degrees of freedom:", degrees_of_freedom)
print("Expected frequencies:")
print(expected)

alpha = 0.05

if p_value <= alpha:
    print("Reject H0: evidence of an association")
else:
    print("Fail to reject H0: insufficient evidence of an association")
```

## 9.2 Chi-square goodness-of-fit test

```python
from scipy.stats import chisquare

observed = [20, 30, 25, 25]
expected = [25, 25, 25, 25]

chi2_stat, p_value = chisquare(
    f_obs=observed,
    f_exp=expected
)

print("Chi-square statistic:", chi2_stat)
print("P-value:", p_value)
```

## 9.3 One-way ANOVA

```python
from scipy import stats

class_a = [70, 75, 80]
class_b = [65, 72, 80]
class_c = [60, 74, 82]

f_statistic, p_value = stats.f_oneway(
    class_a,
    class_b,
    class_c
)

print("F-statistic:", f_statistic)
print("P-value:", p_value)
```

## 9.4 Bayes' Theorem

```python
prevalence = 0.01
sensitivity = 0.99
false_positive_rate = 0.05

probability_positive = (
    sensitivity * prevalence
    + false_positive_rate * (1 - prevalence)
)

posterior = (
    sensitivity * prevalence
    / probability_positive
)

print("Probability of disease given positive test:", posterior)
print("Percentage:", posterior * 100)
```

---

# 10. Practice Questions

## Conceptual questions

1. What is the difference between numerical and categorical data?
2. What is the purpose of a chi-square test?
3. What is the difference between a chi-square test of independence and a goodness-of-fit test?
4. What does an expected frequency represent?
5. What is the formula for an expected count in a contingency table?
6. What are the null and alternative hypotheses for a chi-square test of independence?
7. How do you calculate degrees of freedom for a contingency table?
8. What does ANOVA stand for?
9. Why do we use ANOVA to compare three or more group means?
10. What does a statistically significant ANOVA result tell us?
11. Does ANOVA tell us exactly which groups differ?
12. What is the difference between within-group and between-group variation?
13. What does a large F-statistic suggest?
14. What is a confounding variable?
15. Explain why correlation does not necessarily mean causation.
16. What are $Y(1)$ and $Y(0)$ in causal inference?
17. What is the fundamental problem of causal inference?
18. What is Simpson's Paradox?
19. Why can an overall percentage differ from the percentages within separate groups?
20. What are prior probability, likelihood, evidence, and posterior probability?

## Calculation questions

21. A table has 2 rows and 3 columns. Calculate its degrees of freedom for a chi-square test of independence.
22. A company has 200 customers and expects four products to be selected equally often. What is the expected count for each product?
23. Observed counts are [20, 30, 25, 25] and expected counts are [25, 25, 25, 25]. Calculate the chi-square statistic.
24. A disease affects 2% of a population. A test has 95% sensitivity and a 4% false-positive rate. Explain which probabilities are needed to calculate the probability of disease after a positive result.
25. In an experiment, Group A has a mean of 75 and Group B has a mean of 72. Why is the difference in sample means alone not enough to establish a statistically significant difference?
26. Create a small example where two categorical variables might be associated.
27. Create a small example of Simpson's Paradox using two subgroups.

## Python exercises

28. Create a 2 × 2 observed-frequency table and run `chi2_contingency()`.
29. Run a goodness-of-fit test with four categories and equal expected frequencies.
30. Compare three groups using `stats.f_oneway()`.
31. Calculate a posterior probability using Bayes' Theorem in Python.
32. Print a clear conclusion using an `if/else` statement and a significance level of 0.05.

---

## Final Takeaways

- **Chi-square test of independence:** Checks whether two categorical variables are associated.
- **Chi-square goodness-of-fit:** Checks whether one categorical variable follows an expected distribution.
- **ANOVA:** Compares the means of three or more groups.
- **Bayes' Theorem:** Updates a probability after new evidence is observed.
- **Causal inference:** Investigates whether an intervention or exposure produces an outcome.
- **Simpson's Paradox:** Shows how a pattern in separate groups can change or reverse when the groups are combined.

The most important habit is to start with the research question and data structure. Do not choose a statistical test just because you recognize its name.
