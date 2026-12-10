# Exercise 11. Plane Containing a Line and a Point

## Question

Find the equation of the plane containing the line

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the given point lie in the plane.

## Solution

### Given

The line $L$ passes through $A=(1,0,2)$ with direction vector $v=(1,1,-1)$. The plane must also contain $P=(0,2,1)$.

### Find

An equation of the plane, constructed from two independent directions within it, together with a verification for every point of $L$ and for $P$.

### Method and steps

**Step 1. Construct two directions in the required plane.** One direction is already provided by the line:

$$
v=(1,1,-1).
$$

Since the plane must contain both $A$ and $P$, the displacement from $A$ to $P$ is another direction lying in the plane:

$$
w=\overrightarrow{AP}=P-A=(0-1,2-0,1-2)=(-1,2,-1).
$$

These directions are not parallel: no scalar multiple of $(1,1,-1)$ equals $(-1,2,-1)$. Thus they determine a unique plane through $A$.

**Step 2. Obtain a normal vector with the cross product.** A vector perpendicular to both $v$ and $w$ is a normal to the plane. Using the coordinate formula,

$$
\begin{aligned}
n &= v\times w \\
&=(v_2w_3-v_3w_2,\;v_3w_1-v_1w_3,\;v_1w_2-v_2w_1) \\
&=(1(-1)-(-1)2,\;(-1)(-1)-1(-1),\;1\cdot2-1(-1)) \\
&=(1,2,3).
\end{aligned}
$$

The cross product is nonzero, confirming that the two directions are independent.

**Step 3. Construct the plane equation.** For a plane passing through $A=(1,0,2)$ with normal $n=(1,2,3)$, the point-normal equation is

$$
n\cdot\big((x,y,z)-A\big)=0.
$$

Substituting the coordinates gives

$$
1(x-1)+2(y-0)+3(z-2)=0.
$$

Collecting the constant terms,

$$
x+2y+3z=7.
$$

**Step 4. Verify that every point of the line lies in the plane.** From the given parametric equation, an arbitrary point of $L$ has coordinates

$$
(x,y,z)=(1+t,t,2-t).
$$

Substitute into the plane equation:

$$
(1+t)+2t+3(2-t)=1+t+2t+6-3t=7.
$$

The equality holds for every real $t$, not just for one selected point. Therefore the entire line is contained in the plane. Equivalently, $n\cdot v=1+2-3=0$, so the line direction lies within the plane.

**Step 5. Verify the additional point.** At $P=(0,2,1)$,

$$
0+2\cdot2+3\cdot1=0+4+3=7.
$$

Hence $P$ also lies in the plane. As an additional check of the construction, $n\cdot w=-1+4-3=0$.

### Answer

The required plane is

$$
\Pi:\quad x+2y+3z=7.
$$

It contains all points $(1+t,t,2-t)$ of the given line and the point $P=(0,2,1)$.

## Geometric visualization

![Plane containing a line and an external point](figures/problem_11.png)

The blue line passes through $A$ and lies in the plane. The second in-plane direction joins $A$ to $P$. The red normal is perpendicular to both directions, giving $n=(1,2,3)$ and the plane $x+2y+3z=7$.
