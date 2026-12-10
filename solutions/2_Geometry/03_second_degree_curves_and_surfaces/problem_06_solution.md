# Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substitution of the center into the **original left-hand side** gives a value consistent with the new form.

## Solution

### Given

The general second-degree equation $4x^2+9y^2-16x+18y-11=0$.

### Find

The canonical form, the ellipse's center and semiaxes, and an evaluation of the original polynomial at the center.

### Method and steps

**Step 1. Regroup the terms.** Collect the terms involving each variable:

$$
4(x^2-4x)+9(y^2+2y)-11=0.
$$

**Step 2. Complete the squares.** Since

$$
x^2-4x=(x-2)^2-4,\qquad y^2+2y=(y+1)^2-1,
$$

substitution gives

$$
4\big((x-2)^2-4\big)+9\big((y+1)^2-1\big)-11=0.
$$

Combine the constants:

$$
4(x-2)^2+9(y+1)^2-16-9-11=0.
$$

Consequently,

$$
4(x-2)^2+9(y+1)^2=36.
$$

Divide by $36$:

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

**Step 3. Read the geometry.** The ellipse is centered at $C=(2,-1)$, with horizontal semiaxis $a=3$ and vertical semiaxis $b=2$. Its horizontal vertices are $(-1,-1)$ and $(5,-1)$; its vertical co-vertices are $(2,1)$ and $(2,-3)$. The major axis is parallel to $Ox$.

**Step 4. Evaluate the original polynomial at the center.** Let $f(x,y)=4x^2+9y^2-16x+18y-11$. Then

$$
\begin{aligned}
f(2,-1)&=4\cdot4+9\cdot1-16\cdot2+18(-1)-11 \\
&=16+9-32-18-11=-36.
\end{aligned}
$$

In completed-square form, the original polynomial is

$$
f(x,y)=4(x-2)^2+9(y+1)^2-36.
$$

At the center, both squares are zero, so $f(2,-1)=-36$, exactly as above. The center need not lie on the ellipse: the curve consists of points where $f=0$, not where the squared terms are both zero.

**Step 5. Verify an actual point of the ellipse.** The vertex $(5,-1)$ satisfies $4(5-2)^2+9(-1+1)^2=36$. In the original expression, $f(5,-1)=100+9-80-18-11=0$.

### Answer

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
$$

Center $(2,-1)$, semiaxes $3$ and $2$; original polynomial at the center equals $-36$.

## Geometric visualization

![Exact geometric visualization for Exercise 6](figures/problem_06.png)

Completing the square translates the ellipse to $(2,-1)$ without rotating its axes.
