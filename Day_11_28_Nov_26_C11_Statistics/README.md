# Statistics for AI/ML: Hypothesis Testing, Z-Test, T-Test & A/B Testing

> **Class notes:** 28 November 2026
> **Source:** Handwritten theory notes supplied for this class
> **Purpose:** Understand how to use statistical tests to make decisions from data, rather than relying only on intuition.

---

## Table of Contents

1. [Hypothesis Testing](#1-hypothesis-testing)
2. [P-Value and Significance Level](#2-p-value-and-significance-level)
3. [Type I and Type II Errors](#3-type-i-and-type-ii-errors)
4. [Choosing the Direction of a Hypothesis Test](#4-choosing-the-direction-of-a-hypothesis-test)
5. [Z-Test](#5-z-test)
6. [One-Sample T-Test](#6-one-sample-t-test)
7. [A/B Testing](#7-ab-testing)
8. [Quick Revision](#8-quick-revision)
9. [Practice Questions](#9-practice-questions)

---

# 1. Hypothesis Testing

## 1.1 What is a hypothesis?

Hypothesis testing is a statistical method used to make decisions or draw conclusions about a population based on sample data.

### Hypotheses

* **Null Hypothesis ($H_0$):** Represents the status quo, no effect, or no difference (e.g., $P_{\text{new}} = P_{\text{old}}$).
* **Alternative Hypothesis ($H_1$ or $H_a$):** Represents the claim we are testing for, a real effect or difference (e.g., $P_{\text{new}} \neq P_{\text{old}}$).

### Decision Rule ($p$-value vs. Significance Level $\alpha$)

The **significance level ($\alpha$)** is the threshold for how much risk of a false positive we are willing to accept (commonly set at $\alpha = 0.05$ or $5\%$).

* If $p\text{-value} \le \alpha$, then **reject $H_0$** (the result is statistically significant).
* If $p\text{-value} > \alpha$, then **fail to reject $H_0$** (not enough evidence to support $H_1$).

### Population vs. sample

| Term | Meaning | Example |
|---|---|---|
| Population | The complete group we want to understand | All deliveries made by a company |
| Sample | A smaller group selected from the population | 100 recorded deliveries |
| Population mean ($\mu$) | True average of the population | True average delivery time |
| Sample mean ($\bar{x}$) | Average calculated from the sample | Average time from 100 deliveries |

A sample provides evidence about a population, but it does not automatically tell us the exact population value.

## 1.2 The two hypotheses

Hypothesis testing normally begins with two competing statements.

### Null hypothesis: $H_0$

The **null hypothesis** represents the default assumption. It often says that there is no difference, no effect, or that a population parameter equals a particular value.

Example:

$$
H_0: \mu = 30
$$

Meaning: the population's average delivery time is 30 minutes.

### Alternative hypothesis: $H_1$ or $H_a$

The **alternative hypothesis** represents the claim we are looking for evidence to support. It may say that the parameter is different, greater, or smaller than the value in the null hypothesis.

Examples:

$$
H_1: \mu \ne 30
$$

The average is different from 30.

$$
H_1: \mu > 30
$$

The average is greater than 30.

$$
H_1: \mu < 30
$$

The average is smaller than 30.

### Important interpretation

- $H_0$ is the starting assumption.
- $H_1$ describes the difference or direction being investigated.
- We use sample data to decide whether there is sufficient evidence to **reject $H_0$**.
- If the evidence is insufficient, we **fail to reject $H_0$**. This does not prove that $H_0$ is true.

---

# 2. P-Value and Significance Level

## 2.1 What is the significance level ($\alpha$)?

The **significance level**, written as alpha ($\alpha$), is the threshold chosen before conducting a hypothesis test.

A commonly used value is:

$$
\alpha = 0.05
$$

This means that we accept a 5% risk of rejecting the null hypothesis when it is actually true (a Type I error).

Other possible significance levels include:

| Significance level | Percentage |
|---|---:|
| 0.10 | 10% |
| 0.05 | 5% |
| 0.01 | 1% |

A smaller alpha makes the rejection rule stricter.

## 2.2 What is the p-value?

The **p-value** is the probability, assuming the null hypothesis is true, of obtaining a test statistic or sample result at least as extreme as the one observed, in the direction(s) specified by the alternative hypothesis.

In simpler words:

> If the null hypothesis were true, how unusual would our observed result (or a more extreme result) be?

A small p-value means the observed data would be relatively unusual under the null hypothesis.

### Decision rule

Compare the p-value with the significance level:

| Condition | Statistical decision | Meaning |
|---|---|---|
| $p \leq \alpha$ | Reject $H_0$ | Evidence is statistically significant at the chosen level |
| $p > \alpha$ | Fail to reject $H_0$ | Insufficient evidence to reject the null hypothesis |

Example, using $\alpha = 0.05$:

- If $p = 0.02$, then $0.02 < 0.05$: reject $H_0$.
- If $p = 0.08$, then $0.08 > 0.05$: fail to reject $H_0$.

### What does "statistically significant" mean?

In Bangla, **statistically significant** বলতে বোঝায়: পরিসংখ্যানগত পরীক্ষায় পাওয়া ফলাফলটি শুধু দৈব নমুনাগত ওঠানামার কারণে হয়েছে, এমন ব্যাখ্যার সঙ্গে যথেষ্ট অসামঞ্জস্যপূর্ণ।

It does **not** automatically mean:

- The effect is large.
- The result is practically important.
- The alternative hypothesis has been proven.
- There is a 95% probability that the research claim is true.

Statistical significance and practical importance are different. Always consider the size of the effect and the context.

## 2.3 A simple example

Suppose a company claims that the average delivery time is 30 minutes.

$$
H_0: \mu = 30
$$

$$
H_1: \mu \ne 30
$$

We choose:

$$
\alpha = 0.05
$$

After conducting the test, suppose the p-value is 0.03.

Since $0.03 < 0.05$, we reject $H_0$. The sample provides statistically significant evidence that the population mean delivery time differs from 30 minutes.

Notice that this two-sided test does not tell us, by itself, whether the true mean is higher or lower. We need to inspect the estimate and confidence interval as well.

---

# 3. Type I and Type II Errors

A statistical decision can be wrong. The two main hypothesis-testing errors are Type I and Type II.

## 3.1 Type I error: False Positive

A **Type I error** happens when we reject the null hypothesis even though the null hypothesis is actually true.

In simple language:

> We conclude that an effect or difference exists, but in reality it does not.

Example:

A medical test indicates that a person has a disease, but the person does not have it.

This is a **false positive**.

The probability of a Type I error is represented by alpha:

$$
P(\text{Type I error}) = \alpha
$$

If $\alpha = 0.05$, the test's Type I error rate is 5% under the assumptions of the testing procedure.

## 3.2 Type II error: False Negative

A **Type II error** happens when we fail to reject the null hypothesis even though the null hypothesis is actually false.

In simple language:

> A real effect or difference exists, but our test fails to detect it.

Example:

A medical test indicates that a person does not have a disease, but the person actually has it.

This is a **false negative**.

The probability of a Type II error is represented by beta:

$$
P(\text{Type II error}) = \beta
$$

The statistical power of a test is:

$$
\text{Power} = 1 - \beta
$$

Power is the probability that a test correctly rejects a false null hypothesis.

## 3.3 Type I vs. Type II

| Reality | Our decision | Outcome |
|---|---|---|
| $H_0$ is true | Do not reject $H_0$ | Correct decision |
| $H_0$ is true | Reject $H_0$ | Type I error (false positive) |
| $H_0$ is false | Reject $H_0$ | Correct detection |
| $H_0$ is false | Do not reject $H_0$ | Type II error (false negative) |

### Memory trick

- **Type I = False Positive:** We detect something that is not really there.
- **Type II = False Negative:** We miss something that is really there.

---

# 4. Choosing the Direction of a Hypothesis Test

The alternative hypothesis determines the direction of the test.

The handwritten class notes use an average-height example with a reference value of 170.

Suppose we want to test whether the population's average height is 170 cm.

## 4.1 Two-tailed test

Use a two-tailed test when we want to know whether the population parameter is **different** from the reference value in either direction.

$$
H_0: \mu = 170
$$

$$
H_1: \mu \ne 170
$$

Possible outcomes of interest:

- The average height is greater than 170 cm.
- The average height is smaller than 170 cm.

Both directions matter, so the rejection region is split between the two tails of the distribution.

## 4.2 Right-tailed test

Use a right-tailed test when we want to investigate whether the parameter is **greater** than the reference value.

$$
H_0: \mu = 170
$$

$$
H_1: \mu > 170
$$

Example question: Is the average height greater than 170 cm?

The alternative hypothesis points to the right tail.

## 4.3 Left-tailed test

Use a left-tailed test when we want to investigate whether the parameter is **smaller** than the reference value.

$$
H_0: \mu = 170
$$

$$
H_1: \mu < 170
$$

Example question: Is the average height smaller than 170 cm?

The alternative hypothesis points to the left tail.

## 4.4 Comparison

| Test | Alternative hypothesis | Research question |
|---|---|---|
| Two-tailed | $\mu \ne 170$ | Is the mean different from 170? |
| Right-tailed | $\mu > 170$ | Is the mean greater than 170? |
| Left-tailed | $\mu < 170$ | Is the mean smaller than 170? |

**Important:** Decide the direction before looking at the results. Do not choose a one-tailed test afterwards just because the observed data point in a convenient direction.

---

# 5. Z-Test

## 5.1 What is a Z-test?

A **Z-test** is a statistical test that uses a standard normal (Z) distribution to evaluate a hypothesis about a population parameter.

A Z-test is commonly used for a population proportion, or for a population mean when the population standard deviation is known and the relevant assumptions are satisfied.

The class notes show a proportion example:

- Total observations: 1,000
- Observed successes: 65
- Observed sample proportion: 65 / 1,000
- Reference proportion: 0.05 (5%)

## 5.2 Sample proportion

The sample proportion is:

$$
\hat{p} = \frac{x}{n}
$$

Where:

- $\hat{p}$ = sample proportion
- $x$ = number of successes
- $n$ = total number of observations

Using the class example:

$$
\hat{p} = \frac{65}{1000} = 0.065
$$

Convert to a percentage:

$$
0.065 \times 100 = 6.5\%
$$

The observed sample proportion is therefore **6.5%**.

## 5.3 Set up the hypotheses

If the question is whether the population proportion differs from 5%, the hypotheses are:

$$
H_0: p = 0.05
$$

$$
H_1: p \ne 0.05
$$

If the question is specifically whether the proportion is greater than 5%, the alternative would instead be:

$$
H_1: p > 0.05
$$

The research question determines which alternative is appropriate.

## 5.4 Standard error for a one-proportion Z-test

For the null hypothesis $p = p_0$, the standard error used in the one-proportion Z-test is:

$$
SE = \sqrt{\frac{p_0(1-p_0)}{n}}
$$

Where:

- $p_0$ = proportion stated in the null hypothesis
- $n$ = sample size

For this example:

$$
SE = \sqrt{\frac{0.05(1-0.05)}{1000}} = \sqrt{\frac{0.05 \times 0.95}{1000}} \approx 0.00689
$$

## 5.5 Z-statistic

$$
Z = \frac{\hat{p}-p_0}{\sqrt{\frac{p_0(1-p_0)}{n}}}
$$

Substitute the values:

$$
Z = \frac{0.065-0.05}{0.00689} \approx 2.18
$$

The observed sample proportion is approximately 2.18 standard errors above the null-hypothesis proportion.

A Z-statistic alone is not the final decision. We must use the correct tail(s) to obtain a p-value, then compare it with the chosen significance level.

For example, with a two-tailed test at $\alpha=0.05$, a Z-statistic of approximately 2.18 gives a p-value of approximately 0.029, so the result is statistically significant at the 5% level.

## 5.6 Conditions to check

For a one-proportion Z-test, observations should be independent and the sample should be suitable for a normal approximation. A common check is that both expected counts under the null hypothesis are sufficiently large:

$$
np_0 \geq 10 \quad \text{and} \quad n(1-p_0) \geq 10
$$

For this example:

- $1000 \times 0.05 = 50$
- $1000 \times 0.95 = 950$

Both are at least 10.

---

# 6. One-Sample T-Test

## 6.1 What is a one-sample t-test?

A **one-sample t-test** checks whether the mean of one sample differs from a specified reference or hypothesized population mean.

Example:

A delivery company says that its average delivery time is 30 minutes. We collect a sample of delivery times and test whether the population mean differs from 30 minutes.

A one-sample t-test is commonly used when:

- We have one sample of numerical observations.
- We want to compare its mean with a reference value.
- The population standard deviation is unknown.
- The observations are independent and the data are reasonably compatible with the test's assumptions.

## 6.2 Class example: delivery times

The handwritten notes show the following sample values:

```python
delivery_times = [28, 31, 29, 35, 32, 27, 30, 24, 29, 33]
```

There are 10 observations.

> **Correction note:** The handwritten page's working shows a mean of 30.8, a standard deviation of 2.52, and a t-value of about 1.01. These do not match the listed values. Recalculating from the list gives a mean of 29.8, a standard deviation of 3.16, and t ≈ −0.20. The conclusion (do not reject $H_0$) is unchanged.

We want to investigate whether the average delivery time differs from 30 minutes.

### Step 1: State the hypotheses

$$
H_0: \mu = 30
$$

$$
H_1: \mu \ne 30
$$

This is a two-tailed test because we are checking for a difference in either direction.

### Step 2: Identify the sample size

$$
n = 10
$$

### Step 3: Calculate the sample mean

$$
\bar{x} = \frac{\sum x_i}{n} = \frac{28+31+29+35+32+27+30+24+29+33}{10} = \frac{298}{10} = 29.8
$$

### Step 4: Calculate the sample standard deviation

The sample standard deviation measures how spread out the observations are around the sample mean.

$$
s = \sqrt{\frac{\sum (x_i-\bar{x})^2}{n-1}}
$$

The squared deviations from 29.8 sum to 89.6, so:

$$
s = \sqrt{\frac{89.6}{9}} \approx 3.16
$$

We use $n-1$ in the denominator because this is the sample standard deviation.

### Step 5: Calculate the standard error

The standard error measures the estimated variability of the sample mean.

$$
SE = \frac{s}{\sqrt{n}} = \frac{3.16}{\sqrt{10}} \approx 1.00
$$

### Step 6: Calculate the t-statistic

The one-sample t-test formula is:

$$
t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

Where:

- $\bar{x}$ = sample mean
- $\mu_0$ = mean specified by the null hypothesis
- $s$ = sample standard deviation
- $n$ = sample size

Substitute the values:

$$
t = \frac{29.8-30}{3.16/\sqrt{10}} = \frac{-0.2}{1.00} \approx -0.20
$$

### Step 7: Degrees of freedom

For a one-sample t-test:

$$
df = n-1 = 10-1 = 9
$$

Degrees of freedom help determine the appropriate t-distribution.

### Step 8: Make the decision

For a two-tailed test with:

- Significance level: $\alpha=0.05$
- Degrees of freedom: $df=9$

The critical t-values are approximately:

$$
t_{\text{critical}} = \pm 2.262
$$

Our calculated value is approximately $t=-0.20$ (two-tailed p-value ≈ 0.85).

Since $-2.262 < -0.20 < 2.262$, we do not reject the null hypothesis at the 5% significance level.

**Interpretation:** This sample does not provide sufficient evidence at the 5% level that the population's average delivery time differs from 30 minutes.

This does not prove that the true average is exactly 30 minutes.

## 6.3 Perform the same test using Python

```python
import numpy as np
from scipy import stats

delivery_times = [28, 31, 29, 35, 32, 27, 30, 24, 29, 33]

# Reference mean from the null hypothesis
reference_mean = 30

# One-sample, two-tailed t-test
t_statistic, p_value = stats.ttest_1samp(
    delivery_times,
    popmean=reference_mean
)

print("Sample mean:", np.mean(delivery_times))
print("T-statistic:", t_statistic)
print("P-value:", p_value)

alpha = 0.05

if p_value <= alpha:
    print("Reject the null hypothesis")
else:
    print("Fail to reject the null hypothesis")
```

### Understanding the Python output

- `stats.ttest_1samp()` performs a one-sample t-test.
- `popmean=30` supplies the reference mean.
- `t_statistic` is the calculated t-value.
- `p_value` is compared with alpha.
- The decision is based on the p-value and the chosen significance level.

---

# 7. A/B Testing

## 7.1 What is A/B testing?

**A/B testing** is an experiment in which two versions of something are compared to find out which performs better on a chosen metric.

The class notes illustrate a comparison between:

- **Group A:** Old button (control group, existing design)
- **Group B:** New button (treatment group, new design)

A website might show the old button to one group of visitors and the new button to another group. We then compare their conversion rates.

```text
                 A/B Test
                /       \
           Group A     Group B
          Old button   New button
```

The aim is to determine whether the new design improves the conversion rate.

## 7.2 What is a conversion rate?

A **conversion** happens when a user completes the action we care about.

Examples:

- Purchasing a product.
- Registering for an account.
- Clicking a call-to-action and completing the target action.
- Submitting a form.

The conversion rate is:

$$
CR = \frac{\text{Number of conversions}}{\text{Total visitors}} \times 100
$$

## 7.3 Class example: old button vs. new button

The handwritten notes show:

| Group | Version | Visitors | Conversions |
|---|---|---:|---:|
| A | Old button | 1,000 | 100 |
| B | New button | 1,000 | 125 |

### Step 1: Calculate Group A conversion rate

$$
CR_A = \frac{100}{1000} \times 100 = 10\%
$$

### Step 2: Calculate Group B conversion rate

$$
CR_B = \frac{125}{1000} \times 100 = 12.5\%
$$

The new button has a higher observed conversion rate.

## 7.4 Absolute improvement

Absolute improvement is the difference between the two conversion rates.

$$
\text{Absolute improvement} = CR_B - CR_A = 12.5\% - 10\% = 2.5 \text{ percentage points}
$$

The new button improves the observed conversion rate by **2.5 percentage points**.

### Percentage points vs. percent

These expressions are not interchangeable:

- $12.5\% - 10\% = $ **2.5 percentage points**
- The relative increase is **25%**

## 7.5 Relative improvement

Relative improvement compares the change with the original value.

$$
\text{Relative improvement} = \frac{CR_B-CR_A}{CR_A} \times 100 = \frac{12.5-10}{10} \times 100 = 25\%
$$

The new button's observed conversion rate is **25% higher relative to the old button's conversion rate**.

## 7.6 Is the new button actually better?

The observed difference does not automatically prove that the new button is better for the whole population.

The difference could be due to random variation in which visitors happened to be assigned to each group.

We need a statistical test to evaluate whether the difference is statistically significant.

For two independent conversion-rate groups, a common choice is a **two-proportion Z-test**.

The hypotheses for testing whether the rates differ are:

$$
H_0: p_A = p_B
$$

$$
H_1: p_A \ne p_B
$$

If the experiment was designed specifically to test whether the new button increases conversions, the alternative may be:

$$
H_1: p_B > p_A
$$

### Worked result for this example

Pooled conversion rate under $H_0$:

$$
\bar{p} = \frac{100 + 125}{1000 + 1000} = 0.1125
$$

Standard error:

$$
SE = \sqrt{\bar{p}(1-\bar{p})\left(\frac{1}{1000}+\frac{1}{1000}\right)} \approx 0.0141
$$

Z-statistic:

$$
Z = \frac{0.125 - 0.10}{0.0141} \approx 1.77
$$

For a two-tailed test, the p-value is approximately **0.077**.

Since $0.077 > 0.05$, we **fail to reject $H_0$** at the 5% level. The 2.5-point difference is **not statistically significant** with 1,000 visitors per group. The observed improvement may still be real, but this experiment does not provide strong enough evidence to conclude it. A larger sample would be needed to detect an effect this size reliably.

### Python example: compare two conversion rates

```python
from statsmodels.stats.proportion import proportions_ztest

# Number of conversions in each group
conversions = [100, 125]

# Total visitors in each group
visitors = [1000, 1000]

z_statistic, p_value = proportions_ztest(
    count=conversions,
    nobs=visitors,
    alternative="two-sided"
)

print("Z-statistic:", z_statistic)
print("P-value:", p_value)

alpha = 0.05

if p_value <= alpha:
    print("The difference is statistically significant")
else:
    print("There is insufficient evidence of a difference")
```

**Remember:** A/B testing should use a fair assignment process, a clearly defined conversion metric, and an adequate sample size. Avoid changing the experiment or stopping it simply because an early result looks favorable.

---

# 8. Quick Revision

## 8.1 Important symbols

| Symbol | Meaning |
|---|---|
| $H_0$ | Null hypothesis |
| $H_1$ or $H_a$ | Alternative hypothesis |
| $\mu$ | Population mean |
| $\bar{x}$ | Sample mean |
| $p$ | Population proportion |
| $\hat{p}$ | Sample proportion |
| $\alpha$ | Significance level |
| $\beta$ | Probability of Type II error |
| $s$ | Sample standard deviation |
| $n$ | Sample size |
| $SE$ | Standard error |
| $t$ | T-statistic |
| $Z$ | Z-statistic |
| $df$ | Degrees of freedom |

## 8.2 Important formulas

| Concept | Formula |
|---|---|
| Sample proportion | $\hat{p}=\frac{x}{n}$ |
| Standard error of one proportion under $H_0$ | $SE=\sqrt{\frac{p_0(1-p_0)}{n}}$ |
| One-proportion Z-statistic | $Z=\frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}}$ |
| One-sample t-statistic | $t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}$ |
| One-sample t-test degrees of freedom | $df=n-1$ |
| Conversion rate | $CR=\frac{\text{Conversions}}{\text{Visitors}}\times100$ |
| Absolute improvement | $CR_B-CR_A$ |
| Relative improvement | $\frac{CR_B-CR_A}{CR_A}\times100$ |
| Statistical power | $1-\beta$ |

## 8.3 Statistical Test Selection Table: Which Test Should I Use?

This is one of the most useful tables to remember in statistics. Start by identifying **what you are comparing**: means, proportions, or relationships between categorical variables.

### A. Tests for comparing means

| What do you want to compare? | Number of groups / samples | Are the groups related? | Common statistical test |
|---|---|---|---|
| Compare one sample mean with a hypothesized value, population standard deviation unknown | One sample vs. one reference value | Not applicable | **One-sample t-test** |
| Compare one sample mean with a reference value, population standard deviation known | One sample vs. one reference value | Not applicable | **One-sample Z-test** |
| Compare the means of two separate groups, such as treatment vs. control | Two groups | No, independent groups | **Independent-samples t-test** (two-sample t-test) |
| Compare the means of the same participants before and after a treatment | Two measurements | Yes, paired measurements | **Paired-samples t-test** (dependent t-test) |
| Compare means across three or more independent groups | Three or more groups | No, independent groups | **One-way ANOVA** |
| Compare measurements across three or more related conditions or time points | Three or more measurements | Yes, repeated measurements on the same subjects | **Repeated-measures ANOVA** |

**Examples**

1. **One-sample t-test:** A company claims its average delivery time is 30 minutes. You collect a sample and test whether its mean differs from 30 minutes.
2. **Independent-samples t-test:** Compare the average exam scores of students in Class A and Class B, where the students in the two classes are different people.
3. **Paired-samples t-test:** Measure the same students' exam scores before and after a training course.
4. **One-way ANOVA:** Compare average exam scores across three different teaching methods.

### B. Tests for comparing proportions or categorical data

| What do you want to compare? | Data / groups | Common statistical test |
|---|---|---|
| Compare one observed proportion with a hypothesized proportion | One sample proportion vs. reference proportion | **One-proportion Z-test** |
| Compare proportions from two independent groups | Two independent proportions | **Two-proportion Z-test** |
| Check whether two categorical variables are associated | Counts in a contingency table | **Chi-square test of independence** |
| Compare observed category counts with expected counts | One categorical variable | **Chi-square goodness-of-fit test** |

**Examples**

1. **One-proportion Z-test:** A company claims that 5% of its products are defective. You inspect a sample and test that claim.
2. **Two-proportion Z-test:** Compare the conversion rates of visitors who see an old website button and visitors who see a new button.
3. **Chi-square test of independence:** Investigate whether subscription choice (Basic/Premium) is associated with age group.
4. **Chi-square goodness-of-fit:** Check whether customer choices across four products follow an expected distribution.

### C. Tests for relationships and correlation

| What do you want to investigate? | Common statistical test / measure |
|---|---|
| Measure a linear relationship between two numerical variables | **Pearson correlation** |
| Measure a monotonic relationship, especially with ranked or non-normal data | **Spearman rank correlation** |
| Predict a numerical outcome using one or more predictors | **Linear regression** |
| Predict a categorical outcome such as Yes/No | **Logistic regression** |

### D. The key differences to remember

| Test | Main purpose | Example |
|---|---|---|
| One-sample t-test | One mean vs. a reference value | Is average delivery time different from 30 minutes? |
| Independent-samples t-test | Mean of Group A vs. mean of Group B, with different participants | Do two different classes have different average scores? |
| Paired-samples t-test | Mean difference between two related measurements | Did the same students improve after training? |
| One-way ANOVA | Compare means of 3 or more independent groups | Do three teaching methods produce different average scores? |
| One-proportion Z-test | One proportion vs. a reference proportion | Is the defect rate different from 5%? |
| Two-proportion Z-test | Compare two independent proportions | Does the new button have a different conversion rate? |
| Chi-square test of independence | Association between categorical variables | Is subscription type associated with age group? |

### Quick decision guide

- **One group mean vs. a reference number?** Consider a one-sample t-test.
- **Two different groups' means?** Consider an independent-samples t-test.
- **Same people measured twice?** Consider a paired-samples t-test.
- **Three or more independent group means?** Consider one-way ANOVA.
- **One proportion vs. a reference proportion?** Consider a one-proportion Z-test.
- **Two independent proportions?** Consider a two-proportion Z-test.
- **Association between categorical variables?** Consider a chi-square test of independence.

**Important:** These are common starting points, not automatic rules. Check the test assumptions, data type, sample design, independence, distribution, sample size, and whether variances can reasonably be treated as equal. For two independent means, Welch's t-test is often a sensible default when equal variances cannot be assumed. For small expected counts in categorical tables, Fisher's exact test may be more appropriate than the chi-square approximation.

---

# 9. Practice Questions

Try answering these without looking at the explanations above.

## Conceptual questions

1. What is a hypothesis in statistics?
2. What is the difference between a population and a sample?
3. What does the null hypothesis represent?
4. What does the alternative hypothesis represent?
5. What does a p-value measure?
6. What does a significance level of 0.05 mean?
7. If p-value = 0.02 and alpha = 0.05, what is the decision?
8. If p-value = 0.12 and alpha = 0.05, what is the decision?
9. Explain a Type I error with an example.
10. Explain a Type II error with an example.
11. What is the difference between a false positive and a false negative?
12. What is the difference between a one-tailed and a two-tailed test?
13. When would you use a right-tailed test?
14. When would you use a left-tailed test?
15. What is the difference between statistical significance and practical importance?

## Calculation questions

16. A sample contains 80 successes out of 1,000 observations. Calculate the sample proportion and percentage.
17. A test has p-value = 0.04 and alpha = 0.01. Should we reject the null hypothesis?
18. A website receives 2,000 visitors and 180 conversions. Calculate its conversion rate.
19. Group A has 80 conversions from 1,000 visitors. Group B has 100 conversions from 1,000 visitors. Calculate both conversion rates.
20. For Question 19, calculate the absolute improvement in percentage points.
21. For Question 19, calculate the relative improvement.
22. A one-sample t-test has 15 observations. What are its degrees of freedom?
23. A sample mean is 48, the hypothesized mean is 50, and the standard error is 1. Calculate the t-statistic.

## Python practice

24. Create a Python list containing 10 delivery times. Calculate the mean and standard deviation using NumPy.
25. Use `scipy.stats.ttest_1samp()` to compare your sample mean with 30.
26. Create two groups of website visitors and conversions. Calculate each conversion rate.
27. Use `statsmodels.stats.proportion.proportions_ztest()` to compare the two conversion rates.
28. Write an `if/else` statement that makes a decision using a p-value and alpha.

---

## Final understanding

Hypothesis testing gives us a structured way to evaluate claims using sample data:

1. Define the research question.
2. Write the null and alternative hypotheses.
3. Choose a suitable statistical test.
4. Set the significance level before examining the result.
5. Calculate the test statistic and p-value.
6. Compare the p-value with alpha.
7. State the decision in the context of the original question.
8. Explain limitations and practical importance.

**The most important habit:** Do not report only a p-value or say that a result is significant. Explain what the result means in the real situation being studied.
