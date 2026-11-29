# Exercise 13. Undoing a Composite Transformation

## Question

The matrices

$$
S=
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix},
\qquad
H=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
$$

describe nonuniform scaling and shear. For $T=HS$, find $T^{-1}$ in two ways:

1. First compute $T$, then its inverse.
2. Use $(HS)^{-1}=S^{-1}H^{-1}$.

Compare the results. Additionally compute $H^{-1}S^{-1}$ and verify that the incorrect order gives a different matrix. Explain the rule: when undoing a composition of operations, undo them from the end.

## Solution

### Given

The scaling matrix $S$, the shear matrix $H$, and their composition $T=HS$ from the Question. Both matrices are invertible because their determinants are nonzero.

### Find

The inverse $T^{-1}$ by two methods; the product $H^{-1}S^{-1}$; and a geometric explanation of the reversed order.

### Method and steps

**Step 1. Compute $T=HS$.** A product acts on a vector from right to left, so $S$ acts first and $H$ acts second. Multiply the matrices:

$$
HS=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix}.
$$

Using row-by-column multiplication gives

$$
T=
\begin{pmatrix}
1\cdot2+1\cdot0 & 1\cdot0+1\cdot1 \\
0\cdot2+1\cdot0 & 0\cdot0+1\cdot1 \\
\end{pmatrix}=
\begin{pmatrix}
2 & 1 \\
0 & 1 \\
\end{pmatrix}.
$$

**Step 2. Method 1: invert the resulting matrix.** The determinant is

$$
\det T=2\cdot1-1\cdot0=2\neq0.
$$

For a $2\times2$ matrix, the inverse formula swaps the main diagonal entries, changes the signs of the other two entries, and divides by the determinant. Therefore

$$
T^{-1}=
\frac12
\begin{pmatrix}
1 & -1 \\
0 & 2 \\
\end{pmatrix}.
$$

After distributing $\frac12$, the first result is

$$
T^{-1}=
\begin{pmatrix}
\frac12 & -\frac12 \\
0 & 1 \\
\end{pmatrix}.
$$

**Step 3. Method 2: invert the factors separately.** The inverse of a diagonal scaling matrix is obtained by taking reciprocal scaling factors:

$$
S^{-1}=
\begin{pmatrix}
\frac12 & 0 \\
0 & 1 \\
\end{pmatrix}.
$$

The shear $H$ adds the second coordinate to the first, so $H^{-1}$ must subtract it. This gives

$$
H^{-1}=
\begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix}.
$$

Now apply the inverse-of-a-product rule:

$$
(HS)^{-1}=S^{-1}H^{-1}.
$$

Compute the product in precisely this order:

$$
S^{-1}H^{-1}=
\begin{pmatrix}
\frac12 & 0 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix}.
$$

This gives

$$
S^{-1}H^{-1}=
\begin{pmatrix}
\frac12 & -\frac12 \\
0 & 1 \\
\end{pmatrix}.
$$

The result matches Method 1 entry by entry.

**Step 4. Show that the other order is incorrect.** Compute the reversed product $H^{-1}S^{-1}$:

$$
H^{-1}S^{-1}=
\begin{pmatrix}
1 & -1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
\frac12 & 0 \\
0 & 1 \\
\end{pmatrix}.
$$

The result is

$$
H^{-1}S^{-1}=
\begin{pmatrix}
\frac12 & -1 \\
0 & 1 \\
\end{pmatrix}.
$$

Its upper-right entry is $-1$, whereas the upper-right entry of $T^{-1}$ is $-\frac12$. Therefore $H^{-1}S^{-1}\neq T^{-1}$.

**Step 5. Explain the order geometrically.** The transformation $T=HS$ first doubles the horizontal coordinate by $S$, then adds the vertical coordinate to the horizontal coordinate by $H$. To return to the original point, the shear must be undone first, with $H^{-1}$, and the scaling second, with $S^{-1}$. Reading a product from right to left, that is exactly $S^{-1}H^{-1}$.

### Verification

Multiply the two results from Methods 1 and 2 by $T$:

$$
TT^{-1}=
\begin{pmatrix}
2 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
\frac12 & -\frac12 \\
0 & 1 \\
\end{pmatrix}.
$$

Computing the entries gives

$$
TT^{-1}=
\begin{pmatrix}
2\cdot\frac12+1\cdot0 & 2\left(-\frac12\right)+1\cdot1 \\
0\cdot\frac12+1\cdot0 & 0\left(-\frac12\right)+1\cdot1 \\
\end{pmatrix}=
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}=I.
$$

For the incorrect order, the upper-right entry of $T(H^{-1}S^{-1})$ is $2(-1)+1\cdot1=-1$, not zero; it cannot be the identity matrix.

### Answer

Both correct methods give

$$
T^{-1}=S^{-1}H^{-1}=
\begin{pmatrix}
\frac12 & -\frac12 \\
0 & 1 \\
\end{pmatrix}.
$$

The incorrect order gives

$$
H^{-1}S^{-1}=
\begin{pmatrix}
\frac12 & -1 \\
0 & 1 \\
\end{pmatrix},
$$

which does not undo $T$. A composition must be reversed in the opposite order of its original operations.
