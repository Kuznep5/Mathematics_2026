# Exercise 13. Determinant by Elimination

## Question

Compute the determinant

$$
A=
\begin{pmatrix}
1 & 2 & 3 \\
2 & 5 & 7 \\
1 & 0 & 2 \\
\end{pmatrix}
$$

using elimination. Record the effect of every row operation used on the value of the determinant.

## Solution

### Given

The square matrix

$$
A=
\begin{pmatrix}
1 & 2 & 3 \\
2 & 5 & 7 \\
1 & 0 & 2 \\
\end{pmatrix}.
$$

### Find

The value of $\det A$ by elimination, with an explicit statement of how every row operation affects the determinant.

### Method and steps

**Step 1. Choose a pivot and eliminate the second-row entry below it.** The first pivot is $1$ in the first row. The entry $2$ beneath it can be eliminated by replacing the second row with the second row minus twice the first:

$$
R_2\leftarrow R_2-2R_1.
$$

The calculation of the new row is

$$
(2,5,7)-2(1,2,3)=(0,1,1).
$$

Therefore

$$
A_1=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
1 & 0 & 2 \\
\end{pmatrix}.
$$

**Effect on determinant:** this is a row replacement by adding a multiple of a different row, so $\det A_1=\det A$.

**Step 2. Eliminate the third-row entry below the first pivot.** Subtract the first row from the third:

$$
R_3\leftarrow R_3-R_1.
$$

The new row is

$$
(1,0,2)-(1,2,3)=(0,-2,-1).
$$

The matrix becomes

$$
A_2=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & -2 & -1 \\
\end{pmatrix}.
$$

**Effect on determinant:** this is another determinant-preserving row replacement, so $\det A_2=\det A_1$.

**Step 3. Eliminate the entry below the second pivot.** The second pivot is the $1$ in row 2. Add twice row 2 to row 3:

$$
R_3\leftarrow R_3+2R_2.
$$

The new row is

$$
(0,-2,-1)+2(0,1,1)=(0,0,1).
$$

This gives an upper-triangular matrix:

$$
U=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 0 & 1 \\
\end{pmatrix}.
$$

**Effect on determinant:** adding a multiple of another row does not change it, so $\det U=\det A_2$.

**Step 4. Multiply the diagonal entries.** Every operation above preserved the determinant; no row swaps or row scalings were used. Therefore

$$
\det A=\det U=1\cdot1\cdot1=1.
$$

### Verification

For an independent check, expand the determinant of the original matrix along its first row:

$$
\begin{aligned}
\det A&=1(5\cdot2-7\cdot0)-2(2\cdot2-7\cdot1)+3(2\cdot0-5\cdot1) \\
&=10-2(-3)+3(-5) \\
&=10+6-15=1.
\end{aligned}
$$

Both methods give the same result.

### Answer

$$
\det A=1.
$$

All three elimination steps were determinant-preserving row replacements.
