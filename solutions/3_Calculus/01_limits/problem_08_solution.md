# Exercise 8. A Square Root in a Function Limit

## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

### Given

The function

$$
f(x)=\frac{\sqrt{x}-2}{x-4},\qquad x\ge0,\quad x\neq4.
$$

### Find

The two-sided limit as $x\to4$ and the connection with conjugation in the sequence limit from Exercise 3.

### Method and steps

**Step 1. Identify the indeterminate form.** Both $\sqrt{x}-2$ and $x-4$ approach zero as $x\to4$. Direct substitution gives $0/0$, so algebraic simplification is needed.

**Step 2. Rationalize the numerator.** Multiply numerator and denominator by $\sqrt{x}+2$, which is nonzero near $x=4$:

$$
\begin{aligned}
f(x)
&=\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} \\
&=\frac{x-4}{(x-4)(\sqrt{x}+2)}.
\end{aligned}
$$

Since $x\neq4$, cancel the factor $x-4$:

$$
f(x)=\frac1{\sqrt{x}+2}.
$$

**Step 3. Evaluate the limit.** The new denominator is continuous and tends to $4$, so

$$
\lim_{x\to4}f(x)=\frac1{\sqrt4+2}=\frac14.
$$

**Step 4. Compare with Exercise 3.** In both exercises, multiplying by the conjugate uses the identity $(p-q)(p+q)=p^2-q^2$ to eliminate an indeterminate expression. Exercise 3 changes a difference of two unbounded terms into a manageable quotient; the present exercise cancels a common factor arising from a $0/0$ expression near a finite point.

### Verification and interpretation

The simplified expression $1/(\sqrt{x}+2)$ is positive and approaches $1/4$ from both sides of $x=4$ within the real domain. The original expression is undefined at $4$, but this does not affect its limit.

### Answer

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}=\frac14.
$$

## Graphical visualization

![Plot for Exercise 8: Rationalizing a square-root limit](figures/problem_08.png)

The empty circle marks the excluded point $(4,1/4)$. Rationalization shows that nearby function values follow the smooth displayed curve.
