# Exercise 11. Two Similar Surfaces

## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For **several values** $z=c$, determine whether each horizontal cross-section exists and find its radius. Use those sections to describe qualitatively how the two surfaces differ and make sketches.

## Solution

### Given

Two surfaces in $\mathbb R^3$:

$$
S_1:x^2+y^2-z^2=1,\qquad S_2:x^2+y^2-z^2=-1.
$$

### Find

The existence and radius of horizontal cross-sections for representative heights, their general formulas, and an explanation of the global shape of each surface.

### Method and steps

**Step 1. Compute horizontal cross-sections of $S_1$.** Put $z=c$ in the first equation:

$$
x^2+y^2=1+c^2.
$$

The right side is strictly positive for every real $c$, so the section always exists and is a circle centered at $(0,0,c)$ with radius

$$
r_1(c)=\sqrt{1+c^2}.
$$

At $c=0$, $r_1(0)=1$. At $c=\pm1$, $r_1(\pm1)=\sqrt2$; at $c=\pm2$, $r_1(\pm2)=\sqrt5$. The central section $z=0$ is the smallest circle, while sections grow as $|z|$ increases.

**Step 2. Compute horizontal cross-sections of $S_2$.** Put $z=c$ in the second equation:

$$
x^2+y^2=c^2-1.
$$

Real points exist only if $c^2-1\ge0$, or equivalently $|c|\ge1$. For $|c|>1$, the section is a circle of radius

$$
r_2(c)=\sqrt{c^2-1}.
$$

When $c=\pm1$, the radius is zero and the section consists of one point, $(0,0,\pm1)$. For $-1<c<1$ there is no real section.

**Step 3. Compare selected heights.** The following table records the exact cross-sections.

| Height $c$ | First surface $S_1$ | Second surface $S_2$ |
|---|---|---|
| $0$ | Circle, radius $1$ | No real points |
| $\pm1$ | Circle, radius $\sqrt2$ | Single point; radius $0$ |
| $\pm2$ | Circle, radius $\sqrt5$ | Circle, radius $\sqrt3$ |
| $\pm3$ | Circle, radius $\sqrt{10}$ | Circle, radius $2\sqrt2$ |

**Step 4. Interpret the global shapes.** For $S_1$, circular sections exist continuously at every height, and their radii reach a positive minimum at the waist $z=0$. Thus $S_1$ is one connected surface, a *hyperboloid of one sheet* with its axis along $Oz$.

For $S_2$, no points occur between the heights $z=-1$ and $z=1$. The upper part starts at $(0,0,1)$ and expands upwards; the lower part starts at $(0,0,-1)$ and expands downwards. They form two disconnected pieces: a *hyperboloid of two sheets* with the same axis.

**Step 5. Check one point on each.** On $S_1$, $(1,0,0)$ gives $1+0-0=1$. On $S_2$, $(0,0,1)$ gives $0+0-1=-1$. These points also verify the respective central or tip sections.

### Answer

For $S_1$, all heights occur and $r_1(c)=\sqrt{1+c^2}$; it is a one-sheet hyperboloid. For $S_2$, horizontal sections exist only for $|c|\ge1$, with $r_2(c)=\sqrt{c^2-1}$; it is a two-sheet hyperboloid.

## Geometric visualization

![Exact geometric visualization for Exercise 11](figures/problem_11.png)

The one-sheet hyperboloid has a nonzero circular waist; the two-sheet hyperboloid has a gap for $-1<z<1$.
