# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of their intersection curve and its radius. Then describe the sections $z=c$ for all relevant real values of $c$.

## Solution

### Given

The sphere of radius $5$ centered at the origin and the horizontal plane $z=3$.

### Find

The intersection curve and its radius, followed by the general classification and radius of every horizontal section $z=c$.

### Method and steps

**Step 1. Substitute the plane equation into the sphere.** Every point in the intersection must satisfy $z=3$ and the sphere equation. Therefore

$$
x^2+y^2+3^2=25.
$$

Subtracting $9$ gives

$$
x^2+y^2=16,\qquad z=3.
$$

**Step 2. Interpret the result.** Inside the plane $z=3$, this is a circle with center $H=(0,0,3)$ and radius $r=\sqrt{16}=4$. Two concrete points are $(4,0,3)$ and $(0,4,3)$. For example, $4^2+0^2+3^2=16+9=25$, verifying membership in the sphere.

**Step 3. Derive the general horizontal section.** Setting $z=c$ in the sphere equation yields

$$
x^2+y^2=25-c^2.
$$

If $|c|<5$, the right side is positive, and the section is a circle in the plane $z=c$, centered at $(0,0,c)$, with radius

$$
r(c)=\sqrt{25-c^2}.
$$

**Step 4. Examine the limiting and impossible cases.** At $c=\pm5$, the section equation is $x^2+y^2=0$, so it contains only $(0,0,\pm5)$. For $|c|>5$, the right side is negative and there are no real intersections. The largest cross-section occurs at $c=0$, where $r(0)=5$. Sections at $c$ and $-c$ have equal radii because the equation depends on $c^2$.

### Answer

At $z=3$ the intersection is the circle

$$
x^2+y^2=16,\qquad z=3,
$$

with center $(0,0,3)$ and radius $4$. More generally: circles of radius $\sqrt{25-c^2}$ for $|c|<5$; a point for $|c|=5$; and no intersection for $|c|>5$.

## Geometric visualization

![Exact geometric visualization for Exercise 13](figures/problem_13.png)

The horizontal plane $z=3$ intersects the radius-five sphere in a circle of radius four.
