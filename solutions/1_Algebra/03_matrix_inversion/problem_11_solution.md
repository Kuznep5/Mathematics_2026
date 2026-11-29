# Exercise 11. Parameter and Invertibility

## Question

For

$$
A(t)=
\begin{pmatrix}
1 & t \\
t & 1 \\
\end{pmatrix}
$$

find all $t$ for which the matrix is invertible, and then give a formula for $A(t)^{-1}$. Explain what happens to this formula at the excluded values.

## Solution

### Given

The parameter-dependent $2\times2$ matrix $A(t)$ shown in the Question, where $t$ is a real number.

### Find

All values of $t$ for which $A(t)$ is invertible, its inverse for those values, and an explanation of the excluded cases.

### Method and steps

**Step 1. Recall the invertibility criterion.** A square matrix has an inverse exactly when its determinant is nonzero. For a $2\times2$ matrix, the determinant is the product of the main diagonal entries minus the product of the other diagonal entries.

$$
\det
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}
=ad-bc.
$$

**Step 2. Compute the determinant.** For $A(t)$, the diagonal entries are both $1$ and the off-diagonal entries are both $t$. Therefore

$$
\begin{aligned}
\det A(t) &= 1\cdot1-t\cdot t \\
&=1-t^2 \\
&=(1-t)(1+t).
\end{aligned}
$$

The determinant vanishes when $t=1$ or $t=-1$. Thus the matrix is invertible for every real $t$ except these two values:

$$
t\neq1,\qquad t\neq-1.
$$

**Step 3. Apply the inverse formula.** If the determinant of a $2\times2$ matrix is nonzero, its inverse is obtained by interchanging the diagonal entries, changing the signs of the off-diagonal entries, and dividing by the determinant.

$$
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}^{-1}=
\frac{1}{ad-bc}
\begin{pmatrix}
d & -b \\
-c & a \\
\end{pmatrix}.
$$

For this matrix, the resulting inverse is

$$
A(t)^{-1}=
\frac{1}{1-t^2}
\begin{pmatrix}
1 & -t \\
-t & 1 \\
\end{pmatrix},\qquad t\neq\pm1.
$$

**Step 4. Explain the excluded values.** At $t=1$, the matrix has two identical rows. At $t=-1$, the second row is the negative of the first row. Both matrices therefore have linearly dependent rows:

$$
A(1)=
\begin{pmatrix}
1 & 1 \\
1 & 1 \\
\end{pmatrix},
\qquad
A(-1)=
\begin{pmatrix}
1 & -1 \\
-1 & 1 \\
\end{pmatrix}.
$$

Consequently, neither matrix is invertible. The formula also becomes undefined because its denominator $1-t^2$ equals zero at both values. This is a genuine failure of invertibility, not a removable algebraic issue.

### Verification

For $t\neq\pm1$, multiply the proposed inverse by $A(t)$. The diagonal entries in the numerator become $1-t^2$ and both off-diagonal entries become zero:

$$
A(t)
\begin{pmatrix}
1 & -t \\
-t & 1 \\
\end{pmatrix}=
\begin{pmatrix}
1-t^2 & -t+t \\
t-t & 1-t^2 \\
\end{pmatrix}.
$$

Thus

$$
A(t)A(t)^{-1}=
\frac{1}{1-t^2}
\begin{pmatrix}
1-t^2 & 0 \\
0 & 1-t^2 \\
\end{pmatrix}
=I.
$$

The reverse product likewise has diagonal entries $1-t^2$ and zero off-diagonal entries, so $A(t)^{-1}A(t)=I$. The inverse formula is verified.

### Answer

The matrix is invertible for all real $t$ with $t\neq\pm1$, and

$$
A(t)^{-1}=
\frac{1}{1-t^2}
\begin{pmatrix}
1 & -t \\
-t & 1 \\
\end{pmatrix}.
$$

At $t=\pm1$, the determinant is zero, the rows are dependent, and the inverse does not exist.
