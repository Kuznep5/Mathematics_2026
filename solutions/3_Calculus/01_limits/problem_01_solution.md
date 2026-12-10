# Exercise 1. Dominant Terms in a Sequence

## Question

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

### Given

A sequence with general term

$$
a_n=\frac{4n^2-3n+1}{2n^2+5n-7},
$$

considered as the positive integer $n$ tends to infinity.

### Find

The limit of $a_n$ and an explanation of the dominant-term principle.

### Method and steps

**Step 1. Identify the dominant terms.** Both the numerator and denominator are quadratic polynomials. Their highest-degree terms are $4n^2$ and $2n^2$, respectively. For large positive $n$, terms of lower degree are smaller relative to $n^2$.

**Step 2. Divide by the highest power.** Divide every term of the numerator and denominator by $n^2$. This is allowed because $n$ is a positive integer:

$$
a_n=\frac{4-\frac3n+\frac1{n^2}}{2+\frac5n-\frac7{n^2}}.
$$

**Step 3. Take the limit.** Since $1/n\to0$ and $1/n^2\to0$, the denominator tends to the nonzero number $2$. The quotient limit law therefore applies:

$$
\lim_{n\to\infty}a_n=\frac{4-0+0}{2+0-0}=2.
$$

**Step 4. Explain the mechanism.** Factoring $n^2$ out of both polynomials removes a common growth factor. What remains tends to the leading coefficients, $4$ and $2$, while every lower-degree term vanishes after division by $n^2$.

### Verification

Subtract the proposed limit from the general term:

$$
\begin{aligned}
a_n-2
&=\frac{4n^2-3n+1-2(2n^2+5n-7)}{2n^2+5n-7} \\
&=\frac{-13n+15}{2n^2+5n-7}.
\end{aligned}
$$

The numerator has degree $1$ and the denominator degree $2$, so the difference tends to zero. This confirms that $a_n\to2$.

### Answer

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}=2.
$$

## Graphical visualization

![Plot for Exercise 1: Dominant terms in a sequence](figures/problem_01.png)

The discrete points approach the dashed line $y=2$. The graph illustrates, but does not replace, the leading-degree argument.
