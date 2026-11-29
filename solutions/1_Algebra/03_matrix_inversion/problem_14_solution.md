# Exercise 14. A Matrix That Is Its Own Inverse

## Question

Assume that a square matrix $A$ satisfies

$$
A^2=I.
$$

Show that

$$
A^{-1}=A.
$$

Then give an example of a $2\times2$ matrix different from $I$ and $-I$ that satisfies this condition, and verify it by multiplication.

## Solution

### Given

A square matrix $A$ satisfying $A^2=I$.

### Find

A proof that $A$ equals its own inverse, together with a concrete $2\times2$ example distinct from both $I$ and $-I$ and a direct multiplication check.

### Method and steps

**Step 1. Recall the definition of the inverse.** A square matrix $B$ is an inverse of $A$ if both products equal the identity matrix:

$$
AB=I,\qquad BA=I.
$$

**Step 2. Use the given condition.** By the definition of the matrix square,

$$
A^2=AA.
$$

The assumption $A^2=I$ therefore says

$$
AA=I.
$$

Taking $B=A$ makes both products $AB$ and $BA$ equal to $AA=I$. Hence $A$ is invertible and, by uniqueness of the inverse,

$$
A^{-1}=A.
$$

A matrix with this property is called *involutory*; applying it twice restores the original vector.

**Step 3. Construct a nontrivial $2\times2$ example.** Consider the matrix that swaps the coordinates of a vector:

$$
A=
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix}.
$$

This matrix is neither $I$ nor $-I$, since both $I$ and $-I$ are diagonal, whereas this matrix has nonzero off-diagonal entries.

**Step 4. Verify the property by multiplication.** Compute the matrix square:

$$
A^2=
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix}.
$$

Using row-by-column multiplication,

$$
A^2=
\begin{pmatrix}
0\cdot0+1\cdot1 & 0\cdot1+1\cdot0 \\
1\cdot0+0\cdot1 & 1\cdot1+0\cdot0 \\
\end{pmatrix}.
$$

Therefore

$$
A^2=
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}=I.
$$

### Verification

On a general vector, this matrix acts by swapping the two coordinates:

$$
A
\begin{pmatrix}
x \\
y \\
\end{pmatrix}=
\begin{pmatrix}
y \\
x \\
\end{pmatrix}.
$$

Applying $A$ once more swaps them back, producing the original vector. This geometric interpretation agrees with the identity $A^2=I$.

### Answer

Every square matrix satisfying $A^2=I$ is its own inverse. One valid example is

$$
A=A^{-1}=
\begin{pmatrix}
0 & 1 \\
1 & 0 \\
\end{pmatrix},
$$

because $A^2=I$ and $A\neq I$, $A\neq-I$.
