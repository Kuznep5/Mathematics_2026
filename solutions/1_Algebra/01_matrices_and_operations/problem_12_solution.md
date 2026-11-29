# Exercise 12. Formula for a Matrix Power

## Question

Let

$$
A=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}.
$$

Compute $A^2$, $A^3$, and $A^4$, and use them to formulate a conjecture for $A^n$. Then do not stop after checking one more case: assume the formula is true for $n$, multiply by $A$, and explain why you obtain exactly the formula for $n+1$.

## Solution

### Given

The matrix $A$ is

$$
A=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}.
$$

### Find

The powers $A^2$, $A^3$, $A^4$, a formula for $A^n$, and a proof of that formula by induction.

### Method and steps

**Step 1. Compute $A^2$.** The square $A^2=AA$ is found using row-by-column multiplication:

$$
A^2=
\begin{pmatrix}
1\cdot1+1\cdot0 & 1\cdot1+1\cdot1 \\
0\cdot1+1\cdot0 & 0\cdot1+1\cdot1 \\
\end{pmatrix}.
$$

Hence

$$
A^2=
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix}.
$$

**Step 2. Compute $A^3$.** Multiply the known matrix $A^2$ by $A$. The upper-right entry is $1\cdot1+2\cdot1=3$:

$$
A^3=A^2A=
\begin{pmatrix}
1\cdot1+2\cdot0 & 1\cdot1+2\cdot1 \\
0\cdot1+1\cdot0 & 0\cdot1+1\cdot1 \\
\end{pmatrix}.
$$

Therefore

$$
A^3=
\begin{pmatrix}
1 & 3 \\
0 & 1 \\
\end{pmatrix}.
$$

**Step 3. Compute $A^4$.** Multiply $A^3$ by $A$ in the same way:

$$
A^4=A^3A=
\begin{pmatrix}
1\cdot1+3\cdot0 & 1\cdot1+3\cdot1 \\
0\cdot1+1\cdot0 & 0\cdot1+1\cdot1 \\
\end{pmatrix}.
$$

Thus

$$
A^4=
\begin{pmatrix}
1 & 4 \\
0 & 1 \\
\end{pmatrix}.
$$

**Step 4. Formulate a conjecture.** The upper-right entry is $2$, $3$, or $4$ in the corresponding power, while the other entries remain unchanged. This suggests

$$
A^n=
\begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix},
\qquad n=0,1,2,\ldots.
$$

Checking particular powers only suggests the pattern. A proof is required for every nonnegative integer $n$.

**Step 5. Verify the base case.** For $n=0$, a square matrix to the zeroth power equals the identity matrix:

$$
A^0=I=
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}.
$$

This is the proposed formula with $n=0$.

**Step 6. Prove the induction step.** Assume the formula is true for some integer $n\geq0$. Then

$$
A^n=
\begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix}.
$$

To obtain the next power, multiply this matrix by $A$. Row-by-column multiplication gives

$$
A^{n+1}=A^nA=
\begin{pmatrix}
1\cdot1+n\cdot0 & 1\cdot1+n\cdot1 \\
0\cdot1+1\cdot0 & 0\cdot1+1\cdot1 \\
\end{pmatrix}.
$$

After simplifying,

$$
A^{n+1}=
\begin{pmatrix}
1 & n+1 \\
0 & 1 \\
\end{pmatrix}.
$$

This is exactly the claimed formula with $n$ replaced by $n+1$. The upper-right entry increases by one, and the other entries stay the same.

### Verification

The base case is true, and the induction step proves that the formula remains true when the exponent increases by one. Mathematical induction therefore establishes the result for every $n\geq0$. The cases $n=2,3,4$ agree with the direct calculations above.

### Answer

$$
A^2=
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix}.
$$

$$
A^3=
\begin{pmatrix}
1 & 3 \\
0 & 1 \\
\end{pmatrix}.
$$

$$
A^4=
\begin{pmatrix}
1 & 4 \\
0 & 1 \\
\end{pmatrix}.
$$

For every nonnegative integer $n$,

$$
A^n=
\begin{pmatrix}
1 & n \\
0 & 1 \\
\end{pmatrix}.
$$
