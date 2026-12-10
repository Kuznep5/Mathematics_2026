# Exercise 13. Closest Point on a Plane

## Question

Find the point on the plane

$$
x+2y+2z=4
$$

that is closest to $P=(3,0,0)$. Give the distance from $P$ to the plane and check that the segment joining the points is perpendicular to the plane.

## Solution

### Given

The point $P=(3,0,0)$ and the plane $\Pi:x+2y+2z=4$. A normal vector is $n=(1,2,2)$.

### Find

The orthogonal projection $H$ of $P$ onto $\Pi$, the shortest distance $d(P,\Pi)$, and a perpendicularity check.

### Method and steps

**Step 1. Use the normal direction for the closest-point segment.** The shortest displacement from a point to a plane is perpendicular to the plane. Therefore its endpoint $H$ must lie on the normal line through $P$:

$$
H=P-\lambda n=(3-\lambda,-2\lambda,-2\lambda).
$$

The parameter $\lambda$ is chosen so that $H$ satisfies the plane equation.

**Step 2. Determine the parameter.** Insert these coordinates into $x+2y+2z=4$:

$$
(3-\lambda)+2(-2\lambda)+2(-2\lambda)=4.
$$

Simplification yields

$$
3-9\lambda=4\quad\Rightarrow\quad -9\lambda=1\quad\Rightarrow\quad \lambda=-\frac19.
$$

The negative sign means that the perpendicular foot lies in the positive normal direction from $P$.

**Step 3. Find the closest point.** Substitute $\lambda=-1/9$:

$$
\begin{aligned}
H&=P+\frac19n \\
&=(3,0,0)+\frac19(1,2,2) \\
&=\left(\frac{28}{9},\frac29,\frac29\right).
\end{aligned}
$$

**Step 4. Check that the computed point lies on the plane.** Evaluate the plane expression at $H$:

$$
\frac{28}{9}+2\cdot\frac29+2\cdot\frac29
=\frac{28+4+4}{9}=4.
$$

Thus $H\in\Pi$.

**Step 5. Verify that the segment is perpendicular to the plane.** The displacement from $P$ to $H$ is

$$
H-P=\left(\frac19,\frac29,\frac29\right)=\frac19(1,2,2)=\frac19n.
$$

Because this displacement is parallel to the plane's normal vector, the segment $PH$ is perpendicular to the plane.

**Step 6. Compute the distance and explain minimality.** The length of the normal vector is

$$
\|n\|=\sqrt{1^2+2^2+2^2}=3.
$$

Therefore

$$
\begin{aligned}
d(P,\Pi)&=\|H-P\| \\
&=\frac19\|n\| \\
&=\frac13.
\end{aligned}
$$

This also agrees with the point-to-plane distance formula:

$$
d(P,\Pi)=\frac{|3+2\cdot0+2\cdot0-4|}{\sqrt{1^2+2^2+2^2}}=\frac13.
$$

To justify that $H$ is the closest point rather than merely a point on the plane, take any other $Q\in\Pi$. Since $HQ$ lies in the plane and $PH$ is normal to it, $PH\perp HQ$. The Pythagorean theorem gives

$$
\|P-Q\|^2=\|P-H\|^2+\|H-Q\|^2\ge\|P-H\|^2.
$$

Equality holds only when $Q=H$.

### Answer

The unique closest point on the plane is

$$
H=\left(\frac{28}{9},\frac29,\frac29\right),
$$

and the distance is

$$
d(P,\Pi)=\frac13.
$$

The segment $PH$ is perpendicular to the plane because $H-P=\frac19(1,2,2)$ is parallel to its normal vector.

## Geometric visualization

![Orthogonal projection of a point onto a plane](figures/problem_13.png)

The segment joining $P=(3,0,0)$ to the marked foot $H=(28/9,2/9,2/9)$ follows the normal $(1,2,2)$. The right-angle marker emphasizes the perpendicularity that makes its length $1/3$ minimal.
