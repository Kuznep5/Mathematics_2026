# Exercise 12. Intersection Line of Two Planes

## Question

Find a parametric equation of the line of intersection of the planes

$$
x+y+z=3,\qquad x-y+z=1.
$$

Determine its direction vector in two ways: by solving the system of plane equations and by taking the cross product of their normal vectors. Compare the results.

## Solution

### Given

The two planes are $\Pi_1:x+y+z=3$ and $\Pi_2:x-y+z=1$. Their normal vectors are $n_1=(1,1,1)$ and $n_2=(1,-1,1)$.

### Find

A point and direction vector for their intersection line, an independent cross-product calculation of its direction, and a comparison of the two methods.

### Method and steps

**Step 1. Eliminate a variable from the system.** A point belongs to the intersection precisely when it satisfies both equations. Subtract the second equation from the first:

$$
(x+y+z)-(x-y+z)=3-1.
$$

The $x$ and $z$ terms cancel, leaving

$$
2y=2\quad\Rightarrow\quad y=1.
$$

**Step 2. Find the remaining relation.** Substitute $y=1$ into the first plane equation:

$$
x+1+z=3\quad\Rightarrow\quad x+z=2.
$$

There is one free variable, so the common points form a line.

**Step 3. Parameterize the common points.** Choose $x=2+t$ with $t\in\mathbb R$. Then $z=-t$ and $y=1$. Hence

$$
(x,y,z)=(2+t,1,-t).
$$

Writing this as a point plus a direction gives

$$
L:\quad(x,y,z)=(2,1,0)+t(1,0,-1),\qquad t\in\mathbb R.
$$

The algebraic method therefore gives the direction vector $v=(1,0,-1)$.

**Step 4. Obtain the direction from the two normals.** A direction along the intersection is perpendicular to both plane normals, so calculate their cross product:

$$
\begin{aligned}
n_1\times n_2 &=(1\cdot1-1(-1),\;1\cdot1-1\cdot1,\;1(-1)-1\cdot1) \\
&=(2,0,-2).
\end{aligned}
$$

Thus the cross-product direction is

$$
n_1\times n_2=2(1,0,-1)=2v.
$$

The two direction vectors are nonzero scalar multiples, so they represent exactly the same line direction. The nonzero cross product also shows that the planes are not parallel.

**Step 5. Check the entire intersection line.** Substitute the parametric coordinates into both plane equations:

$$
(2+t)+1+(-t)=3,
$$

and

$$
(2+t)-1+(-t)=1.
$$

Both identities hold for every $t$. Also, $n_1\cdot v=1+0-1=0$ and $n_2\cdot v=1+0-1=0$, verifying that the direction lies within each plane.

### Answer

The intersection is the line

$$
L:\quad (x,y,z)=(2,1,0)+t(1,0,-1),\qquad t\in\mathbb R.
$$

Solving the equations gives $v=(1,0,-1)$, while the cross product of the plane normals gives $(2,0,-2)=2v$. Both methods agree.

## Geometric visualization

![Intersection of two planes along a line](figures/problem_12.png)

The two translucent surfaces represent $x+y+z=3$ and $x-y+z=1$. Their common highlighted line has direction $(1,0,-1)$; the cross product of the normals is $(2,0,-2)$, which points along the same line.
