# Exercise 4. Powers and Oscillation

## Question

Analyze the four sequences

$$
\left(\frac23\right)^n,\qquad
\left(\frac32\right)^n,\qquad
(-1)^n,\qquad
\frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify the answer.

## Solution

### Given

Four sequences indexed by positive integers $n$, involving geometric powers and alternating signs.

### Find

Whether each sequence converges, diverges to infinity, or oscillates without a limit, with justification.

### Method and steps

**Step 1. A geometric sequence with ratio less than one.** Since $0<2/3<1$, successive powers become smaller and remain positive. The standard geometric-sequence limit gives

$$
\lim_{n\to\infty}\left(\frac23\right)^n=0.
$$

This sequence converges to zero (and decreases monotonically).

**Step 2. A geometric sequence with ratio greater than one.** Since $3/2>1$, every multiplication increases the positive term by a fixed factor. Hence

$$
\lim_{n\to\infty}\left(\frac32\right)^n=+\infty.
$$

The sequence is unbounded and has no finite limit.

**Step 3. An alternating sequence with constant amplitude.** The parity of the index determines the value:

$$
(-1)^{2k}=1,\qquad (-1)^{2k+1}=-1.
$$

The even-indexed subsequence converges to $1$, while the odd-indexed subsequence converges to $-1$. A convergent sequence cannot have subsequences with different limits. Therefore $(-1)^n$ does not converge.

**Step 4. An alternating sequence with decreasing amplitude.** Although the sign changes, the absolute value tends to zero:

$$
\left|\frac{(-1)^n}{n}\right|=\frac1n\longrightarrow0.
$$

Equivalently, for every positive $n$,

$$
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n.
$$

Both bounding sequences tend to zero. By the squeeze theorem,

$$
\lim_{n\to\infty}\frac{(-1)^n}{n}=0.
$$

### Verification and interpretation

The difference between Steps 3 and 4 is **amplitude**. Both sequences oscillate between positive and negative values. In $(-1)^n$, the amplitude stays equal to $1$, preventing convergence. In $(-1)^n/n$, the amplitude shrinks to zero, forcing convergence despite the sign changes.

### Answer

| Sequence | Behavior | Limit |
|---|---|---|
| $(2/3)^n$ | Positive, decreasing, convergent | $0$ |
| $(3/2)^n$ | Positive, increasing, unbounded | $+\infty$ |
| $(-1)^n$ | Oscillates between $1$ and $-1$ | Does not exist |
| $(-1)^n/n$ | Alternating with decreasing amplitude | $0$ |

## Graphical visualization

![Plot for Exercise 4: Powers and oscillation](figures/problem_04.png)

The first sequence shrinks to zero, the second is unbounded, the third alternates forever between $1$ and $-1$, and the fourth alternates inside the shrinking envelopes $\pm1/n$.
