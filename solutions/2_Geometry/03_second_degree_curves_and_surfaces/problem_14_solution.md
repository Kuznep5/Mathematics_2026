# Exercise 14. Cone and Cylinder

## Question

Compare the surfaces

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For **each surface**, describe the sections by the planes $z=c$, $x=0$, and $y=0$. Make sketches and explain why the horizontal radius varies with $z$ for one surface but remains constant for the other.

## Solution

### Given

The surfaces $S_1:x^2+y^2=z^2$ and $S_2:x^2+y^2=4$.

### Find

Their horizontal and two principal vertical sections, their geometric types, and an explanation of the contrasting radius behavior.

### Method and steps

**Step 1. Horizontal sections of $S_1$.** Setting $z=c$ gives

$$
x^2+y^2=c^2.
$$

For every $c\neq0$, this is a circle centered on $Oz$ at $(0,0,c)$ and of radius

$$
r_1(c)=\sqrt{c^2}=|c|.
$$

At $c=0$, the section reduces to the single point $(0,0,0)$. The radii increase linearly with the absolute distance from the plane $z=0$.

**Step 2. Vertical sections of $S_1$.** In the plane $x=0$ the equation becomes $y^2=z^2$, or

$$
x=0,\qquad y=\pm z.
$$

Thus the section comprises two intersecting lines in the $yz$-plane. Similarly, in the plane $y=0$ one has

$$
y=0,\qquad x=\pm z.
$$

These are two intersecting lines in the $xz$-plane. Together with the horizontal circles, this identifies a circular **double cone**, with vertex at the origin and axis $Oz$.

**Step 3. Horizontal sections of $S_2$.** Because the equation contains no $z$, setting $z=c$ leaves

$$
x^2+y^2=4.
$$

For every real $c$, the horizontal section is a circle centered at $(0,0,c)$ and radius $r_2(c)=2$, independent of height.

**Step 4. Vertical sections of $S_2$.** In the plane $x=0$,

$$
x=0,\qquad y=\pm2.
$$

These are two vertical parallel lines. In the plane $y=0$,

$$
y=0,\qquad x=\pm2.
$$

These are also two vertical parallel lines. Therefore $S_2$ is an infinite circular cylinder of radius $2$ and axis $Oz$.

**Step 5. Explain the geometric difference.** On the cone the right-hand side $z^2$ changes with height, so the circular radius is $|z|$ and shrinks to zero at the vertex. On the cylinder the right-hand side is the fixed number $4$, so the radius is always $\sqrt4=2$. The difference is visible without any surface-name memorization.

### Answer

$S_1$ is a double circular cone with $r_1(c)=|c|$ and intersecting straight-line vertical sections. $S_2$ is a circular cylinder with constant $r_2(c)=2$ and pairs of parallel vertical-line sections.

## Geometric visualization

![Exact geometric visualization for Exercise 14](figures/problem_14.png)

The cone has circular sections of radius $|z|$ and intersecting straight vertical sections; the cylinder has radius $2$ at every height and parallel vertical sections.
