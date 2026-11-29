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

The matrix $A$ is fixed, while $B$ has four real entries $a,b,c,d$, as stated in the question. Both matrices are of size $2\times2$.

### Find

All necessary and sufficient conditions for $AB=BA$, followed by the general form of $B$.

### Method and steps

**Step 1. Recall the meaning of commutativity.** Two matrices commute when multiplying them in either order gives the same matrix. Both products are defined because both matrices are $2\times2$. Thus we calculate $AB$ and $BA$ and compare the four corresponding entries.

**Step 2. Calculate $AB$.** Multiply each row of $A$ by each column of $B$:

$$
AB=
\begin{pmatrix}
1\cdot a+1\cdot c & 1\cdot b+1\cdot d \\
0\cdot a+1\cdot c & 0\cdot b+1\cdot d \\
\end{pmatrix}.
$$

Simplifying each entry gives

$$
AB=
\begin{pmatrix}
a+c & b+d \\
c & d \\
\end{pmatrix}.
$$

**Step 3. Calculate $BA$.** The rows of $B$ are now multiplied by the columns of $A$:

$$
BA=
\begin{pmatrix}
a\cdot1+b\cdot0 & a\cdot1+b\cdot1 \\
c\cdot1+d\cdot0 & c\cdot1+d\cdot1 \\
\end{pmatrix}.
$$

Therefore

$$
BA=
\begin{pmatrix}
a & a+b \\
c & c+d \\
\end{pmatrix}.
$$

**Step 4. Compare corresponding entries.** The equation $AB=BA$ is equivalent to the following four scalar equations:

$$
\begin{cases}
a+c=a, \\
b+d=a+b, \\
c=c, \\
d=c+d.
\end{cases}
$$

From the first equation, $c=0$. From the second, $d=a$. The third equation is always satisfied, and the fourth repeats the condition $c=0$. There is no restriction on $b$.

**Step 5. Write the general form.** Inserting $c=0$ and $d=a$ into $B$ gives

$$
B=
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix},
\qquad a,b\in\mathbb{R}.
$$

### Verification

The conditions must be sufficient as well as necessary. For an arbitrary matrix $B$ in this form, multiplication in the first order gives

$$
AB=
\begin{pmatrix}
a & a+b \\
0 & a \\
\end{pmatrix}.
$$

Multiplication in the reverse order gives

$$
BA=
\begin{pmatrix}
a & a+b \\
0 & a \\
\end{pmatrix}.
$$

The matrices agree for every real $a,b$. Therefore the two conditions found above are both necessary and sufficient.

### Answer

The matrices commute exactly when $c=0$ and $d=a$. Every such matrix has the form

$$
B=
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix},
\qquad a,b\in\mathbb{R}.
$$
