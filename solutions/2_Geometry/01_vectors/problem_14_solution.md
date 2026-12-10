# Exercise 14. Closest Point on a Line

## Question

Given a point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$, use projection to find the closest point on the line and the distance from $P$ to the line. Verify that the appropriate vector is perpendicular to the direction of the line.

## Solution

### Given

The point $P=(4,1)$ and the line $L$ through the origin with nonzero direction vector $v=(1,2)$.

### Find

The closest point $Q$ on $L$, the distance $d(P,L)$, and a dot-product verification that $\overrightarrow{QP}$ is perpendicular to the line direction.

### Method and steps

**Step 1. Write the line parametrically.** Since the line passes through $(0,0)$ in the direction $v=(1,2)$, its points are

$$
L:\;(x,y)=t(1,2)=(t,2t), \qquad t\in\mathbb R.
$$

The closest point is the orthogonal projection of the position vector $P$ onto the line. The segment joining the projection to $P$ is perpendicular to the line.

**Step 2. Recall the projection formula.** For a nonzero direction vector $v$,

$$
Q=\mathrm{proj}_v\,P=\frac{P\cdot v}{v\cdot v}\,v.
$$

The coefficient of $v$ is the parameter $t$ of the projected point.

**Step 3. Compute the projection.** First find the dot products:

$$
\begin{aligned}
P\cdot v &=4\cdot1+1\cdot2=6, \\
v\cdot v &=1^2+2^2=5.
\end{aligned}
$$

Therefore the projection parameter is $t=\frac65$, and

$$
\begin{aligned}
Q &=\frac65(1,2) \\
&=\left(\frac65,\frac{12}{5}\right).
\end{aligned}
$$

This point lies on $L$ because it has the form $(t,2t)$ with $t=\frac65$.

**Step 4. Find the perpendicular displacement.** The vector from the foot $Q$ to the point $P$ is

$$
\begin{aligned}
\overrightarrow{QP} &=P-Q \\
&=(4,1)-\left(\frac65,\frac{12}{5}\right) \\
&=\left(\frac{20}{5}-\frac65,\frac55-\frac{12}{5}\right) \\
&=\left(\frac{14}{5},-\frac75\right).
\end{aligned}
$$

**Step 5. Compute the distance.** The shortest distance equals the length of the perpendicular displacement:

$$
\begin{aligned}
d(P,L) &=\|P-Q\| \\
&=\sqrt{\left(\frac{14}{5}\right)^2+\left(-\frac75\right)^2} \\
&=\sqrt{\frac{196+49}{25}} \\
&=\frac{\sqrt{245}}5=\frac{7\sqrt5}{5}.
\end{aligned}
$$

### Verification

The displacement $\overrightarrow{QP}$ must be perpendicular to the direction $v$:

$$
\begin{aligned}
\overrightarrow{QP}\cdot v &=\left(\frac{14}{5},-\frac75\right)\cdot(1,2) \\
&=\frac{14}{5}\cdot1-\frac75\cdot2 \\
&=\frac{14}{5}-\frac{14}{5}=0.
\end{aligned}
$$

The dot product equals zero, so the segment from $Q$ to $P$ is perpendicular to the line.

**Why $Q$ is the closest point.** For any other point $X$ on the line, the vectors $P-Q$ and $Q-X$ are perpendicular. The Pythagorean theorem therefore gives

$$
\|P-X\|^2=\|P-Q\|^2+\|Q-X\|^2\geq\|P-Q\|^2.
$$

Equality holds only when $X=Q$, establishing that $Q$ is the unique closest point.

### Answer

$$
Q=\left(\frac65,\frac{12}{5}\right), \qquad d(P,L)=\frac{7\sqrt5}{5}.
$$

The vector $P-Q=\left(\frac{14}{5},-\frac75\right)$ is perpendicular to the line direction $v=(1,2)$.

## Geometric visualization

![Geometric visualization for Exercise 14](figures/problem_14.png)

The red segment joins $P$ to its foot $Q$ on the green line. The right-angle marker shows why this segment represents the shortest distance from $P$ to the line.
