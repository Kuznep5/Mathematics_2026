# Exercise 3. Ellipse

## Question

For

$$
\frac{x^2}{25}+\frac{y^2}{9}=1,
$$

find the semiaxis lengths and intercepts with both coordinate axes. Make a sketch and explain which axis is longer and how the denominators show this.

## Solution

### Given

The ellipse equation $x^2/25+y^2/9=1$.

### Find

The two semiaxes, all coordinate-axis intercepts, its orientation, and data for an accurate sketch.

### Method and steps

**Step 1. Compare with canonical form.** The standard axis-aligned ellipse is

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1.
$$

In the given equation, $a^2=25$ and $b^2=9$. Hence $a=5$ in the $x$ direction and $b=3$ in the $y$ direction. The center is the origin because no translations appear.

**Step 2. Find the intersections with the $x$-axis.** Setting $y=0$ gives

$$
\frac{x^2}{25}=1\quad\Rightarrow\quad x=\pm5.
$$

Thus the horizontal vertices and $x$-intercepts are $(5,0)$ and $(-5,0)$.

**Step 3. Find the intersections with the $y$-axis.** Setting $x=0$ gives

$$
\frac{y^2}{9}=1\quad\Rightarrow\quad y=\pm3.
$$

Thus the vertical co-vertices and $y$-intercepts are $(0,3)$ and $(0,-3)$.

**Step 4. Explain the orientation and scale.** The denominator $25$ under $x^2$ is larger than $9$ under $y^2$. Therefore the equation permits a larger maximum absolute $x$-coordinate than $y$-coordinate. The ellipse is stretched along the horizontal axis; its major-axis length is $2a=10$, and its minor-axis length is $2b=6$.

**Step 5. Check an intercept and give a plotting parameterization.** At $(5,0)$, the left-hand side is $25/25+0=1$. An exact parameterization for a sketch is

$$
x=5\cos\theta,\qquad y=3\sin\theta,\qquad 0\le\theta<2\pi.
$$

Substituting gives $\cos^2\theta+\sin^2\theta=1$, so every parameter value produces a point on the ellipse.

### Answer

Center $(0,0)$; semiaxes $5$ (horizontal) and $3$ (vertical); intercepts $(\pm5,0)$ and $(0,\pm3)$. The longer axis is $Ox$.

## Geometric visualization

![Exact geometric visualization for Exercise 3](figures/problem_03.png)

The horizontal and vertical semiaxes have lengths $5$ and $3$, respectively.
