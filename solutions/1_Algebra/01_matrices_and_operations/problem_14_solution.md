# Exercise 14. Rotation Matrices

## Question

The matrix for a rotation through an angle $\theta$ is

$$
R(\theta)=
\begin{pmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta \\
\end{pmatrix}.
$$

Compute $R(\alpha)R(\beta)$ and, using the angle-sum formulas for sine and cosine, show that

$$
R(\alpha)R(\beta)=R(\alpha+\beta).
$$

Explain the result geometrically.

## Solution

### Given

The rotation matrix is

$$
R(\theta)=
\begin{pmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta \\
\end{pmatrix}.
$$

### Find

The product $R(\alpha)R(\beta)$, a proof that it equals $R(\alpha+\beta)$ using the angle-sum identities, and a geometric explanation.

### Method and steps

**Step 1. Multiply the rotation matrices.** Both factors are $2\times2$. Write the product by taking the dot product of each row of $R(\alpha)$ with each column of $R(\beta)$. The entries are

$$
\begin{aligned}
m_{11} &= \cos\alpha\cos\beta-\sin\alpha\sin\beta, \\
m_{12} &= -\cos\alpha\sin\beta-\sin\alpha\cos\beta, \\
m_{21} &= \sin\alpha\cos\beta+\cos\alpha\sin\beta, \\
m_{22} &= -\sin\alpha\sin\beta+\cos\alpha\cos\beta.
\end{aligned}
$$

Consequently,

$$
R(\alpha)R(\beta)=
\begin{pmatrix}
\cos\alpha\cos\beta-\sin\alpha\sin\beta & -\cos\alpha\sin\beta-\sin\alpha\cos\beta \\
\sin\alpha\cos\beta+\cos\alpha\sin\beta & -\sin\alpha\sin\beta+\cos\alpha\cos\beta \\
\end{pmatrix}.
$$

**Step 2. Apply the angle-sum identities.** The standard trigonometric identities are

$$
\begin{aligned}
\cos(\alpha+\beta) &= \cos\alpha\cos\beta-\sin\alpha\sin\beta, \\
\sin(\alpha+\beta) &= \sin\alpha\cos\beta+\cos\alpha\sin\beta.
\end{aligned}
$$

The first and fourth entries of the product are $\cos(\alpha+\beta)$, the second is $-\sin(\alpha+\beta)$, and the third is $\sin(\alpha+\beta)$. Therefore

$$
R(\alpha)R(\beta)=
\begin{pmatrix}
\cos(\alpha+\beta) & -\sin(\alpha+\beta) \\
\sin(\alpha+\beta) & \cos(\alpha+\beta) \\
\end{pmatrix}.
$$

This is precisely the definition of $R(\alpha+\beta)$, so

$$
R(\alpha)R(\beta)=R(\alpha+\beta).
$$

**Step 3. Explain the geometry.** When a matrix product acts on a vector, the right-hand matrix acts first. Thus $R(\alpha)R(\beta)$ first rotates a vector counterclockwise through $\beta$, then counterclockwise through $\alpha$. Since both rotations have the same center, their oriented angles add. The result is one rotation through $\alpha+\beta$.

### Verification

Take $\alpha=\beta=\frac{\pi}{2}$, so that each rotation is a quarter-turn. Then

$$
R\left(\frac{\pi}{2}\right)=
\begin{pmatrix}
0 & -1 \\
1 & 0 \\
\end{pmatrix}.
$$

Multiplying this matrix by itself gives

$$
R\left(\frac{\pi}{2}\right)^2=
\begin{pmatrix}
-1 & 0 \\
0 & -1 \\
\end{pmatrix}.
$$

This is $R(\pi)$, a half-turn, which confirms the rule in this example because $\frac{\pi}{2}+\frac{\pi}{2}=\pi$.

### Answer

For all real angles $\alpha$ and $\beta$,

$$
R(\alpha)R(\beta)=R(\alpha+\beta).
$$

Geometrically, successive rotations about the origin add their angles.
