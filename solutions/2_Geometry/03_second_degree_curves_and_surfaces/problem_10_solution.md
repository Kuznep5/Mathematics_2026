# Exercise 10. Paraboloids

## Question

Compare the two surfaces

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For **each**, describe the intersections with the planes $x=0$, $y=0$, and $z=c$. Make a qualitative sketch of each surface.

## Solution

### Given

The surfaces $S_1:z=x^2+y^2$ and $S_2:z=x^2-y^2$.

### Find

All three requested families of coordinate-plane sections for each surface, and geometric properties that distinguish their shapes.

### Method and steps

**Step 1. Take the section $x=0$ of $S_1$.** Substitution gives

$$
x=0,\qquad z=y^2.
$$

This is an upward-opening parabola in the $yz$-plane, with vertex at the origin.

**Step 2. Take the section $y=0$ of $S_1$.** The equation becomes

$$
y=0,\qquad z=x^2.
$$

It is also an upward-opening parabola. The two vertical coordinate sections therefore have the same shape.

**Step 3. Take the horizontal section $z=c$ of $S_1$.** Then

$$
x^2+y^2=c.
$$

For $c>0$, this is a circle of radius $\sqrt c$; for $c=0$, it is only the origin; for $c<0$, it has no real points. Thus $S_1$ is an upward-opening circular (elliptic) paraboloid, with minimum height $z=0$ at the origin.

**Step 4. Take the section $x=0$ of $S_2$.** Substitution gives

$$
x=0,\qquad z=-y^2.
$$

This is a downward-opening parabola in the $yz$-plane.

**Step 5. Take the section $y=0$ of $S_2$.** The equation becomes

$$
y=0,\qquad z=x^2.
$$

This is an upward-opening parabola in the $xz$-plane. Because the two perpendicular vertical sections bend in opposite directions, the surface has a saddle shape at the origin.

**Step 6. Take the horizontal section $z=c$ of $S_2$.** The section equation is

$$
x^2-y^2=c.
$$

If $c>0$, it is a hyperbola opening in the $x$ direction, with vertices $(\pm\sqrt c,0,c)$. If $c<0$, rewriting it as $y^2-x^2=-c$ gives a hyperbola opening along the $y$ direction, with vertices $(0,\pm\sqrt{-c},c)$. At $c=0$, it factors as

$$
(x-y)(x+y)=0,
$$

so the section is two crossing lines $y=x$ and $y=-x$ in the plane $z=0$.

### Answer

$S_1$ is an upward-opening circular paraboloid with circular horizontal sections; $S_2$ is a hyperbolic paraboloid (saddle) with hyperbolic horizontal sections, except for two intersecting lines at $z=0$. Their vertical sections are listed above.

## Geometric visualization

![Exact geometric visualization for Exercise 10](figures/problem_10.png)

The bowl has circular positive-height sections, while the saddle has an upward and a downward parabolic trace and two crossing lines at $z=0$.
