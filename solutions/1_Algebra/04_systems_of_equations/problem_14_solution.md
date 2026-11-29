# Exercise 14. A Small Change in the Right-Hand Side

## Question

Compare the following two systems.

**System 1**

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3.
\end{cases}
$$

**System 2**

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3.1.
\end{cases}
$$

Check the consistency of each system and explain why a small change in one number can change the type of the system.

## Solution

### Given

Two systems with the same three left-hand sides. Only the right-hand side of the third equation changes, from $3$ to $3.1$.

### Find

Decide whether each system is consistent, determine its solution set, and explain how changing one right-hand side affects consistency.

### Method and steps

**Step 1. Solve the common first two equations.** Both systems contain

$$
\begin{cases}
x+y=2, \\
2x-y=1.
\end{cases}
$$

Add the equations to eliminate $y$:

$$
(x+y)+(2x-y)=2+1,\qquad 3x=3.
$$

Hence $x=1$, and the first equation gives $y=2-1=1$. The first two equations already determine the unique candidate $(1,1)$.

**Step 2. Check System 1.** The third equation is $3x=3$. Substituting $x=1$ gives $3\cdot1=3$, which is true. Therefore the third equation is consistent with the first two and adds no new restriction.

**Step 3. Check System 2.** Its third equation is $3x=3.1$. The same candidate $x=1$ gives $3\cdot1=3$, which is not equal to $3.1$. Therefore no pair can satisfy all three equations.

**Step 4. Exhibit the contradiction by elimination.** Write both systems with the third right-hand side denoted by $h$, where $h=3$ for System 1 and $h=3.1$ for System 2:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
2 & -1 & \mid & 1 \\
3 & 0 & \mid & h \\
\end{pmatrix}.
$$

Apply $R_2\leftarrow R_2+R_1$ to obtain $3x=3$ in the second row:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
3 & 0 & \mid & 3 \\
3 & 0 & \mid & h \\
\end{pmatrix}.
$$

Now apply $R_3\leftarrow R_3-R_2$:

$$
\begin{pmatrix}
1 & 1 & \mid & 2 \\
3 & 0 & \mid & 3 \\
0 & 0 & \mid & h-3 \\
\end{pmatrix}.
$$

If $h=3$, the final row says $0=0$ and is harmless. If $h=3.1$, it says $0=0.1$, which is impossible.

**Step 5. Explain the change in type.** In both systems the first two lines intersect at $(1,1)$. The third line of System 1, $x=1$, passes through that point. The third line of System 2, $x=3.1/3$, does not. Even a small change can therefore destroy compatibility when one equation is required to agree exactly with the others.

### Verification

For System 1, $(x,y)=(1,1)$ satisfies all three equations:

$$
1+1=2,\qquad 2\cdot1-1=1,\qquad 3\cdot1=3.
$$

For System 2, the first two equations force $x=1$ but the last forces $x=3.1/3$. These values are different, so a common solution cannot exist.

### Answer

- **System 1:** consistent, with exactly one solution $(x,y)=(1,1)$.
- **System 2:** inconsistent, with no solution.
