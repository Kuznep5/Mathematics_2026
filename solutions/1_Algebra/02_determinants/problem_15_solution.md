# Exercise 15. Combining Determinant Properties

## Question

Let $A$ and $B$ be invertible $2\times2$ matrices with

$$
\det A=-2,\qquad \det B=3.
$$

Without finding the entries of the matrices, compute

$$
\det\left(B^{-1}A^TB\right).
$$

State the determinant properties you use in order and explain why the factors involving $B$ eventually cancel.

## Solution

### Given

The matrices $A$ and $B$ are invertible and have size $2\times2$. Their determinants are

$$
\det A=-2,\qquad \det B=3.
$$

### Find

The determinant of $B^{-1}A^TB$ without determining any matrix entries, and a justification of each property used, including the cancellation of the factors involving $B$.

### Method and steps

**Step 1. Use the determinant-of-a-product property.** For square matrices of the same size, the determinant of a product is the product of the determinants, so

$$
\det\left(B^{-1}A^TB\right)=\det\left(B^{-1}\right)\det\left(A^T\right)\det B.
$$

This separates the expression into three factors whose determinants are known or can be found from a standard property.

**Step 2. Use the inverse-matrix property.** Because $B$ is invertible and $\det B=3\ne0$, the determinant of its inverse is the reciprocal:

$$
\det\left(B^{-1}\right)=\frac{1}{\det B}=\frac13.
$$

**Step 3. Use the transpose property.** Transposing a square matrix does not change its determinant. Thus

$$
\det\left(A^T\right)=\det A=-2.
$$

**Step 4. Substitute and simplify.** Replace each factor with its known value:

$$
\begin{aligned}
\det\left(B^{-1}A^TB\right)&=\frac13\cdot(-2)\cdot3 \\
&=-2.
\end{aligned}
$$

**Step 5. Explain why the $B$ factors cancel.** The key cancellation is

$$
\det\left(B^{-1}\right)\det B=\frac{1}{\det B}\det B=1.
$$

The numerical value $3$ is not essential for the cancellation; only $\det B\ne0$ is required. Therefore the determinant of $B^{-1}A^TB$ always equals $\det(A^T)=\det A$ whenever $B$ is invertible and the matrices have compatible sizes.

### Verification

The multiplicative property also gives

$$
\det\left(B^{-1}B\right)=\det I=1.
$$

Since $\det(B^{-1})=1/3$ and $\det B=3$, their product is indeed $1$. Hence the remaining determinant is that of $A^T$, which equals $-2$, as calculated.

### Answer

$$
\det\left(B^{-1}A^TB\right)=-2.
$$
