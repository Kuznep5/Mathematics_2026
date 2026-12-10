# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider

$$
4x^2+9y^2-8x+36y+4=0
$$

and

$$
4x^2+y^2=z^2.
$$

For the **first** equation, reduce to canonical form, identify the curve and its most important features, and make a sketch.

For the **second** equation, first examine the horizontal sections $z=c$ and the two vertical sections $x=0$ and $y=0$, accounting for unequal coordinate scales. **Only after** these calculations, identify the surface and make a sketch.

## Solution

### Given

A second-degree equation in the plane and a second-degree equation in space. The second object must be classified from its cross-sections, rather than from its name.

### Find

For the first equation: canonical form, type, center, axes, vertices and sketch information. For the second: all requested sections, scale comparisons and final classification.

### Method and steps

**Part A — The planar curve**

**Step 1. Group terms and complete the squares.** Start from

$$
4(x^2-2x)+9(y^2+4y)+4=0.
$$

Use the identities $x^2-2x=(x-1)^2-1$ and $y^2+4y=(y+2)^2-4$. Consequently,

$$
4\big((x-1)^2-1\big)+9\big((y+2)^2-4\big)+4=0.
$$

After collecting constants,

$$
4(x-1)^2+9(y+2)^2-4-36+4=0.
$$

Thus

$$
4(x-1)^2+9(y+2)^2=36,
$$

which becomes

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
$$

**Step 2. Identify the curve and its features.** Both squared terms have positive coefficients, and their denominators are distinct, so the curve is an ellipse. Its center is $C=(1,-2)$, its horizontal semiaxis is $3$, and its vertical semiaxis is $2$. Its major-axis length is $6$, and its minor-axis length is $4$. The horizontal vertices are

$$
(-2,-2),\qquad (4,-2),
$$

while the vertical co-vertices are

$$
(1,-4),\qquad (1,0).
$$

The focal distance is $\sqrt{3^2-2^2}=\sqrt5$, so the foci are $(1\pm\sqrt5,-2)$.

**Step 3. Verify a boundary point.** The point $(1,0)$ gives $(1-1)^2/9+(0+2)^2/4=1$ in canonical form. In the original equation,

$$
4\cdot1^2+9\cdot0^2-8\cdot1+36\cdot0+4=4-8+4=0.
$$

This verifies that the ellipse touches the $x$-axis at $(1,0)$.

**Part B — The surface (classification only after inspecting sections)**

**Step 4. Inspect the horizontal sections.** Set $z=c$ in the spatial equation:

$$
4x^2+y^2=c^2.
$$

If $c\neq0$, divide by $c^2$:

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1.
$$

This is an ellipse centered at $(0,0,c)$, with semiaxis $|c|/2$ along $Ox$ and $|c|$ along $Oy$. The sections are twice as wide in the $y$ direction as in the $x$ direction. At $c=0$, the equation $4x^2+y^2=0$ has only $x=y=0$, giving the origin. Sections exist for both positive and negative $c$.

**Step 5. Inspect the vertical plane $x=0$.** Then

$$
x=0,\qquad y^2=z^2.
$$

Thus $y=z$ or $y=-z$; these are two intersecting lines in the $yz$-plane.

**Step 6. Inspect the vertical plane $y=0$.** Then

$$
y=0,\qquad 4x^2=z^2.
$$

Thus $z=2x$ or $z=-2x$; these are two intersecting lines in the $xz$-plane. At the same height $|z|$, the $x$ extent is only half of the $y$ extent, in agreement with Step 4.

**Step 7. Identify the surface using these sections.** The sections shrink to a single vertex at $z=0$, expand on both sides of that plane, and have straight-line traces in vertical planes. Therefore the surface is an *elliptic double cone* centered at the origin, with axis $Oz$; its horizontal sections are ellipses, rather than circles, because of the coefficient $4$ multiplying $x^2$.

### Answer

The planar curve is the ellipse

$$
\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1,
$$

centered at $(1,-2)$, with semiaxes $3$ (horizontal) and $2$ (vertical). The spatial surface is an elliptic double cone $4x^2+y^2=z^2$, with horizontal semiaxes $|z|/2$ and $|z|$ and vertical straight-line traces $y=\pm z$ at $x=0$ and $z=\pm2x$ at $y=0$.

## Geometric visualization

![Exact geometric visualization for Exercise 15](figures/problem_15.png)

The ellipse has center $(1,-2)$ and semiaxes $(3,2)$; the double cone has unequal horizontal scales $|z|/2$ and $|z|$.
