# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

### Given

The sequence $a_n=\sqrt{n^2+5n}-n$ for positive integers $n$.

### Find

Its finite limit and the reason that conjugation is useful.

### Method and steps

**Step 1. Identify the indeterminate form.** Both $\sqrt{n^2+5n}$ and $n$ tend to positive infinity. Their difference therefore has the indeterminate form $\infty-\infty$; simply subtracting the individual limits is not valid.

**Step 2. Multiply by the conjugate.** For $n>0$, the conjugate $\sqrt{n^2+5n}+n$ is positive. Multiplying by $1$ in the form of the conjugate divided by itself gives

$$
\begin{aligned}
a_n
&=\frac{(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)}{\sqrt{n^2+5n}+n} \\
&=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\
&=\frac{5n}{\sqrt{n^2+5n}+n}.
\end{aligned}
$$

**Step 3. Extract the common power.** Because $n>0$, one has $\sqrt{n^2+5n}=n\sqrt{1+5/n}$. Divide the last expression by $n$:

$$
a_n=\frac5{\sqrt{1+\frac5n}+1}.
$$

**Step 4. Evaluate the limit.** The denominator tends to $\sqrt1+1=2$, so

$$
\lim_{n\to\infty}a_n=\frac5{1+1}=\frac52.
$$

### Verification and explanation

The cancellation in Step 2 follows from the difference-of-squares identity $(p-q)(p+q)=p^2-q^2$. It replaces a difference of two large numbers with a quotient for which the limit laws apply. In particular, the equivalent expression has a denominator approaching a nonzero constant after scaling; hence the indeterminate form is removed.

The original term is positive for $n>0$, consistent with the positive limit $5/2$.

### Answer

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac52.
$$

## Graphical visualization

![Plot for Exercise 3: Conjugation removes cancellation](figures/problem_03.png)

The terms approach the horizontal line $y=5/2$ from below. The logarithmic index scale makes the slow approach visible; rationalization gives the exact limit.
