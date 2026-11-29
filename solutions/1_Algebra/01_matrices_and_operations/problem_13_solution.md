# Exercise 13. A Recurrence Written in Matrix Form

## Question

Let

$$
F=
\begin{pmatrix}
1 & 1 \\
1 & 0 \\
\end{pmatrix}.
$$

Compute $F^2$, $F^3$, $F^4$, and $F^5$. Compare the numbers obtained with the sequence

$$
0,1,1,2,3,5,8,\ldots
$$

and describe the relationship you observe. Then compute

$$
F
\begin{pmatrix}
a \\
b \\
\end{pmatrix}
$$

and explain how this multiplication performs one recurrence step: it creates the sum of two consecutive terms and keeps one of them for the next step.

## Solution

### Given

The matrix $F$ and the sequence $0,1,1,2,3,5,8,\ldots$ are given in the question. Each term of this sequence after the first two is the sum of the preceding two terms.

### Find

The matrices $F^2$, $F^3$, $F^4$, $F^5$; the relationship between their entries and Fibonacci numbers; and the result of multiplying $F$ by an arbitrary column vector with entries $a,b$.

### Method and steps

**Step 1. Compute $F^2$.** Multiply $F$ by itself, taking the dot product of each row with each column:

$$
F^2=
\begin{pmatrix}
1\cdot1+1\cdot1 & 1\cdot1+1\cdot0 \\
1\cdot1+0\cdot1 & 1\cdot1+0\cdot0 \\
\end{pmatrix}.
$$

Thus

$$
F^2=
\begin{pmatrix}
2 & 1 \\
1 & 1 \\
\end{pmatrix}.
$$

**Step 2. Compute $F^3$.** Multiply the previous power by $F$:

$$
F^3=F^2F=
\begin{pmatrix}
2\cdot1+1\cdot1 & 2\cdot1+1\cdot0 \\
1\cdot1+1\cdot1 & 1\cdot1+1\cdot0 \\
\end{pmatrix}.
$$

Therefore

$$
F^3=
\begin{pmatrix}
3 & 2 \\
2 & 1 \\
\end{pmatrix}.
$$

**Step 3. Compute $F^4$.** The multiplication $F^3F$ gives the following sums in the first column and copies the first column of $F^3$ into the second column:

$$
F^4=F^3F=
\begin{pmatrix}
3+2 & 3 \\
2+1 & 2 \\
\end{pmatrix}.
$$

Simplifying,

$$
F^4=
\begin{pmatrix}
5 & 3 \\
3 & 2 \\
\end{pmatrix}.
$$

**Step 4. Compute $F^5$.** Multiply $F^4$ by $F$ once more:

$$
F^5=F^4F=
\begin{pmatrix}
5+3 & 5 \\
3+2 & 3 \\
\end{pmatrix}.
$$

This gives

$$
F^5=
\begin{pmatrix}
8 & 5 \\
5 & 3 \\
\end{pmatrix}.
$$

**Step 5. Relate the powers to the Fibonacci sequence.** Write $G_0=0$ and $G_1=1$, and define successive terms by

$$
G_{n+1}=G_n+G_{n-1},\qquad n\geq1.
$$

The computed matrices contain adjacent Fibonacci numbers. Their entries follow the pattern

$$
F^n=
\begin{pmatrix}
G_{n+1} & G_n \\
G_n & G_{n-1} \\
\end{pmatrix},\qquad n\geq1.
$$

For example, when $n=5$, the entries are $G_6=8$, $G_5=5$, and $G_4=3$. The pattern follows from the rule for multiplying each power by $F$: the first column becomes the sum of the previous two columns, and the old first column becomes the second column.

**Step 6. Apply $F$ to a general vector.** Multiplication of $F$ by a column vector is performed row by row:

$$
F
\begin{pmatrix}
a \\
b \\
\end{pmatrix} =
\begin{pmatrix}
1\cdot a+1\cdot b \\
1\cdot a+0\cdot b \\
\end{pmatrix}.
$$

After simplifying, the new first entry is the sum $a+b$ and the new second entry is $a$:

$$
F
\begin{pmatrix}
a \\
b \\
\end{pmatrix} =
\begin{pmatrix}
a+b \\
a \\
\end{pmatrix}.
$$

If $a$ and $b$ are consecutive terms, with $a$ the newer one, this produces the next consecutive pair $(a+b,a)$. Repeating the multiplication advances the recurrence by one step each time.

### Verification

Start with the pair $(a,b)=(1,0)$. Applying the transformation repeatedly produces

$$
(1,0)\longrightarrow(1,1)\longrightarrow(2,1)\longrightarrow(3,2)\longrightarrow(5,3)\longrightarrow(8,5).
$$

These are consecutive Fibonacci pairs, which agree with the pattern in $F^2$ through $F^5$.

### Answer

$$
F^2=
\begin{pmatrix}
2 & 1 \\
1 & 1 \\
\end{pmatrix}.
$$

$$
F^3=
\begin{pmatrix}
3 & 2 \\
2 & 1 \\
\end{pmatrix}.
$$

$$
F^4=
\begin{pmatrix}
5 & 3 \\
3 & 2 \\
\end{pmatrix}.
$$

$$
F^5=
\begin{pmatrix}
8 & 5 \\
5 & 3 \\
\end{pmatrix}.
$$

The powers contain consecutive Fibonacci numbers, and multiplication by $F$ maps each consecutive pair $(a,b)$ to $(a+b,a)$.
