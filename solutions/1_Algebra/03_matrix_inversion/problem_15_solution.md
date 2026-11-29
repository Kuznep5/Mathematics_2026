# Exercise 15. Two Methods for Solving the Same System

## Question

For

$$
A=
\begin{pmatrix}
2 & 1 \\
1 & 3 \\
\end{pmatrix},
\qquad
b=
\begin{pmatrix}
7 \\
8 \\
\end{pmatrix}
$$

solve $Ax=b$ in two ways:

1. Using $A^{-1}b$.
2. Using Gaussian elimination.

Compare both solutions, the number of essential steps, and state which method was simpler in this example.

## Solution

### Given

The coefficient matrix $A$ and the right-hand-side vector $b$ shown in the Question. Writing $x$ for the unknown column vector, the system is

$$
\begin{cases}
2x_1+x_2=7, \\
x_1+3x_2=8.
\end{cases}
$$

### Find

The solution by the inverse-matrix method and by Gaussian elimination, together with a comparison of the results and the amount of work required.

### Method and steps

**Method 1. Solve using $A^{-1}b$.** An invertible coefficient matrix has a unique solution, obtained by multiplying the equation $Ax=b$ on the left by $A^{-1}$:

$$
x=A^{-1}b.
$$

**Step 1. Check invertibility.** For the given $2\times2$ matrix,

$$
\det A=2\cdot3-1\cdot1=6-1=5\neq0.
$$

Therefore $A^{-1}$ exists.

**Step 2. Calculate the inverse.** Use the $2\times2$ inverse formula:

$$
A^{-1}=
\frac15
\begin{pmatrix}
3 & -1 \\
-1 & 2 \\
\end{pmatrix}.
$$

**Step 3. Multiply by $b$.**

$$
x=A^{-1}b=
\frac15
\begin{pmatrix}
3 & -1 \\
-1 & 2 \\
\end{pmatrix}
\begin{pmatrix}
7 \\
8 \\
\end{pmatrix}.
$$

Multiplying each row by the column gives

$$
x=
\frac15
\begin{pmatrix}
3\cdot7+(-1)\cdot8 \\
(-1)\cdot7+2\cdot8 \\
\end{pmatrix}.
$$

Thus

$$
x=
\begin{pmatrix}
\frac{13}{5} \\
\frac95 \\
\end{pmatrix}.
$$

**Method 2. Solve using Gaussian elimination.** Gaussian elimination transforms the augmented matrix using row operations that preserve the solution set, then recovers the unknowns by back-substitution.

**Step 1. Write the augmented matrix.** The first two columns represent the coefficients of $x_1,x_2$, and the final column represents $b$:

$$
\begin{pmatrix}
2 & 1 & \mid & 7 \\
1 & 3 & \mid & 8 \\
\end{pmatrix}.
$$

**Step 2. Eliminate $x_1$ from the second row.** Apply the row operation $R_2\leftarrow R_2-\frac12 R_1$. This keeps the first equation unchanged and subtracts half of it from the second equation.

The new second row is

$$
\begin{aligned}
1-\frac12\cdot2 &=0, \\
3-\frac12\cdot1 &=\frac52, \\
8-\frac12\cdot7 &=\frac92.
\end{aligned}
$$

The resulting augmented matrix is

$$
\begin{pmatrix}
2 & 1 & \mid & 7 \\
0 & \frac52 & \mid & \frac92 \\
\end{pmatrix}.
$$

**Step 3. Back-substitute.** The second row gives

$$
\frac52 x_2=\frac92.
$$

Dividing by $\frac52$ gives

$$
x_2=\frac{9/2}{5/2}=\frac95.
$$

Substitute into the unchanged first equation:

$$
2x_1+\frac95=7.
$$

Subtract $\frac95$ from both sides and divide by $2$:

$$
2x_1=\frac{35}{5}-\frac95=\frac{26}{5}.
$$

Therefore

$$
x_1=\frac{13}{5}.
$$

The solution from Gaussian elimination is

$$
x=
\begin{pmatrix}
\frac{13}{5} \\
\frac95 \\
\end{pmatrix}.
$$

**Comparison of methods.** Both methods produce exactly the same unique solution. For the inverse method, the essential stages were checking the determinant, constructing $A^{-1}$, and multiplying $A^{-1}$ by $b$. For Gaussian elimination, one row-elimination operation followed by back-substitution was sufficient. Thus Gaussian elimination required less work for this single small system. The inverse method becomes more useful when the same matrix $A$ is used with several different right-hand sides, because its inverse can be reused.

### Verification

Substitute the solution into each original equation:

$$
\begin{aligned}
2x_1+x_2 &=2\cdot\frac{13}{5}+\frac95 \\
&=\frac{26}{5}+\frac95=7, \\
x_1+3x_2 &=\frac{13}{5}+3\cdot\frac95 \\
&=\frac{13}{5}+\frac{27}{5}=8.
\end{aligned}
$$

Both equations hold, so the result is correct.

### Answer

$$
x=
\begin{pmatrix}
\frac{13}{5} \\
\frac95 \\
\end{pmatrix}.
$$

Both methods agree; Gaussian elimination is simpler for this particular system with one right-hand side.
