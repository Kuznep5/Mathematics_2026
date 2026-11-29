# Exercise 12. A Parameter Revealed by a Row Operation

## Question

For

$$
A(t)=
\begin{pmatrix}
1 & 2 & 3 \\
2 & 4 & t \\
0 & 1 & 1 \\
\end{pmatrix}
$$

find the values of $t$ for which the matrix is not invertible.

Before computing the determinant, perform the operation

$$
R_2\leftarrow R_2-2R_1
$$

and use the resulting structure. At the end, explain what special thing happens to the rows for the value of the parameter you found.

## Solution

### Given

The parameter-dependent square matrix

$$
A(t)=
\begin{pmatrix}
1 & 2 & 3 \\
2 & 4 & t \\
0 & 1 & 1 \\
\end{pmatrix}.
$$

### Find

All values of $t$ for which $A(t)$ is not invertible, using the specified row operation, and an explanation of the row dependence at the exceptional value.

### Method and steps

**Step 1. Apply the required row operation.** Replace the second row by the second row minus twice the first row:

$$
R_2\leftarrow R_2-2R_1.
$$

Entry by entry, the result is

$$
(2,4,t)-2(1,2,3)=(2-2,\,4-4,\,t-6)=(0,0,t-6).
$$

The new matrix is

$$
A_1(t)=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 0 & t-6 \\
0 & 1 & 1 \\
\end{pmatrix}.
$$

Adding a multiple of one row to a different row does not change the determinant. Hence $\det A(t)=\det A_1(t)$.

**Step 2. Compute the determinant using the zeros.** Expand along the first column. Only its first entry is nonzero, so the original $3\times3$ determinant reduces to a $2\times2$ determinant:

$$
\det A(t)=1\cdot\det
\begin{pmatrix}
0 & t-6 \\
1 & 1 \\
\end{pmatrix}.
$$

For a $2\times2$ matrix, the determinant is the product of the main diagonal minus the product of the other diagonal. Therefore

$$
\begin{aligned}
\det A(t)&=0\cdot1-(t-6)\cdot1 \\
&=6-t.
\end{aligned}
$$

**Step 3. Use the invertibility criterion.** A square matrix is not invertible exactly when its determinant is zero. Thus

$$
6-t=0.
$$

Solving this equation gives

$$
t=6.
$$

For every $t\ne6$ the determinant is nonzero, so the matrix is invertible.

**Step 4. Explain the special row dependence.** At $t=6$, the original second row is

$$
R_2=(2,4,6)=2(1,2,3)=2R_1.
$$

Thus the first and second rows are linearly dependent. The required row operation produces a zero row, so the determinant must be zero and the matrix cannot be invertible.

### Verification

Substitute $t=6$ into the simplified matrix:

$$
A_1(6)=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 0 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}.
$$

This zero row confirms that $\det A(6)=0$. As a nonexceptional check, at $t=5$ the formula gives $\det A(5)=6-5=1\ne0$, so $A(5)$ is invertible.

### Answer

$$
t=6.
$$

Only at $t=6$ does the matrix lose invertibility; in that case its second row is twice its first row.
