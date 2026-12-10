# Exercise 2. Different Growth Rates

## Question

Compute both limits:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

### Given

The two rational sequences

$$
a_n=\frac{3n+1}{n^2+4},\qquad b_n=\frac{2n^3-n}{5n^2+1}.
$$

### Find

Both limits, a comparison of their behavior, and the general degree rule.

### Method and steps

**Step 1. Evaluate the first limit.** Here the numerator has degree $1$ and the denominator degree $2$. Divide both by $n^2$:

$$
\frac{3n+1}{n^2+4}=\frac{\frac3n+\frac1{n^2}}{1+\frac4{n^2}}.
$$

The numerator approaches zero and the denominator approaches $1$. Hence

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0.
$$

**Step 2. Evaluate the second limit.** Here the numerator has degree $3$ and the denominator degree $2$. Dividing by $n^2$ gives

$$
\frac{2n^3-n}{5n^2+1}=\frac{2n-\frac1n}{5+\frac1{n^2}}.
$$

The numerator grows to positive infinity, while the denominator tends to the positive number $5$. Therefore the quotient grows without bound:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty.
$$

**Step 3. Justify the growth rate.** Divide the second sequence by $n$ to isolate its leading behavior:

$$
\frac{b_n}{n}=\frac{2-\frac1{n^2}}{5+\frac1{n^2}}\longrightarrow\frac25>0.
$$

Thus $b_n$ is asymptotically proportional to $\frac25n$ and cannot approach a finite limit.

**Step 4. State the general observation.** For a quotient of nonzero polynomials $P(n)/Q(n)$ as $n\to\infty$:

- If $\deg P<\deg Q$, the quotient tends to $0$.
- If $\deg P=\deg Q$, it tends to the ratio of leading coefficients.
- If $\deg P>\deg Q$, its magnitude grows without bound; the sign is determined by the leading coefficients for sufficiently large positive $n$.

### Answer

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}=0,
\qquad
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}=+\infty.
$$

The denominator dominates in the first case, whereas the numerator dominates in the second.

## Graphical visualization

![Plot for Exercise 2: Two different growth rates](figures/problem_02.png)

The left panel approaches $0$, while the right panel grows close to the line $2n/5$. These are the two polynomial-degree cases proved above.
