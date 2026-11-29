# Exercise 12. Homogeneous System

## Question

Solve the homogeneous system

$$
\begin{cases}
x+2y-z=0, \\
2x+4y-2z=0, \\
x-y+2z=0.
\end{cases}
$$

Give all solutions in parametric form and explain why $(0,0,0)$ always satisfies a homogeneous system.

## Solution

### Given

Three homogeneous linear equations in $x,y,z$. Every right-hand side is zero.

### Find

All solution triples in parametric form, together with an explanation of the zero solution.

### Method and steps

**Step 1. Write the augmented matrix.** The rightmost column is zero:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
2 & 4 & -2 & \mid & 0 \\
1 & -1 & 2 & \mid & 0 \\
\end{pmatrix}.
$$

**Step 2. Eliminate $x$ from the lower rows.** Apply $R_2\leftarrow R_2-2R_1$ and $R_3\leftarrow R_3-R_1$:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
0 & -3 & 3 & \mid & 0 \\
\end{pmatrix}.
$$

The second equation was twice the first, so it contributed no new restriction. Interchanging rows 2 and 3 produces an echelon form:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & -3 & 3 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}.
$$

**Step 3. Identify the free variable.** The first two columns contain pivots, whereas the $z$-column has no pivot. Let $z=s$, where $s$ is any real number.

The second row gives $-3y+3z=0$, so

$$
y=z=s.
$$

The first row gives $x+2y-z=0$. Substituting $y=z=s$ gives

$$
x+2s-s=0,\qquad x=-s.
$$

Therefore every solution has the form

$$
(x,y,z)=(-s,s,s),\qquad s\in\mathbb{R}.
$$

**Step 4. Explain the zero solution.** A homogeneous equation has the form $a_1x+a_2y+a_3z=0$. When $x=y=z=0$, its left-hand side is zero regardless of the coefficients. Consequently, the zero vector solves every homogeneous system. In this example it corresponds to $s=0$.

### Verification

Substitute $x=-s$, $y=s$, and $z=s$ into all three original equations:

$$
\begin{aligned}
x+2y-z &= -s+2s-s=0, \\
2x+4y-2z &= -2s+4s-2s=0, \\
x-y+2z &= -s-s+2s=0.
\end{aligned}
$$

All equations hold for every real value of $s$.

### Answer

The system has **infinitely many solutions**, described by

$$
(x,y,z)=(-s,s,s),\qquad s\in\mathbb{R}.
$$

The trivial solution is $(0,0,0)$, obtained by taking $s=0$.
