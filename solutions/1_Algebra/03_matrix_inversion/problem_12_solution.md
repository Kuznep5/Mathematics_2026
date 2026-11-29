# Exercise 12. Finding Inverses Without Starting from Scratch

## Question

It is known that

$$
A^{-1}=
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix}.
$$

Without finding $A$, compute $(3A)^{-1}$, $(A^T)^{-1}$, and $(A^2)^{-1}$. Justify each result using the appropriate property.

## Solution

### Given

The inverse matrix $A^{-1}$ shown in the Question. Since an inverse is given, $A$ is invertible.

### Find

The inverses of $3A$, $A^T$, and $A^2$ without calculating the original matrix $A$.

### Method and steps

**Step 1. Find $(3A)^{-1}$.** For any nonzero scalar $c$ and invertible matrix $A$, multiplying the matrix by $c$ changes the inverse by a factor of $1/c$:

$$
(cA)^{-1}=\frac{1}{c}A^{-1}.
$$

This works because $(cA)(\frac1c A^{-1})=AA^{-1}=I$. With $c=3$,

$$
(3A)^{-1}=
\frac13
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix}.
$$

Multiplying each entry by $\frac13$ gives

$$
(3A)^{-1}=
\begin{pmatrix}
\frac23 & -\frac13 \\
-1 & \frac23 \\
\end{pmatrix}.
$$

**Step 2. Find $(A^T)^{-1}$.** Transposition and inversion can be performed in either order:

$$
(A^T)^{-1}=(A^{-1})^T.
$$

The first row of $A^{-1}$ becomes the first column of its transpose, and the second row becomes the second column. Therefore

$$
(A^T)^{-1}=
\begin{pmatrix}
2 & -3 \\
-1 & 2 \\
\end{pmatrix}.
$$

The property follows from transposing $AA^{-1}=I$: since $(XY)^T=Y^TX^T$, the product $(A^{-1})^TA^T$ equals $I$, and similarly $A^T(A^{-1})^T=I$.

**Step 3. Find $(A^2)^{-1}$.** The inverse of a product reverses the order of its factors. When the two factors are both $A$, this gives

$$
(A^2)^{-1}=A^{-1}A^{-1}=(A^{-1})^2.
$$

Compute this product from the given inverse, without finding $A$:

$$
(A^{-1})^2=
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix}
\begin{pmatrix}
2 & -1 \\
-3 & 2 \\
\end{pmatrix}.
$$

Each entry is a row of the first matrix multiplied by a column of the second:

$$
(A^{-1})^2=
\begin{pmatrix}
2\cdot2+(-1)(-3) & 2(-1)+(-1)2 \\
(-3)2+2(-3) & (-3)(-1)+2\cdot2 \\
\end{pmatrix}.
$$

Simplifying gives

$$
(A^2)^{-1}=
\begin{pmatrix}
7 & -4 \\
-12 & 7 \\
\end{pmatrix}.
$$

### Verification

No reconstruction of $A$ is needed. The three inverse properties themselves show that the computed matrices undo the corresponding transformations:

$$
(3A)\left(\frac13A^{-1}\right)=AA^{-1}=I.
$$

$$
A^T(A^{-1})^T=(A^{-1}A)^T=I.
$$

$$
A^2(A^{-1})^2=A(AA^{-1})A^{-1}=I.
$$

The reverse products also equal $I$ by the same inverse identities. The numeric multiplication in Step 3 confirms the entries of $(A^{-1})^2$.

### Answer

$$
(3A)^{-1}=
\begin{pmatrix}
\frac23 & -\frac13 \\
-1 & \frac23 \\
\end{pmatrix}.
$$

$$
(A^T)^{-1}=
\begin{pmatrix}
2 & -3 \\
-1 & 2 \\
\end{pmatrix}.
$$

$$
(A^2)^{-1}=
\begin{pmatrix}
7 & -4 \\
-12 & 7 \\
\end{pmatrix}.
$$
