# Exercise 15. Complete Classification of a Line Relative to a Plane

## Question

Consider a line and plane in three-dimensional space given by

$$
L:\quad x=p+tv,\qquad \Pi:\quad n\cdot x=d.
$$

State the conditions for the three possible cases: (1) exactly one point of intersection, (2) parallel with no common points, and (3) the line entirely contained in the plane. Illustrate each case with a simple numerical example and justify the classification.

## Solution

### Given

A point $p\in\mathbb R^3$, a nonzero line direction vector $v\in\mathbb R^3$, a nonzero plane normal $n\in\mathbb R^3$, and a scalar $d\in\mathbb R$.

### Find

Necessary and sufficient conditions for each line-plane relationship, a formula for the unique intersection parameter when it exists, and one checked numerical example for each case.

### Method and steps

**Step 1. Substitute the line into the plane equation.** Every point of the line has the form $x=p+tv$, where $t\in\mathbb R$. It belongs to the plane precisely when

$$
n\cdot(p+tv)=d.
$$

Use the distributivity of the dot product:

$$
n\cdot p+t(n\cdot v)=d.
$$

Equivalently,

$$
t(n\cdot v)=d-n\cdot p.
$$

This single linear equation in $t$ determines all possible geometric relationships.

**Step 2. Case 1: exactly one intersection point.** If the line direction is not parallel to the plane, then

$$
n\cdot v\ne0.
$$

Division by $n\cdot v$ produces one and only one parameter:

$$
t_*=\frac{d-n\cdot p}{n\cdot v}.
$$

The unique intersection point is $x_*=p+t_*v$. There are no restrictions on whether $p$ itself initially lies on the plane.

**Step 3. Case 2: parallel with no common points.** If

$$
n\cdot v=0,\qquad n\cdot p\ne d,
$$

then the plane equation becomes $n\cdot p=d$, which is false and cannot be changed by varying $t$. Every point of the line has the same nonzero offset from the plane, so the intersection is empty.

**Step 4. Case 3: the line is contained in the plane.** If

$$
n\cdot v=0,\qquad n\cdot p=d,
$$

then the substituted plane equation is true for every real $t$. The starting point lies on the plane and the direction remains in the plane, so every point of the line belongs to it.

**Step 5. Verify a numerical example of Case 1.** Choose the plane $\Pi:z=0$; then $n=(0,0,1)$ and $d=0$. Take

$$
L_1:\quad (x,y,z)=(1,2,3)+t(0,0,-1).
$$

Here $n\cdot v=-1\ne0$, so there is exactly one intersection. The parameter is

$$
t_*=\frac{0-3}{-1}=3,
$$

and the intersection point is $(1,2,0)$, which satisfies $z=0$.

**Step 6. Verify a numerical example of Case 2.** Keep the plane $z=0$ and choose

$$
L_2:\quad(x,y,z)=(1,2,1)+t(1,0,0).
$$

Here $n\cdot v=0$ but $n\cdot p=1\ne0=d$. All points of the line have third coordinate $1$, so the line is parallel to the plane and has no intersection with it.

**Step 7. Verify a numerical example of Case 3.** Again keep the plane $z=0$ and choose

$$
L_3:\quad(x,y,z)=(1,2,0)+t(1,-1,0).
$$

Both $n\cdot v=0$ and $n\cdot p=0=d$. Indeed, every point of the line has coordinates $(1+t,2-t,0)$, so every point satisfies the plane equation. Thus $L_3\subset\Pi$.

**Step 8. Explain why the classification is complete.** Either $n\cdot v$ is nonzero, in which case there is one intersection, or it is zero, in which case the substituted equation is constant. That constant equation is either false (no intersection) or true (the whole line). There is no fourth possibility for a genuine line and plane.

### Answer

The necessary and sufficient conditions are:

| Relative position | Condition | Number of common points |
|---|---|---|
| Exactly one intersection | $n\cdot v\ne0$ | One |
| Parallel and disjoint | $n\cdot v=0$ and $n\cdot p\ne d$ | Zero |
| Line contained in plane | $n\cdot v=0$ and $n\cdot p=d$ | Infinitely many |

When the intersection is unique, its parameter and point are

$$
t_*=\frac{d-n\cdot p}{n\cdot v},\qquad x_*=p+t_*v.
$$

The three verified examples above, all relative to $\Pi:z=0$, illustrate every possible case.

## Geometric visualization

![Three cases of a line relative to a plane](figures/problem_15.png)

The three panels use the same plane $z=0$ and exactly the numerical examples verified above: one transverse intersection, one disjoint parallel line, and one line fully contained in the plane. The dot-product conditions distinguish the cases.
