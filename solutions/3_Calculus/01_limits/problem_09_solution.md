# Exercise 9. One-Sided Limits and an Asymptote

## Question

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

### Given

The function $f(x)=1/(x-2)$, defined for all real $x$ except $x=2$.

### Find

The left-hand and right-hand limits at $2$, the existence of the two-sided limit, and the graphical meaning of the asymptote.

### Method and steps

**Step 1. Approach from the left.** When $x<2$, the denominator $x-2$ is negative. As $x\to2^-$, its magnitude decreases toward zero, so the reciprocal becomes negative with arbitrarily large magnitude:

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty.
$$

**Step 2. Approach from the right.** When $x>2$, the denominator $x-2$ is positive. As $x\to2^+$, the positive denominator approaches zero, and its reciprocal increases without bound:

$$
\lim_{x\to2^+}\frac1{x-2}=+\infty.
$$

**Step 3. Decide whether the two-sided limit exists.** A finite two-sided limit requires both one-sided limits to exist as real numbers and agree. Here the two sides diverge with opposite signs. Therefore $\lim_{x\to2}f(x)$ does not exist, even as a common extended-real limit.

**Step 4. Prepare and interpret the graph.** The following values show the two branches near $x=2$:

| $x$ | $f(x)=1/(x-2)$ |
|---:|---:|
| $1.50$ | $-2$ |
| $1.90$ | $-10$ |
| $1.99$ | $-100$ |
| $2.01$ | $100$ |
| $2.10$ | $10$ |
| $2.50$ | $2$ |

For a sketch, draw the dashed vertical line $x=2$. Place a branch **below** the $x$-axis on the left of that line; it falls toward negative infinity as it approaches the line. Place the other branch **above** the $x$-axis on the right; it rises toward positive infinity as it approaches the line. At points far from $x=2$, both branches approach the $x$-axis.

**Step 5. Identify asymptotes.** The unbounded one-sided behavior makes

$$
x=2
$$

a **vertical asymptote**. Additionally, because $1/(x-2)\to0$ as $x\to\pm\infty$, the graph has the horizontal asymptote $y=0$. The latter observation helps establish the overall shape of the sketch.

### Answer

$$
\lim_{x\to2^-}\frac1{x-2}=-\infty,
\qquad
\lim_{x\to2^+}\frac1{x-2}=+\infty.
$$

The two-sided limit does not exist. The vertical asymptote is $x=2$.

## Graphical visualization

![Plot for Exercise 9: One-sided limits near an asymptote](figures/problem_09.png)

The dashed line $x=2$ is the vertical asymptote. The left branch diverges downward and the right branch upward, so a two-sided limit does not exist.
