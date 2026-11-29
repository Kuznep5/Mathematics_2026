# Exercise 14. A System of Equations and the Determinant

## Question

Consider the system $Ax=b$, where

$$
A=
\begin{pmatrix}
1 & 2 \\
k & 4 \\
\end{pmatrix}.
$$

For which values of $k$ does the system have exactly one solution for every $b$? For the remaining value, give an example of a right-hand side $b$ for which the system has infinitely many solutions, and an example for which it has no solution.

## Solution

### Given

The parameter-dependent coefficient matrix

$$
A=
\begin{pmatrix}
1 & 2 \\
k & 4 \\
\end{pmatrix},
\qquad
x=
\begin{pmatrix}
x_1 \\
x_2 \\
\end{pmatrix},
\qquad
b=
\begin{pmatrix}
b_1 \\
b_2 \\
\end{pmatrix}.
$$

Thus $Ax=b$ represents the system

$$
\begin{cases}
x_1+2x_2=b_1, \\
kx_1+4x_2=b_2.
\end{cases}
$$

### Find

All values of $k$ that give one solution for **every** right-hand side $b$, and, for the exceptional value, one example with infinitely many solutions and another with no solution.

### Method and steps

**Step 1. Apply the determinant criterion for uniqueness.** A square linear system $Ax=b$ has exactly one solution for every right-hand side $b$ if and only if $A$ is invertible, which is equivalent to $\det A\ne0$. For this $2\times2$ matrix,

$$
\det A=1\cdot4-2\cdot k=4-2k.
$$

Therefore the unique-solution condition is

$$
4-2k\ne0.
$$

This gives $k\ne2$.

**Step 2. Examine the exceptional parameter.** When $k=2$, the coefficient matrix is

$$
A=
\begin{pmatrix}
1 & 2 \\
2 & 4 \\
\end{pmatrix}.
$$

Its second row is twice its first row. The equations become

$$
\begin{cases}
x_1+2x_2=b_1, \\
2x_1+4x_2=b_2.
\end{cases}
$$

The left side of the second equation is twice the left side of the first. Whether the system is consistent therefore depends on the relationship between $b_1$ and $b_2$.

**Step 3. Give an example with infinitely many solutions.** Choose

$$
b=
\begin{pmatrix}
3 \\
6 \\
\end{pmatrix}.
$$

The system becomes

$$
\begin{cases}
x_1+2x_2=3, \\
2x_1+4x_2=6.
\end{cases}
$$

The second equation is exactly twice the first, so it imposes no new restriction. Set the free variable $x_2=s$. Then

$$
x_1=3-2s.
$$

Consequently, all solutions have the parametric form

$$
x=
\begin{pmatrix}
3-2s \\
s \\
\end{pmatrix},\qquad s\in\mathbb R.
$$

Since $s$ can be any real number, there are infinitely many solutions.

**Step 4. Give an example with no solution.** Choose instead

$$
b=
\begin{pmatrix}
3 \\
7 \\
\end{pmatrix}.
$$

Now the equations are

$$
\begin{cases}
x_1+2x_2=3, \\
2x_1+4x_2=7.
\end{cases}
$$

Twice the first equation requires $2x_1+4x_2=6$, but the second requires $2x_1+4x_2=7$. Since $6\ne7$, no pair $(x_1,x_2)$ can satisfy both equations.

### Verification

For the infinitely-many-solutions example, substitute the parametric solution:

$$
(3-2s)+2s=3.
$$

The second equation is also satisfied because $2(3-2s)+4s=6$. For the inconsistent example, subtracting twice the first equation from the second yields $0=7-6=1$, a contradiction.

These examples establish both possible outcomes at $k=2$; a unique solution cannot occur there because the coefficient matrix is singular.

### Answer

The system has exactly one solution for every $b$ precisely when $k\ne2$. For $k=2$, choosing $b=(3,6)^T$ gives infinitely many solutions, while choosing $b=(3,7)^T$ gives no solution.
