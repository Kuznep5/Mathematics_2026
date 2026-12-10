# Exercise 8. Sphere

## Question

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Identify the center and radius. Give **two points** on the sphere and verify each by substitution into the equation.

## Solution

### Given

The second-degree equation $x^2+y^2+z^2-4x+2y-6z-2=0$.

### Find

Its completed-square equation, sphere center and radius, and two substitution checks in the original equation.

### Method and steps

**Step 1. Group the three coordinates.** Rearranging gives

$$
(x^2-4x)+(y^2+2y)+(z^2-6z)=2.
$$

**Step 2. Complete the squares.** Add $4$, $1$, and $9$ to the respective coordinate groups, and add their sum to the right side:

$$
(x^2-4x+4)+(y^2+2y+1)+(z^2-6z+9)=2+4+1+9.
$$

Therefore

$$
(x-2)^2+(y+1)^2+(z-3)^2=16.
$$

**Step 3. Identify the sphere.** Comparing with

$$
(x-h)^2+(y-k)^2+(z-\ell)^2=r^2,
$$

its center is $C=(2,-1,3)$ and its radius is $r=\sqrt{16}=4$.

**Step 4. Choose and check the first point.** Moving four units along the positive $x$-direction from the center gives $Q_1=(6,-1,3)$. The canonical left side equals $(6-2)^2+0+0=16$. In the original expression,

$$
6^2+(-1)^2+3^2-4\cdot6+2(-1)-6\cdot3-2=36+1+9-24-2-18-2=0.
$$

**Step 5. Choose and check the second point.** Moving four units along the positive $z$-direction gives $Q_2=(2,-1,7)$. The canonical left side equals $0+0+(7-3)^2=16$. In the original expression,

$$
2^2+(-1)^2+7^2-4\cdot2+2(-1)-6\cdot7-2=4+1+49-8-2-42-2=0.
$$

Each chosen point therefore satisfies both equations.

### Answer

$$
(x-2)^2+(y+1)^2+(z-3)^2=16,\qquad C=(2,-1,3),\qquad r=4.
$$

Two verified points are $(6,-1,3)$ and $(2,-1,7)$.

## Geometric visualization

![Exact geometric visualization for Exercise 8](figures/problem_08.png)

The spatial sphere and its axial section show the center and two verified points on the radius-four surface.
