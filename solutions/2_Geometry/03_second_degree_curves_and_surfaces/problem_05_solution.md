# Exercise 5. Hyperbola and Asymptotes

## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis and the asymptotes. Make a sketch and explain why these lines describe the curve far from its center.

## Solution

### Given

The hyperbola $x^2/16-y^2/9=1$.

### Find

Its $x$-intercepts, asymptote equations, qualitative branches and the large-distance interpretation of the asymptotes.

### Method and steps

**Step 1. Identify the standard form.** The equation matches

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

with $a=4$, $b=3$, and center $(0,0)$. The positive $x^2$ term shows that the transverse axis is horizontal. Consequently, the hyperbola has left and right branches.

**Step 2. Find the intercepts with the $x$-axis.** Set $y=0$:

$$
\frac{x^2}{16}=1\quad\Rightarrow\quad x=\pm4.
$$

Therefore the vertices and $x$-intercepts are $(4,0)$ and $(-4,0)$. There are no $y$-intercepts: setting $x=0$ would require $-y^2/9=1$, impossible for real $y$.

**Step 3. Derive the asymptotes.** Replace the constant $1$ in the equation by $0$ to obtain the leading homogeneous quadratic equation:

$$
\frac{x^2}{16}-\frac{y^2}{9}=0.
$$

Equivalently, $y^2=(9/16)x^2$, which factors into two straight lines:

$$
y=\frac34x,\qquad y=-\frac34x.
$$

**Step 4. Explain the distant behavior.** Solve explicitly for $y$:

$$
y=\pm\frac34\sqrt{x^2-16},\qquad |x|\ge4.
$$

For $|x|$ much larger than $4$, the ratio

$$
\frac{\sqrt{x^2-16}}{|x|}=\sqrt{1-\frac{16}{x^2}}
$$

approaches $1$. In fact, the difference between $|x|$ and $\sqrt{x^2-16}$ tends to zero since it equals $16/(|x|+\sqrt{x^2-16})$. Thus the branch heights approach those of the straight lines $y=\pm(3/4)x$ as $|x|\to\infty$. The asymptotes do not coincide with the hyperbola at any finite point: substituting their equations into the original left-hand side gives $0$, not $1$.

### Answer

The $x$-intercepts are $(\pm4,0)$, and the two asymptotes are $y=\pm3x/4$. The hyperbola has branches opening right and left.

## Geometric visualization

![Exact geometric visualization for Exercise 5](figures/problem_05.png)

Both branches of the hyperbola approach the dashed lines $y=\pm3x/4$.
