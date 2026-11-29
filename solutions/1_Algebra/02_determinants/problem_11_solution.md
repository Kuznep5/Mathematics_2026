# Exercise 11. Shortening the Calculation with Row Operations

## Question

Compute

$$
\det
\begin{pmatrix}
1 & 2 & 3 \\
1 & 3 & 4 \\
1 & 4 & 6 \\
\end{pmatrix}
$$

by first performing row operations that create as many zeros as possible. State which operations do not change the determinant.

## Solution

### Given

The matrix

$$
A=
\begin{pmatrix}
1 & 2 & 3 \\
1 & 3 & 4 \\
1 & 4 & 6 \\
\end{pmatrix}.
$$

### Find

The value of $\det A$ using row operations to create zeros, together with an explanation of which row operations preserve the determinant.

### Method and steps

**Step 1. Recall the determinant-preserving row operation.** Adding a multiple of one row to a different row does not change the determinant. In particular, replacing $R_i$ by $R_i+cR_j$ for $i\ne j$ leaves the determinant unchanged. This allows zeros to be created below the first pivot without expanding the original $3\times3$ determinant.

**Step 2. Eliminate the entries below the first pivot.** The first entry in the first row is $1$. Subtract this row from the second row:

$$
R_2\leftarrow R_2-R_1.
$$

The new second row is $(1-1,\,3-2,\,4-3)=(0,1,1)$, so the matrix becomes

$$
A_1=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
1 & 4 & 6 \\
\end{pmatrix}.
$$

This row replacement does not change the determinant: $\det A_1=\det A$.

Next subtract the first row from the third row:

$$
R_3\leftarrow R_3-R_1.
$$

The new third row is $(1-1,\,4-2,\,6-3)=(0,2,3)$, giving

$$
A_2=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 2 & 3 \\
\end{pmatrix}.
$$

Again, the determinant is unchanged: $\det A_2=\det A_1$.

**Step 3. Eliminate the entry below the second pivot.** The second pivot is $1$ in the second row. Subtract twice that row from the third row:

$$
R_3\leftarrow R_3-2R_2.
$$

The third row becomes $(0-2\cdot0,\,2-2\cdot1,\,3-2\cdot1)=(0,0,1)$, so

$$
U=
\begin{pmatrix}
1 & 2 & 3 \\
0 & 1 & 1 \\
0 & 0 & 1 \\
\end{pmatrix}.
$$

This operation also preserves the determinant. Therefore $\det A=\det U$.

**Step 4. Use the triangular-matrix rule.** The matrix $U$ is upper triangular. The determinant of a triangular matrix is the product of its diagonal entries:

$$
\det A=\det U=1\cdot1\cdot1=1.
$$

### Verification

As an independent check, expand the original determinant along its first row:

$$
\begin{aligned}
\det A &=1(3\cdot6-4\cdot4)-2(1\cdot6-4\cdot1)+3(1\cdot4-3\cdot1) \\
&=(18-16)-2(6-4)+3(4-3) \\
&=2-4+3=1.
\end{aligned}
$$

The direct calculation agrees with the elimination method. All three row operations had the form $R_i\leftarrow R_i+cR_j$ with $i\ne j$, so none changed the determinant. A row swap would change its sign, while multiplying a row by a scalar would multiply the determinant by that scalar; neither operation was needed here.

### Answer

$$
\det A=1.
$$
