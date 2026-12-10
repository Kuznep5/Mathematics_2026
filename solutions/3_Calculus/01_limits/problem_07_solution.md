# Exercise 7. Limit at a Point and Canceling a Factor

## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

### Given

The function

$$
f(x)=\frac{x^2-4x+3}{x-3},\qquad x\neq3.
$$

### Find

The two-sided limit at $x=3$ and an explanation of why the function need not be defined there.

### Method and steps

**Step 1. Check direct substitution.** Substitution gives zero in both numerator and denominator, producing $0/0$. This is an indeterminate form, not a valid numerical result.

**Step 2. Factor the numerator.** Find two numbers whose product is $3$ and whose sum is $-4$, namely $-1$ and $-3$. Therefore

$$
x^2-4x+3=(x-1)(x-3).
$$

**Step 3. Cancel the common factor.** For $x\neq3$,

$$
\frac{x^2-4x+3}{x-3}=\frac{(x-1)(x-3)}{x-3}=x-1.
$$

The cancellation is legitimate only at arguments in the original domain, but those are exactly the arguments used to approach $3$.

**Step 4. Evaluate the limit.** The simpler expression is continuous at $3$, so

$$
\lim_{x\to3}f(x)=\lim_{x\to3}(x-1)=3-1=2.
$$

### Verification and interpretation

Approaching $3$ from either side gives the same result because $x-1\to2$ for both $x<3$ and $x>3$. The original function is undefined at $x=3$, but a limit depends on values at points **near** the limit point, not at the point itself.

Geometrically, the graph agrees with the straight line $y=x-1$ except for a missing point (a hole) at $(3,2)$. Defining $f(3)=2$ would fill the hole without changing the limit.

### Answer

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=2.
$$

The function value at $x=3$ is not required for this limit to exist.

## Graphical visualization

![Plot for Exercise 7: A removable discontinuity](figures/problem_07.png)

The unfilled circle at $(3,2)$ marks the missing function value. Values on both sides approach the same height $2$.
