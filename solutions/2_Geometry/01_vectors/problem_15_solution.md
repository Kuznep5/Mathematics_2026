# Exercise 15. Comparing Directions Using the Cosine of the Angle

## Question

Given

$$
a=(1,2,1), \qquad b=(2,4,2), \qquad c=(2,0,3).
$$

For each pair of vectors, compute

$$
\frac{u\cdot v}{\|u\|\,\|v\|}.
$$

Order the pairs by increasing angle between the vectors. Explain why the value for $a$ and $b$ is $1$ even though the vectors have different lengths.

## Solution

### Given

Three nonzero vectors $a=(1,2,1)$, $b=(2,4,2)$, and $c=(2,0,3)$.

### Find

The normalized dot product for every pair $(a,b)$, $(a,c)$, and $(b,c)$; their order by increasing angle; and a geometric explanation of the value for $(a,b)$.

### Method and steps

**Step 1. Recall the angle formula.** For two nonzero vectors $u$ and $v$, their normalized dot product equals the cosine of the angle between them:

$$
\cos\theta=\frac{u\cdot v}{\|u\|\,\|v\|}.
$$

Because the denominator accounts for their lengths, this expression depends only on the directions of the vectors.

**Step 2. Find the lengths.** For a three-dimensional vector $u=(u_1,u_2,u_3)$, its length is $\|u\|=\sqrt{u_1^2+u_2^2+u_3^2}$. Apply this to all three vectors:

$$
\begin{aligned}
\|a\| &=\sqrt{1^2+2^2+1^2}=\sqrt6, \\
\|b\| &=\sqrt{2^2+4^2+2^2}=\sqrt{24}=2\sqrt6, \\
\|c\| &=\sqrt{2^2+0^2+3^2}=\sqrt{13}.
\end{aligned}
$$

**Step 3. Compute the normalized dot product for $(a,b)$.**

$$
\begin{aligned}
a\cdot b &=1\cdot2+2\cdot4+1\cdot2=2+8+2=12, \\
\frac{a\cdot b}{\|a\|\,\|b\|} &=\frac{12}{\sqrt6\cdot2\sqrt6}=\frac{12}{12}=1.
\end{aligned}
$$

Thus $\cos\theta_{ab}=1$, so $\theta_{ab}=0^\circ$.

**Step 4. Compute the normalized dot product for $(a,c)$.**

$$
\begin{aligned}
a\cdot c &=1\cdot2+2\cdot0+1\cdot3=2+0+3=5, \\
\frac{a\cdot c}{\|a\|\,\|c\|} &=\frac{5}{\sqrt6\cdot\sqrt{13}}=\frac5{\sqrt{78}}.
\end{aligned}
$$

Therefore $\theta_{ac}=\arccos\left(\frac5{\sqrt{78}}\right)$.

**Step 5. Compute the normalized dot product for $(b,c)$.**

$$
\begin{aligned}
b\cdot c &=2\cdot2+4\cdot0+2\cdot3=4+0+6=10, \\
\frac{b\cdot c}{\|b\|\,\|c\|} &=\frac{10}{2\sqrt6\cdot\sqrt{13}}=\frac5{\sqrt{78}}.
\end{aligned}
$$

Consequently $\theta_{bc}=\arccos\left(\frac5{\sqrt{78}}\right)=\theta_{ac}$.

**Step 6. Order the angles.** On the interval from $0^\circ$ to $180^\circ$, the cosine decreases as the angle increases. Here $1>\frac5{\sqrt{78}}$, so the angle with cosine $1$ is the smallest, while the other two angles are equal:

$$
\theta_{ab}=0^\circ<\theta_{ac}=\theta_{bc}.
$$

The two equal nonzero angles are approximately $55.52^\circ$ each.

### Verification and geometric meaning

The vectors $a$ and $b$ satisfy

$$
b=2a=2(1,2,1)=(2,4,2).
$$

Multiplication by the positive number $2$ doubles the length but leaves the direction unchanged. Therefore $a$ and $b$ point in exactly the same direction, and the angle between them is $0^\circ$. This explains why their normalized dot product is $\cos0^\circ=1$ despite the difference in length.

It also explains the equality $\theta_{ac}=\theta_{bc}$: the directions of $a$ and $b$ are identical, so each makes the same angle with $c$.

### Answer

$$
\begin{aligned}
\frac{a\cdot b}{\|a\|\,\|b\|} &=1, \\
\frac{a\cdot c}{\|a\|\,\|c\|} &=\frac5{\sqrt{78}}, \\
\frac{b\cdot c}{\|b\|\,\|c\|} &=\frac5{\sqrt{78}}.
\end{aligned}
$$

The increasing-angle order is **$(a,b)$ first, then $(a,c)$ and $(b,c)$ tied**.

## Geometric visualization

![Geometric visualization for Exercise 15](figures/problem_15.png)

The picture is drawn in an orthonormal coordinate system within the plane spanned by $a$ and $c$. This keeps vector lengths and angles exact. Vectors $a$ and $b=2a$ lie on the same ray, and both make the same angle with $c$.
