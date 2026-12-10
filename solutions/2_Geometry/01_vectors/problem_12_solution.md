# Exercise 12. A Normal Vector to a Plane

## Question

Given $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$, construct two vectors lying in the plane through the points. Find a vector perpendicular to both and check perpendicularity using dot products.

## Solution

### Given

Three points in three-dimensional space: $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$.

### Find

Two vectors that lie in the plane through $A,B,C$, a normal vector to the plane, and a dot-product check with both in-plane vectors.

### Method and steps

**Step 1. Construct two in-plane vectors.** Vectors connecting points of the plane lie in that plane. Subtract the coordinates of the initial point $A$:

$$
\begin{aligned}
\overrightarrow{AB} &= B-A=(2-1,1-0,0-2)=(1,1,-2), \\
\overrightarrow{AC} &= C-A=(0-1,3-0,1-2)=(-1,3,-1).
\end{aligned}
$$

Both vectors start at $A$ and lie in the required plane.

**Step 2. Use the cross product to find a normal.** The cross product of two nonparallel vectors is perpendicular to each of them. For vectors $p=(p_1,p_2,p_3)$ and $q=(q_1,q_2,q_3)$,

$$
p\times q=(p_2q_3-p_3q_2,\;p_3q_1-p_1q_3,\;p_1q_2-p_2q_1).
$$

Substitute $\overrightarrow{AB}=(1,1,-2)$ and $\overrightarrow{AC}=(-1,3,-1)$:

$$
\begin{aligned}
n &=\overrightarrow{AB}\times\overrightarrow{AC} \\
&=(1\cdot(-1)-(-2)\cdot3,\;(-2)\cdot(-1)-1\cdot(-1),\;1\cdot3-1\cdot(-1)) \\
&=(-1+6,\;2+1,\;3+1) \\
&=(5,3,4).
\end{aligned}
$$

Because $n$ is nonzero, the two in-plane vectors are not parallel, so they determine a plane.

### Verification

**Check 1. Perpendicular to $\overrightarrow{AB}$.**

$$
\begin{aligned}
n\cdot\overrightarrow{AB} &=(5,3,4)\cdot(1,1,-2) \\
&=5\cdot1+3\cdot1+4\cdot(-2) \\
&=5+3-8=0.
\end{aligned}
$$

**Check 2. Perpendicular to $\overrightarrow{AC}$.**

$$
\begin{aligned}
n\cdot\overrightarrow{AC} &=(5,3,4)\cdot(-1,3,-1) \\
&=5\cdot(-1)+3\cdot3+4\cdot(-1) \\
&=-5+9-4=0.
\end{aligned}
$$

Both dot products are zero, so $n$ is perpendicular to both independent directions in the plane. Hence it is a normal vector to the plane.

**Geometric interpretation.** The normal vector is perpendicular to every direction within the plane, not merely to the two vectors used to construct it. In this example the plane may be written as $5(x-1)+3y+4(z-2)=0$, or equivalently $5x+3y+4z=13$. Each of the given points satisfies this equation: $5+8=13$, $10+3=13$, and $9+4=13$.

### Answer

$$
\overrightarrow{AB}=(1,1,-2), \qquad \overrightarrow{AC}=(-1,3,-1).
$$

$$
n=\overrightarrow{AB}\times\overrightarrow{AC}=(5,3,4).
$$

Both required dot products are zero, so $n$ is a valid normal vector.

## Geometric visualization

![Geometric visualization for Exercise 12](figures/problem_12.png)

The translucent surface contains $A,B,C$. The blue and green arrows show two directions within that surface, while the red arrow points in the normal direction $n=(5,3,4)$. Its length is scaled for visibility.
