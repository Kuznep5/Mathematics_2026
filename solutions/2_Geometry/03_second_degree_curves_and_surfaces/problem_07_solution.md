# Exercise 7. Classifying a Second-Degree Equation

## Question

Classify the object represented by **each** equation:

1. $4x^2+9y^2=36$;
2. $x^2-y^2=1$;
3. $x^2-4y=0$;
4. $x^2+y^2+1=0$.

For the fourth equation, explain explicitly why it has no real points.

## Solution

### Given

Four second-degree equations in two real coordinates $x$ and $y$.

### Find

The geometric type of every real solution set and a justification of why the fourth set is empty.

### Method and steps

**Step 1. Classify the first equation.** Dividing by $36$ gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1.
$$

This is an ellipse centered at $(0,0)$, with semiaxes $3$ horizontally and $2$ vertically. The four axis intercepts $(\pm3,0)$ and $(0,\pm2)$ provide a straightforward geometric check. Both squared terms are positive and occur with unequal coefficients, so it is not a circle.

**Step 2. Classify the second equation.** The equation

$$
x^2-y^2=1
$$

is already in the canonical hyperbola form $x^2/1-y^2/1=1$. Its center is $(0,0)$, its branches open left and right, its vertices are $(\pm1,0)$, and its asymptotes are $y=\pm x$. Opposite signs of the squared terms distinguish it from an ellipse.

**Step 3. Classify the third equation.** Rearrangement gives

$$
x^2=4y.
$$

This is a parabola with vertex $(0,0)$, axis $x=0$ and upward opening. In the form $x^2=4py$, it has $p=1$ and focus $(0,1)$. Only $x$ is squared, which identifies the parabola. The equation also shows $y=x^2/4\ge0$.

**Step 4. Check whether the fourth equation has real points.** From

$$
x^2+y^2+1=0
$$

we would need

$$
x^2+y^2=-1.
$$

For real $x,y$, both squares are nonnegative and their sum satisfies $x^2+y^2\ge0$. It can never equal $-1$. Thus the fourth equation defines the empty set in $\mathbb R^2$, not a real circle of positive radius.

### Answer

1. Ellipse, center $(0,0)$, semiaxes $3$ and $2$.
2. Hyperbola, vertices $(\pm1,0)$, asymptotes $y=\pm x$.
3. Upward-opening parabola $y=x^2/4$.
4. No real points (empty real solution set).

## Geometric visualization

![Exact geometric visualization for Exercise 7](figures/problem_07.png)

The first three equations give an ellipse, hyperbola, and parabola; the last has no real points.
