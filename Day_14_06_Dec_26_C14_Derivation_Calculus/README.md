# 06 December 2026 — Calculus and Gradient Descent for Machine Learning

> These notes follow the topics and worked examples in the 6 December class PDF. The class moves from derivatives and rate of change to the chain rule, gradients, loss functions, and gradient descent. It then introduces batch, stochastic, and mini-batch gradient descent.

## 1. Why calculus matters in Machine Learning

A machine-learning model has parameters (weights) that affect its predictions. We need to understand how changing a parameter changes the model's output or loss.

Calculus gives us the tools:

- **Derivative:** measures the rate at which one quantity changes when another changes.
- **Partial derivative:** measures change with respect to one variable while other variables are held fixed.
- **Gradient:** collects the partial derivatives of a multivariable function.
- **Gradient descent:** uses the gradient to update model parameters in a direction that reduces loss.

The training idea:

1. Make a prediction.
2. Calculate the prediction error using a loss function.
3. Calculate how the loss changes when a parameter changes.
4. Update the parameter to reduce the loss.
5. Repeat.

---

## 2. Derivative and rate of change

A derivative tells us the **rate of change of Y with respect to X**.

For a function:

$$
y=f(x)
$$

the derivative is:

$$
\frac{dy}{dx}=f'(x)
$$

It describes how quickly `y` changes when `x` changes.

### 2.1 Class example: distance as a function of time

The class uses:

$$
s=t^2
$$

where `s` is distance and `t` is time.

Differentiate with respect to time:

$$
\frac{ds}{dt}=2t
$$

At `t = 3`:

$$
\frac{ds}{dt}=2(3)=6
$$

**Interpretation:** at time `t = 3`, the instantaneous rate of change of `s` with respect to time is 6 distance-units per time-unit.

Do not confuse:

- `s = 9`: the function value at `t = 3`.
- `ds/dt = 6`: the rate at which the function is changing at that point.

### 2.2 Power rule

For:

$$
y=x^n
$$

the derivative is:

$$
\frac{dy}{dx}=nx^{n-1}
$$

Examples:

| Function | Derivative |
|---|---|
| $y=x^2$ | $\frac{dy}{dx}=2x$ |
| $y=x^3$ | $\frac{dy}{dx}=3x^2$ |
| $y=x^4$ | $\frac{dy}{dx}=4x^3$ |

For the class example $y=x^2$:

| $x$ | $y=x^2$ | Derivative $2x$ |
|---:|---:|---:|
| 1 | 1 | 2 |
| 2 | 4 | 4 |
| 3 | 9 | 6 |
| 4 | 16 | 8 |

As positive `x` increases, the function value and its derivative increase.

### 2.3 Visual understanding

The class graph shows the parabola $y=x^2$ and points such as `(1,1)`, `(2,4)`, and `(3,9)`.

![Parabola y equals x squared](images/parabola_y_equals_x_squared.png)

Its derivative is:

$$
\frac{dy}{dx}=2x
$$

![Derivative of x squared](images/derivative_of_x_squared.png)

At `x = 0`, the slope is zero. At `x = 2`, the slope is four. The curve becomes steeper as positive `x` increases.

---

## 3. Partial derivatives and gradients

A function can depend on more than one variable:

$$
f(x,y)=x^2+y^2
$$

To understand the effect of each variable separately, use **partial derivatives**.

With respect to `x`, treat `y` as constant:

$$
\frac{\partial f}{\partial x}=2x
$$

With respect to `y`, treat `x` as constant:

$$
\frac{\partial f}{\partial y}=2y
$$

The **gradient** is the vector of partial derivatives:

$$
\nabla f=
\begin{bmatrix}
\frac{\partial f}{\partial x}\\
\frac{\partial f}{\partial y}
\end{bmatrix}
=
\begin{bmatrix}
2x\\
2y
\end{bmatrix}
$$

At the point `(3, 4)`:

$$
\nabla f(3,4)=
\begin{bmatrix}
6\\
8
\end{bmatrix}
$$

**Interpretation:** at `(3,4)`, the function changes at a rate of 6 in the positive `x` direction and 8 in the positive `y` direction.

### 3.1 What does the gradient mean?

- The gradient points in the direction of steepest increase.
- The negative gradient points in the direction of steepest decrease.
- Gradient descent uses the negative-gradient direction to reduce a loss function.

This is the connection between calculus and model training.

---

## 4. Chain rule

The chain rule is used when one function is inside another function: a **composite function**.

If:

$$
y=f(u), \qquad u=g(x)
$$

then:

$$
\frac{dy}{dx}=\frac{dy}{du}\times\frac{du}{dx}
$$

In words: derivative of the outer function with respect to the inner variable, multiplied by derivative of the inner variable with respect to `x`.

### 4.1 Class example

Given:

$$
y=(3x+2)^2
$$

First identify the inner function:

$$
u=3x+2
$$

Differentiate it:

$$
\frac{du}{dx}=3
$$

Now write the outer function in terms of `u`:

$$
y=u^2
$$

Differentiate:

$$
\frac{dy}{du}=2u
$$

Apply the chain rule:

$$
\frac{dy}{dx}
=
\frac{dy}{du}\times\frac{du}{dx}
=
2u\times 3
$$

Substitute $u=3x+2$:

$$
\frac{dy}{dx}=6(3x+2)
$$

At `x = 2`:

$$
\frac{dy}{dx}=6(3(2)+2)=6(8)=48
$$

**Answer: 48.**

### 4.2 Why is the chain rule important in neural networks?

A neural network is a sequence of function operations:

```text
Input
  |
  v
Hidden layer
  |
  v
Output layer
  |
  v
Loss function
```

The loss depends on the output; the output depends on hidden-layer calculations; and those calculations depend on weights and inputs.

To know how a weight affects the final loss, we apply the chain rule through these connected operations. This is the mathematical basis of **backpropagation**.

---

## 5. Loss function and prediction error

A loss function measures how far a model's prediction is from the actual value.

The class compares actual and predicted values:

| Observation | Actual | Predicted | Error (Actual − Predicted) |
|---:|---:|---:|---:|
| 1 | 100 | 110 | -10 |
| 2 | 200 | 180 | 20 |
| 3 | 300 | 290 | 10 |

The error or residual is:

$$
e_i=y_i-\hat{y}_i
$$

where $y_i$ is the actual value, $\hat{y}_i$ is the predicted value, and $e_i$ is the residual.

### 5.1 Mean Squared Error (MSE)

MSE is the average of squared prediction errors:

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
$$

For the three observations:

$$
MSE=\frac{(-10)^2+(20)^2+(10)^2}{3}
$$

$$
=\frac{100+400+100}{3}
$$

$$
=\frac{600}{3}=200
$$

**MSE = 200.**

Why square the errors?

- Positive and negative errors cannot cancel each other.
- Larger errors receive a larger penalty.
- Squared error is differentiable, making it useful for gradient-based optimization.

---

## 6. Gradient descent

Gradient descent is an optimization algorithm used to find parameter values that reduce a model's loss.

The class update rule is:

$$
\theta_{\text{new}}=
\theta_{\text{old}}-\alpha\frac{dL}{d\theta}
$$

| Symbol | Meaning |
|---|---|
| $\theta$ | Model parameter or weight |
| $L$ | Loss function |
| $\alpha$ | Learning rate |
| $\frac{dL}{d\theta}$ | Derivative of the loss with respect to the parameter |

The algorithm subtracts the gradient because the negative-gradient direction is the direction of steepest local decrease.

### 6.1 Learning rate

The learning rate controls the size of each update.

- A very small learning rate can make learning slow.
- A suitable learning rate can move parameters toward a minimum efficiently.
- A very large learning rate can overshoot the minimum or fail to converge.

### 6.2 Worked example from class

The class defines:

$$
L(w)=(w-5)^2
$$

Differentiate with respect to `w`:

$$
\frac{dL}{dw}=2(w-5)
$$

Given initial weight $w_0=0$ and learning rate $\alpha=0.1$:

$$
w_{\text{new}}=w_{\text{old}}-0.1[2(w_{\text{old}}-5)]
$$

**Iteration 0 → 1**

At $w_0=0$:

$$
\frac{dL}{dw}=2(0-5)=-10
$$

$$
w_1=0-0.1(-10)=1
$$

**Iteration 1 → 2**

At $w_1=1$:

$$
\frac{dL}{dw}=2(1-5)=-8
$$

$$
w_2=1-0.1(-8)=1.8
$$

**Iteration 2 → 3**

At $w_2=1.8$:

$$
\frac{dL}{dw}=2(1.8-5)=-6.4
$$

$$
w_3=1.8-0.1(-6.4)=2.44
$$

The class's sequence:

| Iteration | Weight $w$ | Loss $(w-5)^2$ |
|---:|---:|---:|
| 0 | 0.00 | 25.0000 |
| 1 | 1.00 | 16.0000 |
| 2 | 1.80 | 10.2400 |
| 3 | 2.44 | 6.5536 |

The weight moves closer to `5`, and the loss decreases.

![Gradient descent loss curve](images/gradient_descent_loss.png)

The minimum of this loss function occurs at:

$$
w=5,\qquad L(5)=0
$$

Gradient descent approaches the minimum through repeated updates.

---

## 7. Gradient descent variants

The class introduces three ways to calculate parameter updates from training data.

### 7.1 Batch Gradient Descent (BGD)

- Uses the entire training dataset to calculate the gradient for one update.
- Each update is based on all training examples.
- It can provide a stable gradient, but an update can be computationally expensive for a large dataset.

### 7.2 Stochastic Gradient Descent (SGD)

- Uses one training example to calculate a gradient for an update.
- Updates can happen frequently.
- The path toward the minimum can be noisy because individual examples may point in different directions.

### 7.3 Mini-Batch Gradient Descent (MBGD)

- Uses a small batch of training examples for each update.
- It sits between full-batch and one-example-at-a-time training.
- It balances computational efficiency with less noisy updates than single-example SGD.

| Method | Data used for one update |
|---|---|
| Batch Gradient Descent | Entire training dataset |
| Stochastic Gradient Descent | One training example |
| Mini-Batch Gradient Descent | A small group of training examples |

---

## 8. Convex and non-convex loss landscapes

The final pages introduce curves/landscapes with different shapes.

- **Convex function:** has a bowl-like shape; for a differentiable convex function, a local minimum is also a global minimum.
- **Non-convex function:** may contain multiple local minima, maxima, and saddle points. Finding a global minimum can be more difficult.

A simple convex quadratic example is:

$$
f(x)=x^2
$$

Its graph is a bowl-shaped parabola with one minimum at `x = 0`.

The PDF also shows polynomial expressions such as:

$$
x^4-4x^2
$$

and

$$
3x^3-8x
$$

These expressions can be differentiated to study where their slopes are positive, negative, or zero. The handwritten pages do not show a complete worked optimization solution for them, so no specific minimum is asserted here.

---

## 9. Python practice

These examples reproduce the main mathematical ideas from the class in Python.

### 9.1 Derivative of $y=x^2$

```python
def f(x):
    return x ** 2

def derivative_f(x):
    return 2 * x

x = 3

print("Function value:", f(x))
print("Derivative:", derivative_f(x))
```

Output:

```text
Function value: 9
Derivative: 6
```

### 9.2 Chain rule example

```python
def y(x):
    return (3 * x + 2) ** 2

def derivative_y(x):
    return 6 * (3 * x + 2)

x = 2

print("Function value:", y(x))
print("Derivative:", derivative_y(x))
```

Output:

```text
Function value: 64
Derivative: 48
```

### 9.3 Calculate MSE

```python
actual = [100, 200, 300]
predicted = [110, 180, 290]

errors = []

for actual_value, predicted_value in zip(actual, predicted):
    errors.append(actual_value - predicted_value)

squared_errors = [error ** 2 for error in errors]
mse = sum(squared_errors) / len(squared_errors)

print("Errors:", errors)
print("Squared errors:", squared_errors)
print("MSE:", mse)
```

Output:

```text
Errors: [-10, 20, 10]
Squared errors: [100, 400, 100]
MSE: 200.0
```

### 9.4 Implement the class gradient descent example

```python
learning_rate = 0.1
w = 0

def loss(w):
    return (w - 5) ** 2

def gradient(w):
    return 2 * (w - 5)

for iteration in range(4):
    print(
        f"Iteration {iteration}: "
        f"weight={w:.4f}, loss={loss(w):.4f}"
    )

    w = w - learning_rate * gradient(w)
```

Expected values:

```text
Iteration 0: weight=0.0000, loss=25.0000
Iteration 1: weight=1.0000, loss=16.0000
Iteration 2: weight=1.8000, loss=10.2400
Iteration 3: weight=2.4400, loss=6.5536
```

---

## 10. Quick revision sheet

| Concept | Remember |
|---|---|
| Derivative | Rate of change of one variable with respect to another |
| Power rule | $\frac{d}{dx}x^n=nx^{n-1}$ |
| Partial derivative | Derivative with respect to one variable, holding other variables fixed |
| Gradient | Vector of partial derivatives |
| Chain rule | Derivative of outer function × derivative of inner function |
| Residual | Actual value − predicted value |
| MSE | Average of squared residuals |
| Gradient descent | Update parameters in the negative-gradient direction |
| Learning rate | Controls the update step size |
| Batch GD | Uses all training examples per update |
| SGD | Uses one training example per update |
| Mini-batch GD | Uses a small batch per update |
| Convex function | For a convex function, a local minimum is global |

## 11. Check your understanding

Try answering these without looking at the solutions.

1. What does a derivative tell us?
2. If $y=x^3$, what is $\frac{dy}{dx}$?
3. For $s=t^2$, what is the rate of change at `t = 4`?
4. What is the difference between a function value and its derivative?
5. Find the partial derivatives of $f(x,y)=x^2+y^2$.
6. What is the gradient of that function at `(2, 3)`?
7. Apply the chain rule to $y=(2x+1)^3$.
8. If actual = 50 and predicted = 45, what is the residual?
9. Why does MSE square the errors?
10. What does the learning rate control?
11. Why does gradient descent subtract the gradient?
12. What is the difference between batch, stochastic, and mini-batch gradient descent?
13. What is the key property of a convex function?

### Answers

1. The instantaneous rate of change.
2. $3x^2$.
3. $\frac{ds}{dt}=2t=8$.
4. The function value is the output; the derivative is the slope/rate of change at that input.
5. $\frac{\partial f}{\partial x}=2x$ and $\frac{\partial f}{\partial y}=2y$.
6. $\nabla f(2,3)=[4,6]^T$.
7. $\frac{dy}{dx}=3(2x+1)^2(2)=6(2x+1)^2$.
8. $50-45=5$.
9. To prevent positive and negative errors cancelling and to penalize larger errors more.
10. The size of each parameter update.
11. The negative gradient points in the direction of steepest local decrease.
12. They use all examples, one example, or a small batch per update, respectively.
13. For a convex function, every local minimum is also a global minimum.

---

## 12. What to remember from this class

```text
Derivatives
    |
    v
Rate of change
    |
    v
Partial derivatives and gradients
    |
    v
Chain rule
    |
    v
Loss function (MSE)
    |
    v
Gradient descent
    |
    v
Learning rate and parameter updates
    |
    v
Batch / Stochastic / Mini-Batch Gradient Descent
    |
    v
Convex and non-convex optimization landscapes
```

**The most important connection:** derivatives tell us how the loss changes when a model parameter changes. The gradient combines these derivatives, and gradient descent uses them to update model parameters so that the loss becomes smaller.
