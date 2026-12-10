# Exercise 14. Contrast: Intersection and Parallelism

## Question

Two lines pass through $P=(0,0,1)$ and have direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $\Pi:z=0$. Find the intersection point for the line that intersects the plane. For the other line, explain how to recognize parallelism without solving a parameter equation.

## Solution

### Given

A common point $P=(0,0,1)$, direction vectors $v_1=(2,1,-1)$ and $v_2=(2,1,0)$, and the plane $\Pi:z=0$ with normal $n=(0,0,1)$.

### Find

The relative position of each line and the plane, the intersection point when it exists, and a geometric explanation of the parallel case.

### Method and steps

**Step 1. Recall the direction-normal test.** For a line $p+tv$ and a plane with normal $n$, the dot product $n\cdot v$ reveals whether the line direction has a component perpendicular to the plane. If $n\cdot v\ne0$, the line crosses the plane at exactly one point. If $n\cdot v=0$, the direction is parallel to the plane, and the initial point must then be checked to decide whether the line lies in the plane or is disjoint from it.

The common starting point $P$ is not in $\Pi$, since its $z$-coordinate equals $1$ rather than $0$.

**Step 2. Analyze the first line using the normal.** Its direction satisfies

$$
n\cdot v_1=(0,0,1)\cdot(2,1,-1)=-1\ne0.
$$

Therefore the first line has exactly one intersection point with the plane.

**Step 3. Find the intersection point of the first line.** Its parametric equation is

$$
L_1:\quad (x,y,z)=(0,0,1)+t(2,1,-1)=(2t,t,1-t).
$$

The plane equation $z=0$ requires

$$
1-t=0\quad\Rightarrow\quad t=1.
$$

Substituting the parameter gives

$$
Q=(2\cdot1,1,1-1)=(2,1,0).
$$

Verification: $Q$ lies on $L_1$ at $t=1$ and lies on the plane because its third coordinate is zero.

**Step 4. Analyze the second line without solving for an intersection.** The dot product is

$$
n\cdot v_2=(0,0,1)\cdot(2,1,0)=0.
$$

Thus $v_2$ lies in a direction parallel to the plane $z=0$. Since the starting point $P$ is not on the plane, the whole second line is parallel to and disjoint from it.

For confirmation, its coordinates are

$$
L_2:\quad(x,y,z)=(2t,t,1),\qquad t\in\mathbb R.
$$

Every point of this line has $z=1$, so no point can satisfy $z=0$. This is a verification, not a required equation-solving procedure.

**Step 5. Explain the geometric contrast.** The first direction has a nonzero vertical component, $-1$, allowing the line to reach the horizontal plane. The second direction has zero vertical component, so the line remains at constant height $z=1$ while moving horizontally. The planes $z=1$ and $z=0$ are parallel, and the entire second line remains in the first of them.

### Answer

The first line intersects $\Pi:z=0$ once, at

$$
L_1\cap\Pi=\{(2,1,0)\}.
$$

The second line is parallel to $\Pi$ and has no points in common with it, because $n\cdot v_2=0$ but $P\notin\Pi$.

## Geometric visualization

![One line intersecting and one parallel to the plane](figures/problem_14.png)

Both lines begin at $P=(0,0,1)$. The blue direction has a negative $z$-component and meets the plane at $Q=(2,1,0)$. The amber direction has zero $z$-component and remains at height $z=1$.
