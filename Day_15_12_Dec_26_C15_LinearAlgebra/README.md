# 12 December 2026 — Linear Algebra, Probability and Bayes' Theorem

> These notes are based on the handwritten 12 December class page. The page covers vectors and their operations, cosine similarity, matrices, eigenvalues/eigenvectors, probability, conditional probability, Bayes' theorem, and an introduction to Naive Bayes.

## 1. Why these topics matter in AI and Machine Learning

AI/ML uses mathematical representations of data.

- **Linear algebra** represents data as vectors and matrices and provides operations for comparing and transforming it.
- **Probability** helps describe uncertainty and the likelihood of events.
- **Bayes' theorem** updates the probability of a hypothesis when new evidence is observed.
- **Naive Bayes** uses probability and Bayes' theorem for classification.

The class page uses an email example throughout: an email can be **fraudulent** or **genuine**, and its properties (such as suspicious words, links, attachments, and spelling mistakes) can be represented as numerical features.

---

# Part A — Linear Algebra

## 2. Vectors

A **vector** is an ordered collection of numbers. In machine learning, a vector can represent the features of one data point.

### 2.1 Email as a feature vector

The class lists email features such as:

- Number of suspicious words
- Number of links
- Number of attachments
- Number of spelling mistakes

For example:

$$
A=[2,3,1,4]
$$

This can represent an email with:

| Feature | Value |
|---|---:|
| Suspicious words | 2 |
| Links | 3 |
| Attachments | 1 |
| Spelling mistakes | 4 |

The numbers are not the email itself. They are a numerical representation of selected properties of the email.

### 2.2 Common vector shapes

The notes show these forms:

**Row vector**

$$
A=[2,3,1,4]
$$

**Column vector**

$$
A=
\begin{bmatrix}
2\\
3\\
4
\end{bmatrix}
$$

**Zero vector**

$$
A=[0,0,0]
$$

A zero vector has all components equal to zero.

A vector's **magnitude** is its length. For a vector with components $a_1,a_2,\ldots,a_n$:

$$
\lVert A\rVert=\sqrt{a_1^2+a_2^2+\cdots+a_n^2}
$$

For example, if $A=[2,3]$:

$$
\lVert A\rVert=\sqrt{2^2+3^2}=\sqrt{13}
$$

---

## 3. Vector operations

Let:

$$
A=[2,3],\qquad B=[4,1]
$$

### 3.1 Vector addition

Add corresponding components:

$$
A+B=[2+4,\ 3+1]=[6,4]
$$

### 3.2 Vector subtraction

Subtract corresponding components:

$$
A-B=[2-4,\ 3-1]=[-2,2]
$$

### 3.3 Scalar multiplication

A scalar is a single number. Multiply every vector component by that number.

$$
3A=3[2,3]=[6,9]
$$

### 3.4 Dot product

The dot product multiplies corresponding components and adds the results.

$$
A\cdot B=(2\times4)+(3\times5)
$$

For the specific dot-product example in the notes, the vectors are:

$$
A=[2,3],\qquad B=[4,5]
$$

Therefore:

$$
A\cdot B=(2\times4)+(3\times5)=8+15=23
$$

**Important:** the dot product returns a single number, not another vector.

---

## 4. Cosine similarity

Cosine similarity compares the **direction** of two vectors. It is often used to compare documents, emails, text embeddings, or other feature representations.

The formula is:

$$
\text{Cosine Similarity}(A,B)=
\frac{A\cdot B}{\lVert A\rVert\lVert B\rVert}
$$

Where:

- $A\cdot B$ is the dot product.
- $\lVert A\rVert$ is the magnitude (length) of vector A.
- $\lVert B\rVert$ is the magnitude (length) of vector B.

### 4.1 Class example

The notes use:

$$
A=[7,8],\qquad B=[2,4]
$$

First calculate the dot product:

$$
A\cdot B=(7\times2)+(8\times4)=14+32=46
$$

Calculate the magnitude of A:

$$
\lVert A\rVert=\sqrt{7^2+8^2}
=\sqrt{49+64}
=\sqrt{113}
$$

Calculate the magnitude of B:

$$
\lVert B\rVert=\sqrt{2^2+4^2}
=\sqrt{4+16}
=\sqrt{20}
$$

Substitute into the cosine similarity formula:

$$
\text{Cosine Similarity}=
\frac{46}{\sqrt{113}\times\sqrt{20}}
$$

$$
\approx 0.968
$$

The handwritten class note rounds this to approximately **0.96**.

![Cosine similarity vector illustration](images/cosine_similarity_vectors.png)

### 4.2 How to interpret cosine similarity

For non-zero vectors:

| Similarity | Interpretation |
|---:|---|
| Close to +1 | Similar direction |
| Close to 0 | Approximately perpendicular directions |
| Close to -1 | Opposite directions |

**Important distinction:** cosine similarity compares direction, not the absolute size of the vectors. Two vectors can have different magnitudes but still have cosine similarity equal to 1 if they point in exactly the same direction.

### 4.3 Email example

Imagine:

- Vector A represents a known fraudulent email.
- Vector B represents an incoming email.

If their cosine similarity is close to 1, their feature patterns point in similar directions. This can be useful evidence for a similarity-based system, but it does not by itself prove that the incoming email is fraudulent.

---

## 5. Matrices

A **matrix** is a rectangular arrangement of numbers in rows and columns.

The class uses a matrix to represent email examples and their features:

$$
A=
\begin{bmatrix}
2&1\\
1&2\\
3&1
\end{bmatrix}
$$

Each row can represent an email, and each column can represent a feature, such as suspicious words or links.

### 5.1 Matrix dimensions

A matrix with 3 rows and 2 columns has shape:

$$
3\times2
$$

The first number is the number of rows; the second is the number of columns.

### 5.2 Matrix addition

The matrices must have the same dimensions.

From the class example:

$$
A=
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix},
\qquad
B=
\begin{bmatrix}
5&6\\
7&8
\end{bmatrix}
$$

Add corresponding positions:

$$
A+B=
\begin{bmatrix}
1+5&2+6\\
3+7&4+8
\end{bmatrix}
=
\begin{bmatrix}
6&8\\
10&12
\end{bmatrix}
$$

### 5.3 Matrix subtraction

Subtract corresponding positions:

$$
A-B=
\begin{bmatrix}
1-5&2-6\\
3-7&4-8
\end{bmatrix}
=
\begin{bmatrix}
-4&-4\\
-4&-4
\end{bmatrix}
$$

### 5.4 Scalar multiplication

Multiply every element by the scalar:

$$
2A=
2
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix}
=
\begin{bmatrix}
2&4\\
6&8
\end{bmatrix}
$$

### 5.5 Matrix multiplication

Matrix multiplication is different from matrix addition.

For $A$ with dimensions $m\times n$ and $B$ with dimensions $n\times p$, the product $AB$ is possible and has dimensions $m\times p$.

Using the class matrices:

$$
A=
\begin{bmatrix}
1&2\\
3&4
\end{bmatrix},
\qquad
B=
\begin{bmatrix}
5&6\\
7&8
\end{bmatrix}
$$

Multiply each row of A by each column of B:

$$
AB=
\begin{bmatrix}
(1\times5)+(2\times7)&(1\times6)+(2\times8)\\
(3\times5)+(4\times7)&(3\times6)+(4\times8)
\end{bmatrix}
$$

$$
AB=
\begin{bmatrix}
19&22\\
43&50
\end{bmatrix}
$$

**Remember:** the number of columns in the first matrix must equal the number of rows in the second matrix.

---

## 6. Eigenvalues and eigenvectors

The class page introduces **eigenvalues and eigenvectors** and shows the central equation:

$$
Av=\lambda v
$$

Where:

- $A$ is a square matrix.
- $v$ is an eigenvector (a non-zero vector).
- $\lambda$ is the corresponding eigenvalue (a scalar).

### 6.1 What does the equation mean?

Normally, multiplying a matrix by a vector can change both its direction and magnitude.

An eigenvector is a special non-zero vector whose direction does not change when the matrix transforms it. The multiplication only scales it by the eigenvalue.

For example, if:

$$
Av=3v
$$

then the eigenvalue is 3. The matrix transforms that eigenvector into a vector three times as long in the same direction.

- Eigenvector: the special direction.
- Eigenvalue: the scaling factor in that direction.

The handwritten page introduces this idea but does not show a complete numerical eigenvalue calculation. Therefore, this section explains the equation without inventing a class-specific solved example.

---

# Part B — Probability

## 7. Probability basics

Probability measures how likely an event is.

$$
P(A)=\frac{\text{Number of favourable outcomes}}
{\text{Total number of equally likely outcomes}}
$$

For a fair six-sided die, the possible outcomes are:

$$
\{1,2,3,4,5,6\}
$$

The probability of rolling an even number is:

- Favourable outcomes: 2, 4, 6 (three outcomes).
- Total outcomes: 6.

$$
P(\text{Even})=\frac{3}{6}=0.5=50\%
$$

The notes also show the probability of an event occurring on a fair die as a simple favourable-outcomes / total-outcomes calculation.

### 7.1 Probability values

A probability must be between 0 and 1:

$$
0\leq P(A)\leq1
$$

- 0 means impossible.
- 1 means certain.
- 0.5 means a 50% chance.

---

## 8. Conditional probability

Conditional probability is the probability of event A occurring **given that event B has already occurred**.

It is written as:

$$
P(A\mid B)
$$

The formula is:

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

Where:

- $P(A\mid B)$ = probability of A given B.
- $P(A\cap B)$ = probability that A and B both occur.
- $P(B)$ = probability that B occurs.

The condition after the vertical bar is the information we already know.

### 8.1 Email example from class

The notes describe:

- 100 emails are considered.
- 40 emails contain suspicious links.
- 30 of those 40 emails are fraudulent.

Question: If an email contains a suspicious link, what is the probability that it is fraudulent?

Here:

- A = email is fraudulent.
- B = email contains a suspicious link.

Among the 40 emails with suspicious links, 30 are fraudulent:

$$
P(A\mid B)=\frac{30}{40}=0.75=75\%
$$

**Interpretation:** among emails that contain suspicious links in this example, 75% are fraudulent.

Do not confuse this with the probability that an email has a suspicious link. The condition matters:

- $P(\text{Fraud}\mid\text{Suspicious link})$ asks about fraud among emails with suspicious links.
- $P(\text{Suspicious link}\mid\text{Fraud})$ asks about suspicious links among fraudulent emails.

They are different probabilities.

---

## 9. Bayes' theorem

Bayes' theorem helps us update a probability after observing evidence.

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

Where:

- $P(A)$ = prior probability of A.
- $P(B\mid A)$ = likelihood of observing B if A is true.
- $P(B)$ = total probability of observing B.
- $P(A\mid B)$ = posterior probability of A after observing B.

In plain language:

**Updated probability = likelihood × prior probability ÷ probability of the evidence.**

### 9.1 Why Bayes' theorem is useful

Suppose an email contains a suspicious link. We want to estimate the probability that it is actually fraudulent.

We need more than the percentage of fraudulent emails that contain suspicious links. We also need to know how common fraud is overall and how often genuine emails contain suspicious links.

This is why Bayes' theorem is useful: it combines the prior probability with evidence.

### 9.2 Law of total probability

The notes use the total probability rule to calculate the overall probability of observing evidence.

If A and not-A are the two possible classes:

$$
P(B)=P(B\mid A)P(A)+P(B\mid A^c)P(A^c)
$$

Here, $A^c$ means that A does not occur.

---

## 10. Class example: detecting fraudulent emails with Bayes' theorem

The handwritten notes give the following assumptions:

| Quantity | Value |
|---|---:|
| Prior probability an email is fraudulent | 1% |
| Prior probability an email is genuine | 99% |
| Probability a fraudulent email has a suspicious link | 90% |
| Probability a genuine email has a suspicious link | 5% |

Let:

- F = email is fraudulent.
- G = email is genuine.
- S = email contains a suspicious link.

Then:

$$
P(F)=0.01
$$

$$
P(G)=0.99
$$

$$
P(S\mid F)=0.90
$$

$$
P(S\mid G)=0.05
$$

We want:

$$
P(F\mid S)
$$

That means: **given that an email has a suspicious link, what is the probability that it is fraudulent?**

### Step 1: Calculate the total probability of a suspicious link

Use the law of total probability:

$$
P(S)=P(S\mid F)P(F)+P(S\mid G)P(G)
$$

Substitute the values:

$$
P(S)=(0.90)(0.01)+(0.05)(0.99)
$$

$$
P(S)=0.009+0.0495=0.0585
$$

### Step 2: Apply Bayes' theorem

$$
P(F\mid S)=\frac{P(S\mid F)P(F)}{P(S)}
$$

$$
P(F\mid S)=\frac{0.90\times0.01}{0.0585}
$$

$$
P(F\mid S)=\frac{0.009}{0.0585}
$$

$$
P(F\mid S)\approx0.1538=15.38\%
$$

<badge color="success">Class example result</badge>

**The probability is approximately 15.38%.**

### 10.1 Why is the result not 90%?

This is an important lesson.

- 90% is $P(S\mid F)$: the probability that a fraudulent email has a suspicious link.
- 15.38% is $P(F\mid S)$: the probability that an email is fraudulent given that it has a suspicious link.

These are not interchangeable.

Fraud is rare in the example: only 1% of all emails are fraudulent. Even though suspicious links are common among fraudulent emails, many genuine emails can also contain suspicious links. The prior probability therefore matters.

![Email fraud probability tree](images/email_fraud_probability_tree.png)

---

## 11. Naive Bayes

At the bottom of the handwritten page, the instructor writes **Naive Bayes** and asks students to read about it.

Naive Bayes is a family of classification algorithms based on Bayes' theorem. It is called *naive* because it makes a simplifying assumption: features are treated as conditionally independent given the class.

For example, an email classifier might use:

- Number of suspicious words
- Number of links
- Number of attachments
- Number of spelling mistakes

The classifier estimates the probability of each class (such as fraud or genuine) given the observed features, then predicts the class with the higher posterior probability.

A simplified classification decision is:

$$
\hat{C}=\arg\max_C P(C\mid X)
$$

Where:

- $C$ is a possible class.
- $X$ represents the observed features.
- $\hat{C}$ is the predicted class.

**Important:** the class page only introduces Naive Bayes and asks students to read about it. The feature-independence explanation above is additional background to help understand that instruction.

---

# Part C — Python practice

## 12. Representing vectors with Python

```python
A = [2, 3]
B = [4, 1]

# Vector addition
addition = [a + b for a, b in zip(A, B)]

# Vector subtraction
subtraction = [a - b for a, b in zip(A, B)]

# Scalar multiplication
scalar_multiplication = [3 * a for a in A]

# Dot product
dot_product = sum(a * b for a, b in zip(A, B))

print("A + B:", addition)
print("A - B:", subtraction)
print("3A:", scalar_multiplication)
print("A . B:", dot_product)
```

Output:

```text
A + B: [6, 4]
A - B: [-2, 2]
3A: [6, 9]
A . B: 11
```

## 13. Calculate cosine similarity with Python

```python
import math

A = [7, 8]
B = [2, 4]

dot_product = sum(a * b for a, b in zip(A, B))

magnitude_A = math.sqrt(sum(a ** 2 for a in A))
magnitude_B = math.sqrt(sum(b ** 2 for b in B))

cosine_similarity = dot_product / (magnitude_A * magnitude_B)

print("Dot product:", dot_product)
print("Magnitude A:", magnitude_A)
print("Magnitude B:", magnitude_B)
print("Cosine similarity:", cosine_similarity)
```

Expected cosine similarity:

```text
Approximately 0.968
```

## 14. Matrix operations with Python

NumPy makes matrix operations straightforward:

```python
import numpy as np

A = np.array([
    [1, 2],
    [3, 4]
])

B = np.array([
    [5, 6],
    [7, 8]
])

print("A + B:")
print(A + B)

print("A - B:")
print(A - B)

print("2A:")
print(2 * A)

print("A multiplied by B:")
print(A @ B)
```

Output:

```text
A + B:
[[ 6  8]
 [10 12]]

A - B:
[[-4 -4]
 [-4 -4]]

2A:
[[2 4]
 [6 8]]

A multiplied by B:
[[19 22]
 [43 50]]
```

Remember:

- `A * B` in NumPy performs element-by-element multiplication for arrays of matching shape.
- `A @ B` performs matrix multiplication.

## 15. Calculate probability with Python

```python
favourable_outcomes = 3
total_outcomes = 6

probability = favourable_outcomes / total_outcomes

print("Probability:", probability)
print("Percentage:", probability * 100, "%")
```

Output:

```text
Probability: 0.5
Percentage: 50.0 %
```

## 16. Calculate Bayes' theorem with Python

```python
p_fraud = 0.01
p_genuine = 0.99

p_suspicious_given_fraud = 0.90
p_suspicious_given_genuine = 0.05

# Total probability of observing a suspicious link
p_suspicious = (
    p_suspicious_given_fraud * p_fraud
    + p_suspicious_given_genuine * p_genuine
)

# Posterior probability: fraud given suspicious link
p_fraud_given_suspicious = (
    p_suspicious_given_fraud * p_fraud
) / p_suspicious

print("P(suspicious):", p_suspicious)
print("P(fraud | suspicious):", p_fraud_given_suspicious)
print("Percentage:", p_fraud_given_suspicious * 100, "%")
```

Output:

```text
P(suspicious): 0.0585
P(fraud | suspicious): 0.15384615384615385
Percentage: 15.384615384615385 %
```

---

# 17. Quick revision sheet

| Topic | Main idea / formula |
|---|---|
| Vector | Ordered collection of numbers |
| Vector magnitude | $\lVert A\rVert=\sqrt{\sum_i a_i^2}$ |
| Vector addition | Add corresponding components |
| Dot product | $A\cdot B=\sum_i a_ib_i$ |
| Cosine similarity | $\frac{A\cdot B}{\lVert A\rVert\lVert B\rVert}$ |
| Matrix | Rectangular arrangement of numbers |
| Matrix addition/subtraction | Element-wise; dimensions must match |
| Matrix multiplication | Inner dimensions must match |
| Eigenvalue/eigenvector | $Av=\lambda v$ |
| Probability | Favourable outcomes / total equally likely outcomes |
| Conditional probability | $P(A\mid B)=\frac{P(A\cap B)}{P(B)}$ |
| Bayes' theorem | $P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}$ |
| Total probability | $P(B)=P(B\mid A)P(A)+P(B\mid A^c)P(A^c)$ |
| Naive Bayes | Probabilistic classifier using Bayes' theorem and a conditional-independence assumption |

---

# 18. Check your understanding

Try answering these questions before checking the answers.

1. What is a vector, and how can an email be represented as a vector?
2. What is the difference between a row vector and a column vector?
3. Calculate the magnitude of $A=[3,4]$.
4. If $A=[2,3]$ and $B=[4,1]$, calculate $A+B$ and $A-B$.
5. Calculate the dot product of $A=[2,3]$ and $B=[4,5]$.
6. What does cosine similarity measure?
7. What does cosine similarity close to 1 indicate?
8. What is the shape of a matrix with 3 rows and 2 columns?
9. Why must matrix dimensions be compatible for matrix multiplication?
10. What does $Av=\lambda v$ mean?
11. What is the probability of rolling an even number on a fair six-sided die?
12. Explain $P(A\mid B)$ in words.
13. What is the difference between $P(A\mid B)$ and $P(B\mid A)$?
14. State Bayes' theorem.
15. In the class email example, why is the posterior probability not 90%?
16. What does the Naive Bayes conditional-independence assumption mean?

### Answers

1. A vector is an ordered list of numerical values; an email can be represented using counts of suspicious words, links, attachments, and spelling mistakes.
2. A row vector is written horizontally; a column vector is written vertically.
3. $\sqrt{3^2+4^2}=5$.
4. $A+B=[6,4]$ and $A-B=[-2,2]$.
5. $(2\times4)+(3\times5)=23$.
6. It measures the similarity of two vectors' directions.
7. Their directions are very similar.
8. $3\times2$.
9. The number of columns in the first matrix must equal the number of rows in the second.
10. Matrix A transforms eigenvector v by scaling it by eigenvalue $\lambda$, without changing its direction.
11. $3/6=0.5=50\%$.
12. The probability of A occurring when B is already known to have occurred.
13. $P(A\mid B)$ conditions on B; $P(B\mid A)$ conditions on A. They are generally different.
14. $P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}$.
15. 90% is the probability of a suspicious link among fraudulent emails, whereas the question asks for the probability of fraud among emails with suspicious links. The 1% prior fraud rate and the genuine-email likelihood must also be considered.
16. Given the class, the model treats the features as independent of one another.

---

## 19. What to remember from the 12 December class

The class connects two mathematical foundations used throughout machine learning:

```text
LINEAR ALGEBRA
    |
    +--> Vectors
    |       |
    |       +--> Addition, subtraction, scalar multiplication
    |       +--> Dot product
    |       +--> Magnitude
    |       +--> Cosine similarity
    |
    +--> Matrices
    |       |
    |       +--> Addition and subtraction
    |       +--> Scalar multiplication
    |       +--> Matrix multiplication
    |
    +--> Eigenvalues and eigenvectors

PROBABILITY
    |
    +--> Basic probability
    |
    +--> Conditional probability
    |
    +--> Total probability
    |
    +--> Bayes' theorem
    |
    +--> Naive Bayes classification
```

**The central takeaway:** linear algebra gives us ways to represent and compare data numerically. Probability gives us ways to reason about uncertainty. Bayes' theorem combines prior knowledge with observed evidence, which is the foundation of probabilistic classification methods such as Naive Bayes.
