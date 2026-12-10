# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Question

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from the integer index $n$ to a real variable $x$, and what remains the same.

## Solution

### Given

The rational function

$$
f(x)=\frac{3x^2-x+1}{5x^2+4x-2}
$$

and the limit as the real variable $x$ tends to positive infinity.

### Find

The limit and the comparison with the corresponding sequence-limit method.

### Method and steps

**Step 1. Identify the highest degrees.** Both the numerator and denominator are quadratic. Their leading terms are $3x^2$ and $5x^2$.

**Step 2. Divide by $x^2$.** For sufficiently large positive $x$, $x\neq0$. Divide numerator and denominator by $x^2$:

$$
f(x)=\frac{3-\frac1x+\frac1{x^2}}{5+\frac4x-\frac2{x^2}}.
$$

**Step 3. Take the limit.** As $x\to+\infty$, both $1/x$ and $1/x^2$ approach zero. The denominator tends to $5\neq0$, so

$$
\lim_{x\to\infty}f(x)=\frac{3-0+0}{5+0-0}=\frac35.
$$

**Step 4. Compare with Exercise 1.** In Exercise 1, the index $n$ was restricted to positive integers; here $x$ takes arbitrary sufficiently large real values. The allowable arguments have changed, but the algebraic steps and the dominant-term reasoning are identical. In both settings, division by the highest common power removes lower-order terms and leaves a quotient of leading coefficients.

### Verification

Subtract the proposed limiting value:

$$
\begin{aligned}
f(x)-\frac35
&=\frac{5(3x^2-x+1)-3(5x^2+4x-2)}{5(5x^2+4x-2)} \\
&=\frac{-17x+11}{5(5x^2+4x-2)}.
\end{aligned}
$$

The numerator grows only linearly while the denominator grows quadratically. Hence this difference tends to zero, confirming the result.

### Answer

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}=\frac35.
$$

## Graphical visualization

![Plot for Exercise 6: A function limit at infinity](figures/problem_06.png)

As the real variable grows, the function approaches the horizontal line $y=3/5$; the limit follows from dividing numerator and denominator by $x^2$.
