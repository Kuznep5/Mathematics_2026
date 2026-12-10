# Exercise 13. Do Four Points Lie in One Plane?

## Question

Given

$$
A=(0,0,0), \qquad B=(1,2,0), \qquad C=(0,1,1), \qquad D=(2,5,1).
$$

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Decide whether $D$ lies in the plane determined by $A,B,C$, and justify the criterion.

## Solution

### Given

Four points $A=(0,0,0)$, $B=(1,2,0)$, $C=(0,1,1)$, and $D=(2,5,1)$.

### Find

The vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$, their cross product $n$, the vector $\overrightarrow{AD}$, the dot product $\overrightarrow{AD}\cdot n$, and a justified conclusion about coplanarity.

### Method and steps

**Step 1. Construct two directions in the plane.** Subtract the coordinates of $A$ from those of $B$ and $C$:

$$
\begin{aligned}
\overrightarrow{AB} &= B-A=(1-0,2-0,0-0)=(1,2,0), \\
\overrightarrow{AC} &= C-A=(0-0,1-0,1-0)=(0,1,1).
\end{aligned}
$$

**Step 2. Find a normal vector.** The cross product is perpendicular to both directions and therefore normal to the plane through $A,B,C$:

$$
\begin{aligned}
n &=\overrightarrow{AB}\times\overrightarrow{AC} \\
&=(2\cdot1-0\cdot1,\;0\cdot0-1\cdot1,\;1\cdot1-2\cdot0) \\
&=(2,-1,1).
\end{aligned}
$$

The vector $n$ is nonzero, so $A,B,C$ are not collinear and determine a unique plane.

**Step 3. Construct the vector to the fourth point.**

$$
\overrightarrow{AD}=D-A=(2-0,5-0,1-0)=(2,5,1).
$$

**Step 4. Test the dot product.** A vector lying within a plane is perpendicular to its normal. Thus $D$ belongs to the plane through $A,B,C$ exactly when the displacement $\overrightarrow{AD}$ is perpendicular to $n$:

$$
\begin{aligned}
\overrightarrow{AD}\cdot n &=(2,5,1)\cdot(2,-1,1) \\
&=2\cdot2+5\cdot(-1)+1\cdot1 \\
&=4-5+1=0.
\end{aligned}
$$

Since the dot product is zero, $\overrightarrow{AD}$ lies in the plane and therefore $D$ is coplanar with $A,B,C$.

### Verification

The plane through the origin with normal $n=(2,-1,1)$ has equation $2x-y+z=0$. All four points satisfy it:

$$
\begin{aligned}
A:\;&2\cdot0-0+0=0, \\
B:\;&2\cdot1-2+0=0, \\
C:\;&2\cdot0-1+1=0, \\
D:\;&2\cdot2-5+1=0.
\end{aligned}
$$

A second check uses a linear combination of the in-plane vectors:

$$
\begin{aligned}
2\overrightarrow{AB}+\overrightarrow{AC} &=2(1,2,0)+(0,1,1) \\
&=(2,4,0)+(0,1,1) \\
&=(2,5,1)=\overrightarrow{AD}.
\end{aligned}
$$

This expresses $\overrightarrow{AD}$ entirely in terms of vectors lying in the plane.

### Answer

$$
\overrightarrow{AB}=(1,2,0), \quad \overrightarrow{AC}=(0,1,1), \quad n=(2,-1,1).
$$

$$
\overrightarrow{AD}=(2,5,1), \qquad \overrightarrow{AD}\cdot n=0.
$$

The four points $A,B,C,D$ **lie in the same plane**.

## Geometric visualization

![Geometric visualization for Exercise 13](figures/problem_13.png)

All four marked points lie on the same translucent plane. The dashed construction illustrates $\overrightarrow{AD}=2\overrightarrow{AB}+\overrightarrow{AC}$; the red arrow indicates the direction of the normal $n=(2,-1,1)$. Its length is scaled for visibility.
