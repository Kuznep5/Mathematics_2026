# Exercise 11. When Do Matrices Commute?

## Question

Given

$$
A=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix},\qquad
B=
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}.
$$

Find the conditions on $a,b,c,d$ under which $AB=BA$. Describe the general form of all such matrices $B$.

## Solution

### Given

The fixed $2\times2$ matrix $A$ and the general $2\times2$ matrix $B$, whose entries $a,b,c,d$ are real numbers.

### Find

All conditions on the entries of $B$ that make matrix multiplication commutative in this particular case, and the general form of every possible $B$.

### Method and steps

**Step 1. Recall the condition for commutativity.** Matrix multiplication is not commutative in general. For these two matrices to commute, both products must be defined and their corresponding entries must be equal:

$$
AB=BA.
$$

Both products are defined because both matrices have size $2\times2$. We therefore compute the products separately and compare their entries.

**Step 2. Compute $AB$.** Each entry is found by multiplying a row of $A$ by a column of $B$:

$$
AB=
\begin{pmatrix}
1\cdot a+1\cdot c & 1\cdot b+1\cdot d \\
0\cdot a+1\cdot c & 0\cdot b+1\cdot d \\
\end{pmatrix}
=
\begin{pmatrix}
a+c & b+d \\
c & d \\
\end{pmatrix}.
$$

**Step 3. Compute $BA$.** The order of the factors is now reversed, so the rows of $B$ are multiplied by the columns of $A$:

$$
BA=
\begin{pmatrix}
a\cdot1+b\cdot0 & a\cdot1+b\cdot1 \\
c\cdot1+d\cdot0 & c\cdot1+d\cdot1 \\
\end{pmatrix}
=
\begin{pmatrix}
a & a+b \\
c & c+d \\
\end{pmatrix}.
$$

**Step 4. Compare corresponding entries.** Equality of matrices means equality at every position. Thus

$$
\begin{cases}
a+c=a, \\
b+d=a+b, \\
c=c, \\
d=c+d.
\end{cases}
$$

The first equation gives $c=0$. The second gives $d=a$. The third equation is automatically true, and the fourth again gives $c=0$. There is no condition on $b$.

Consequently, the necessary conditions are

$$
c=0,\qquad d=a.
$$

**Step 5. Write the general matrix.** Substituting these conditions into $B$ yields

$$
B=
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix},
\qquad a,b\in\mathbb{R}.
$$

The entries $a$ and $b$ are arbitrary real numbers. In particular, $B$ is not required to be invertible.

### Verification

To check that the conditions are also sufficient, multiply the matrices again using this general form:

$$
AB=
\begin{pmatrix}
a & a+b \\
0 & a \\
\end{pmatrix},\qquad
BA=
\begin{pmatrix}
a & a+b \\
0 & a \\
\end{pmatrix}.
$$

Both products agree for every real $a,b$. Hence the derived conditions are both necessary and sufficient.

### Answer

The matrices commute exactly when $c=0$ and $d=a$. All solutions have the form

$$
B=
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix},
\qquad a,b\in\mathbb{R}.
$$

