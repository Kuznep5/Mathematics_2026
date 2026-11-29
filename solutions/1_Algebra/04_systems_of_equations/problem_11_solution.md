# Exercise 11. A Parameter in a System of Three Equations

## Question

Analyze the number of solutions depending on the parameter $t$:

$$
\begin{cases}
x+y+z=1, \\
x+ty+z=2, \\
x+y+tz=3.
\end{cases}
$$

Use elimination and separately analyze the parameter values for which a standard calculation step ceases to be valid.

## Solution

### Given

A system of three linear equations in $x,y,z$, with the real parameter $t$.

### Find

Determine the number of solutions for every value of $t$. When solutions exist, find them; analyze separately any parameter values at which division in the elimination process would be invalid.

### Method and steps

**Step 1. Write the augmented matrix.** The three coefficient columns correspond to $x,y,z$, and the last column contains the right-hand sides:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
1 & t & 1 & \mid & 2 \\
1 & 1 & t & \mid & 3 \\
\end{pmatrix}.
$$

**Step 2. Eliminate $x$ from rows 2 and 3.** Apply $R_2\leftarrow R_2-R_1$ and $R_3\leftarrow R_3-R_1$. Adding a multiple of one row to another does not change the solution set.

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
0 & t-1 & 0 & \mid & 1 \\
0 & 0 & t-1 & \mid & 2 \\
\end{pmatrix}.
$$

The last two rows represent

$$
(t-1)y=1,\qquad (t-1)z=2.
$$

**Step 3. Case $t\neq1$.** Both pivot coefficients $t-1$ are nonzero, so division by $t-1$ is allowed:

$$
y=\frac{1}{t-1},\qquad z=\frac{2}{t-1}.
$$

Substituting these into the first equation gives

$$
\begin{aligned}
x &=1-y-z \\
  &=1-\frac{1}{t-1}-\frac{2}{t-1} \\
  &=\frac{t-4}{t-1}.
\end{aligned}
$$

There is a pivot in every variable column, so the solution is unique whenever $t\neq1$.

**Step 4. Case $t=1$.** Division by $t-1$ would mean division by zero, so this case must be considered separately. The eliminated matrix becomes

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
0 & 0 & 0 & \mid & 1 \\
0 & 0 & 0 & \mid & 2 \\
\end{pmatrix}.
$$

The second row asserts $0=1$ and the third row asserts $0=2$. Both are contradictions. Thus the system is inconsistent and has no solution for $t=1$. There is no parameter value giving infinitely many solutions.

### Verification

For $t\neq1$, substitute the proposed values into the original three equations. First,

$$
\frac{t-4}{t-1}+\frac{1}{t-1}+\frac{2}{t-1}=1.
$$

For the second and third equations it is convenient to use the first one:

$$
\begin{aligned}
x+ty+z &= (x+y+z)+(t-1)y=1+1=2, \\
x+y+tz &= (x+y+z)+(t-1)z=1+2=3.
\end{aligned}
$$

All original equations are satisfied.

### Answer

- If $t\neq1$, there is **exactly one solution**:

$$
(x,y,z)=\left(\frac{t-4}{t-1},\frac{1}{t-1},\frac{2}{t-1}\right).
$$

- If $t=1$, there is **no solution**.
- There is **no value** of $t$ for which the system has infinitely many solutions.
