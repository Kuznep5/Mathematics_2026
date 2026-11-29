# Exercise 15. Classifying Three Systems

## Question

For each of the following systems, perform only as much elimination as necessary to recognize its type.

**System 1**

$$
\begin{cases}
x+y=2, \\
x-y=0.
\end{cases}
$$

**System 2**

$$
\begin{cases}
x+y=2, \\
2x+2y=4.
\end{cases}
$$

**System 3**

$$
\begin{cases}
x+y=2, \\
2x+2y=5.
\end{cases}
$$

For each system, justify its classification as having exactly one solution, infinitely many solutions, or no solution.

## Solution

### Given

Three systems of two linear equations in the variables $x$ and $y$.

### Find

Classify each system by using the smallest amount of elimination needed, and justify why its solution set has the stated size.

### Method and steps

**Step 1. System 1: look for two independent equations.** Its augmented matrix is

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
1 & -1 & \mid & 0 \\
\end{pmatrix}.
$$

Apply $R_2\leftarrow R_2-R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & -2 & \mid & -2 \\
\end{pmatrix}.
$$

The second row gives $-2y=-2$, so $y=1$. The first gives $x=2-y=1$. There is a pivot in both variable columns; hence the solution is unique.

**Step 2. System 2: identify a redundant equation.** Start with

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & 2 & \mid & 4 \\
\end{pmatrix}.
$$

Apply $R_2\leftarrow R_2-2R_1$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 0 \\
\end{pmatrix}.
$$

The second equation is twice the first and gives no new information. The remaining condition is $x+y=2$, so one variable is free. Writing $y=s$ gives $x=2-s$ for any real $s$. Thus there are infinitely many solutions.

**Step 3. System 3: identify a contradiction.** Begin with

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & 2 & \mid & 5 \\
\end{pmatrix}.
$$

The same operation $R_2\leftarrow R_2-2R_1$ now gives

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
0 & 0 & \mid & 1 \\
\end{pmatrix}.
$$

The last row asserts $0=1$, which is impossible. The system has no solution.

**Step 4. Compare the three cases.** A pivot in each variable column gives a unique solution; a zero row with a free variable gives infinitely many solutions; a row with all zero coefficients but a nonzero right-hand side gives no solution.

### Verification

For System 1, substituting $(x,y)=(1,1)$ yields $1+1=2$ and $1-1=0$. For System 2, every pair $(2-s,s)$ satisfies both equations because

$$
(2-s)+s=2,\qquad 2(2-s)+2s=4.
$$

For System 3, the first equation would require $2x+2y=4$, contradicting the second equation $2x+2y=5$.

### Answer

- **System 1:** exactly one solution, $(x,y)=(1,1)$.
- **System 2:** infinitely many solutions, $(x,y)=(2-s,s)$ for every $s\in\mathbb{R}$.
- **System 3:** no solution.
