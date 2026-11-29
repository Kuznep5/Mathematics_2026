# Exercise 15. Associativity of Multiplication and Different Calculation Paths

## Question

Given

$$
A=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix},\quad
B=
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix},\quad
C=
\begin{pmatrix}
2 & 1 \\
0 & -1 \\
\end{pmatrix}.
$$

Compute $(AB)C$ and $A(BC)$. Compare the results and the number of intermediate operations. Explain what associativity of matrix multiplication means in this example.

## Solution

### Given

The matrices $A$, $B$, and $C$ in the question have sizes $2\times3$, $3\times2$, and $2\times2$, respectively.

### Find

Both products $(AB)C$ and $A(BC)$, the number of arithmetic operations used by each grouping, and the meaning of the associative law.

### Method and steps

**Step 1. Check matrix sizes.** The product $AB$ has size $(2\times3)(3\times2)=2\times2$, so $(AB)C$ is defined and has size $2\times2$. The product $BC$ has size $(3\times2)(2\times2)=3\times2$, so $A(BC)$ is also defined and has size $2\times2$. Therefore both groupings can be calculated and compared.

**Step 2. Compute $AB$.** Multiply rows of $A$ by columns of $B$:

$$
AB=
\begin{pmatrix}
1\cdot1+2\cdot2+0\cdot(-1) & 1\cdot0+2\cdot1+0\cdot3 \\
0\cdot1+1\cdot2+1\cdot(-1) & 0\cdot0+1\cdot1+1\cdot3 \\
\end{pmatrix}.
$$

Evaluating the four entries gives

$$
AB=
\begin{pmatrix}
5 & 2 \\
1 & 4 \\
\end{pmatrix}.
$$

**Step 3. Compute $(AB)C$.** Use the intermediate matrix $AB$ just obtained:

$$
(AB)C=
\begin{pmatrix}
5\cdot2+2\cdot0 & 5\cdot1+2\cdot(-1) \\
1\cdot2+4\cdot0 & 1\cdot1+4\cdot(-1) \\
\end{pmatrix}.
$$

This produces

$$
(AB)C=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

**Step 4. Compute $BC$ for the other grouping.** Instead of starting with $AB$, multiply $B$ by $C$:

$$
BC=
\begin{pmatrix}
1\cdot2+0\cdot0 & 1\cdot1+0\cdot(-1) \\
2\cdot2+1\cdot0 & 2\cdot1+1\cdot(-1) \\
(-1)\cdot2+3\cdot0 & (-1)\cdot1+3\cdot(-1) \\
\end{pmatrix}.
$$

Hence

$$
BC=
\begin{pmatrix}
2 & 1 \\
4 & 1 \\
-2 & -4 \\
\end{pmatrix}.
$$

**Step 5. Compute $A(BC)$.** Multiply the original matrix $A$ by this $3\times2$ matrix:

$$
A(BC)=
\begin{pmatrix}
1\cdot2+2\cdot4+0\cdot(-2) & 1\cdot1+2\cdot1+0\cdot(-4) \\
0\cdot2+1\cdot4+1\cdot(-2) & 0\cdot1+1\cdot1+1\cdot(-4) \\
\end{pmatrix}.
$$

Therefore

$$
A(BC)=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

**Step 6. Count intermediate operations.** Under standard row-by-column multiplication, including multiplications by zero, multiplying an $m\times k$ matrix by a $k\times n$ matrix uses $mkn$ scalar multiplications and $mn(k-1)$ scalar additions. This follows because each of the $mn$ entries uses $k$ products and $k-1$ additions.

For $(AB)C$, computing $AB$ requires $2\cdot3\cdot2=12$ multiplications and $2\cdot2\cdot(3-1)=8$ additions. The subsequent multiplication by $C$ requires $2\cdot2\cdot2=8$ multiplications and $2\cdot2\cdot(2-1)=4$ additions.

For $A(BC)$, computing $BC$ requires $3\cdot2\cdot2=12$ multiplications and $3\cdot2\cdot(2-1)=6$ additions. The subsequent multiplication by $A$ requires $2\cdot3\cdot2=12$ multiplications and $2\cdot2\cdot(3-1)=8$ additions.

| Calculation path | Intermediate size | Scalar multiplications | Scalar additions |
|---|---|---:|---:|
| $(AB)C$ | $AB$: $2\times2$ | $12+8=20$ | $8+4=12$ |
| $A(BC)$ | $BC$: $3\times2$ | $12+12=24$ | $6+8=14$ |

The first grouping uses four fewer scalar multiplications and two fewer additions with this counting convention.

**Step 7. Explain associativity.** Both methods give the same result because matrix multiplication is associative: changing parentheses does not change the product, provided the matrix sizes are compatible. Importantly, the factor order $A,B,C$ is unchanged; associativity does not permit rearranging the factors.

### Verification

The two independently computed products are identical:

$$
(AB)C=A(BC)=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

The agreement confirms the calculations and illustrates associativity.

### Answer

$$
(AB)C=A(BC)=
\begin{pmatrix}
10 & 3 \\
2 & -3 \\
\end{pmatrix}.
$$

The path $(AB)C$ takes $20$ scalar multiplications and $12$ scalar additions; the path $A(BC)$ takes $24$ scalar multiplications and $14$ scalar additions under the stated convention.
