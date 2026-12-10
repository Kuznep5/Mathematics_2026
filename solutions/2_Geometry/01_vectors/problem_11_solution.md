# Exercise 11. Decomposition into Parallel and Perpendicular Components

## Question

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check both conditions:

$$
u=u_{\parallel}+u_{\perp}, \qquad u_{\perp}\cdot v=0.
$$

Explain why these are two independent checks of correctness.

## Solution

### Given

The vectors $u=(3,4)$ and $v=(1,2)$, where $v$ is nonzero.

### Find

The component $u_{\parallel}$ parallel to $v$, the component $u_{\perp}$ perpendicular to $v$, both required verifications, and an explanation of why the checks test different properties.

### Method and steps

**Step 1. Recall the decomposition method.** Every vector in the plane can be decomposed into a part parallel to a given nonzero direction and a part perpendicular to that direction. The parallel part is the vector projection:

$$
u_{\parallel}=\frac{u\cdot v}{v\cdot v}\,v.
$$

The perpendicular part is what remains after the projection is subtracted:

$$
u_{\perp}=u-u_{\parallel}.
$$

**Step 2. Calculate the dot products.** Multiply corresponding coordinates and add them:

$$
\begin{aligned}
u\cdot v &= 3\cdot1+4\cdot2=3+8=11, \\
v\cdot v &= 1^2+2^2=1+4=5.
\end{aligned}
$$

**Step 3. Find the parallel component.** Substitute the dot products into the projection formula. Multiplying $v$ by a scalar preserves its direction:

$$
\begin{aligned}
u_{\parallel} &= \frac{11}{5}(1,2) \\
&=\left(\frac{11}{5},\frac{22}{5}\right).
\end{aligned}
$$

**Step 4. Find the perpendicular component.** Subtract the projection from the original vector coordinate by coordinate:

$$
\begin{aligned}
u_{\perp} &= (3,4)-\left(\frac{11}{5},\frac{22}{5}\right) \\
&=\left(\frac{15}{5}-\frac{11}{5},\frac{20}{5}-\frac{22}{5}\right) \\
&=\left(\frac45,-\frac25\right).
\end{aligned}
$$

### Verification

**Check 1. Reconstruction.** Add the two computed components:

$$
\begin{aligned}
u_{\parallel}+u_{\perp} &=\left(\frac{11}{5}+\frac45,\frac{22}{5}-\frac25\right) \\
&=\left(\frac{15}{5},\frac{20}{5}\right)=(3,4)=u.
\end{aligned}
$$

Therefore the components together reproduce the complete original vector.

**Check 2. Perpendicularity.** The dot product of the residual with $v$ must be zero:

$$
\begin{aligned}
u_{\perp}\cdot v &=\left(\frac45,-\frac25\right)\cdot(1,2) \\
&=\frac45\cdot1-\frac25\cdot2 \\
&=\frac45-\frac45=0.
\end{aligned}
$$

This confirms that $u_{\perp}$ is perpendicular to $v$. Moreover, $u_{\parallel}=\frac{11}{5}v$, so the other component is parallel to $v$.

**Why the checks are independent.** Reconstruction verifies the sum but does not, by itself, guarantee perpendicularity. The dot-product test verifies perpendicularity but does not, by itself, guarantee that the two components add to $u$. Both conditions are needed to verify the decomposition completely.

### Answer

$$
u_{\parallel}=\left(\frac{11}{5},\frac{22}{5}\right), \qquad u_{\perp}=\left(\frac45,-\frac25\right).
$$

Their sum is $u=(3,4)$, and $u_{\perp}\cdot v=0$.

## Geometric visualization

![Geometric visualization for Exercise 11](figures/problem_11.png)

The green arrow is the projection onto the direction of $v$. The red arrow starts at the projection endpoint and completes the original blue vector $u$. Its right-angle marker illustrates $u_{\perp}\cdot v=0$.
