# Exercise 2. Circle by Completing the Square

## Question

Reduce

$$
x^2+y^2-6x+4y-3=0
$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into **both** the original and canonical equations.

## Solution

### Given

The equation $x^2+y^2-6x+4y-3=0$.

### Find

Its canonical form, the center and radius, and two explicit points verified in both equations.

### Method and steps

**Step 1. Group the terms by coordinate.** Move the constant to the right:

$$
(x^2-6x)+(y^2+4y)=3.
$$

**Step 2. Complete both squares.** The first parenthesis needs $9$, and the second needs $4$. Add those values to both sides:

$$
(x^2-6x+9)+(y^2+4y+4)=3+9+4.
$$

Therefore

$$
(x-3)^2+(y+2)^2=16.
$$

**Step 3. Identify the geometry.** Compare with $(x-h)^2+(y-k)^2=r^2$. The center is $C=(3,-2)$ and the radius is $r=4$. Thus the leftmost, rightmost, highest, and lowest points are $(-1,-2)$, $(7,-2)$, $(3,2)$, and $(3,-6)$.

**Step 4. Verify the point $Q_1=(7,-2)$.** In the canonical equation,

$$
(7-3)^2+(-2+2)^2=16+0=16.
$$

In the original equation,

$$
7^2+(-2)^2-6\cdot7+4(-2)-3=49+4-42-8-3=0.
$$

**Step 5. Verify the point $Q_2=(3,2)$.** In the canonical equation,

$$
(3-3)^2+(2+2)^2=0+16=16.
$$

In the original equation,

$$
3^2+2^2-6\cdot3+4\cdot2-3=9+4-18+8-3=0.
$$

Both points satisfy both representations, as required.

### Answer

$$
(x-3)^2+(y+2)^2=16,\qquad C=(3,-2),\qquad r=4.
$$

The verified points are $(7,-2)$ and $(3,2)$.

## Geometric visualization

![Exact geometric visualization for Exercise 2](figures/problem_02.png)

The radius-four circle is centered at $(3,-2)$; both highlighted points lie exactly on the circle.
