# Exercise 13. Does Every Equation Add New Information?

## Question

Consider the system

$$
\begin{cases}
x_1+x_2=10, \\
x_2+x_3=8, \\
x_1-x_3=2.
\end{cases}
$$

Solve it and check whether all three equations are independently necessary to describe the solution set. If one follows from the others, show this by calculation.

## Solution

### Given

Three linear equations involving $x_1,x_2,x_3$.

### Find

All solutions, and a determination of whether one equation is redundant. Justify any redundancy by calculating the relevant relation between equations.

### Method and steps

**Step 1. Compare the equations before solving.** Subtract the second equation from the first:

$$
(x_1+x_2)-(x_2+x_3)=10-8.
$$

The terms $x_2$ cancel, leaving

$$
x_1-x_3=2.
$$

This is exactly the third equation. Thus the third condition follows from the first two; it does not add a new restriction.

**Step 2. Confirm this by elimination.** The augmented matrix is

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
1 & 0 & -1 & \mid & 2 \\
\end{pmatrix}.
$$

Apply $R_3\leftarrow R_3-R_1$:

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
0 & -1 & -1 & \mid & -8 \\
\end{pmatrix}.
$$

Next apply $R_3\leftarrow R_3+R_2$:

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}.
$$

The zero row shows that only two independent equations remain.

**Step 3. Solve using a free variable.** Since there are three unknowns and two pivots, one variable may be chosen freely. Set $x_2=s$ for an arbitrary real number $s$.

The first equation gives $x_1=10-s$. The second gives $x_3=8-s$. Thus

$$
(x_1,x_2,x_3)=(10-s,s,8-s),\qquad s\in\mathbb{R}.
$$

### Verification

Check all three original equations:

$$
\begin{aligned}
x_1+x_2 &= (10-s)+s=10, \\
x_2+x_3 &= s+(8-s)=8, \\
x_1-x_3 &= (10-s)-(8-s)=2.
\end{aligned}
$$

Every real value of $s$ gives a solution, and no further restriction is needed.

### Answer

The system has **infinitely many solutions**:

$$
(x_1,x_2,x_3)=(10-s,s,8-s),\qquad s\in\mathbb{R}.
$$

The third equation is **redundant** because it equals the first equation minus the second.
