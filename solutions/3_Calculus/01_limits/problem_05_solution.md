# Exercise 5. The Classical Limit Leading to the Number e

## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the limit. Explain why a few values do not constitute a proof.

## Solution

### Given

The sequence

$$
a_n=\left(1+\frac1n\right)^n,\qquad n=1,2,3,\ldots
$$

### Find

The limit, numerical values of selected terms, and an explanation of the distinction between numerical observation and proof.

### Method and steps

**Step 1. Calculate representative terms.** Evaluate the expression for increasing positive integers.

| $n$ | $a_n=(1+1/n)^n$ (approx.) |
|---:|---:|
| $1$ | $2.000000$ |
| $2$ | $2.250000$ |
| $5$ | $2.488320$ |
| $10$ | $2.593742$ |
| $100$ | $2.704814$ |
| $1000$ | $2.716924$ |

The values increase and appear to approach a number near $2.71828$.

**Step 2. Recognize the classical limit.** The number $e$ can be characterized by the defining limit

$$
e=\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Consequently, the required value is $e\approx2.718281828\ldots$.

**Step 3. Explain why the sequence actually converges.** By the binomial theorem,

$$
a_n=\sum_{k=0}^{n}\frac1{k!}\prod_{j=0}^{k-1}\left(1-\frac jn\right).
$$

For any fixed $k$, each factor $1-j/n$ is nonnegative when $n\ge k$, and increases as $n$ increases. Comparing the positive terms common to $a_n$ and $a_{n+1}$ and noting that $a_{n+1}$ has an additional positive term shows that $a_{n+1}>a_n$. Thus the sequence is increasing.

Every factor in the product is at most $1$, so

$$
a_n\le\sum_{k=0}^{n}\frac1{k!}.
$$

For $k\ge2$, the elementary bound $k!\ge2^{k-1}$ gives

$$
\begin{aligned}
a_n&\le2+\sum_{k=2}^{\infty}\frac1{k!} \\
&\le2+\sum_{k=2}^{\infty}\frac1{2^{k-1}} \\
&=2+1=3.
\end{aligned}
$$

Therefore $a_n$ is increasing and bounded above, so it converges by the monotone convergence theorem for real sequences. Its limit is the classical constant $e$ identified in Step 2.

**Step 4. Distinguish observation from proof.** A finite table cannot control all remaining values of an infinite sequence. Many different sequences can agree on the first thousand terms but behave differently afterward. The convergence argument uses inequalities valid for every positive integer $n$, not just the sampled values.

### Answer

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n=e\approx2.718281828.
$$

Numerical terms illustrate this limit, while monotonicity and boundedness establish convergence.

## Graphical visualization

![Plot for Exercise 5: Approaching Euler’s number](figures/problem_05.png)

The sampled sequence terms rise toward the dashed line $y=e$. Their agreement with the limit is numerical evidence, while the convergence proof is given above.
