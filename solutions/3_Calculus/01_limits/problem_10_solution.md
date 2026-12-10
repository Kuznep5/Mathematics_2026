# Exercise 10. Continuity of a Piecewise Function

## Question

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1, & x<2, \\
x^2-1, & x\ge2.
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

### Given

A real parameter $a$ and the piecewise function from the question. The rule $ax+1$ applies to $x<2$, while $x^2-1$ applies to $x\ge2$.

### Find

All values of $a$ making $f$ continuous at $x=2$, with explicit one-sided limits and $f(2)$.

### Method and steps

**Step 1. Recall the continuity condition.** A function is continuous at $x=2$ if its limit there exists and equals its value at $2$:

$$
\lim_{x\to2^-}f(x)=\lim_{x\to2^+}f(x)=f(2).
$$

**Step 2. Calculate the left-hand limit.** For $x<2$, use $f(x)=ax+1$. This expression is continuous in $x$, so

$$
\lim_{x\to2^-}f(x)=2a+1.
$$

**Step 3. Calculate the right-hand limit.** For $x\ge2$, use $f(x)=x^2-1$. Thus

$$
\lim_{x\to2^+}f(x)=2^2-1=3.
$$

**Step 4. Evaluate the actual function value.** The second branch includes the equality $x=2$. Therefore

$$
f(2)=2^2-1=3.
$$

**Step 5. Impose continuity and solve.** All three quantities agree precisely when the left-hand limit equals $3$:

$$
2a+1=3\quad\Longrightarrow\quad2a=2\quad\Longrightarrow\quad a=1.
$$

### Verification

For $a=1$, the function becomes

$$
f(x)=
\begin{cases}
x+1, & x<2, \\
x^2-1, & x\ge2.
\end{cases}
$$

Its left-hand limit, right-hand limit, and value at the joining point are

$$
\lim_{x\to2^-}f(x)=3,\qquad
\lim_{x\to2^+}f(x)=3,\qquad
f(2)=3.
$$

Thus the limit exists, equals the function value, and the function is continuous at $x=2$. If $a\neq1$, the left-hand limit differs from $3$, so continuity fails.

### Answer

$$
a=1.
$$

For this value, both one-sided limits and the function value are equal to $3$.

## Graphical visualization

![Plot for Exercise 10: Matching two branches continuously](figures/problem_10.png)

The two branches meet at the filled point $(2,3)$ when $a=1$. Both one-sided limits agree with the function value there.
