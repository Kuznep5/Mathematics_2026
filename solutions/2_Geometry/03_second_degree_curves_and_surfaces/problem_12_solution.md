# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

Propose a simple equation for a surface with **all three** properties:

- the intersection with $z=0$ is a single point;
- for $z>0$, each horizontal section $z=\mathrm{const}$ is a circle with a radius increasing with $z$;
- every vertical cross-section through the $Oz$ axis is a parabola.

Justify the proposed equation by checking all three descriptions.

## Solution

### Given

Qualitative information about a surface's horizontal and vertical cross-sections, including a single-point section at $z=0$.

### Find

One explicit surface equation satisfying every stated requirement, together with a separate verification of each condition.

### Method and steps

**Step 1. Choose an equation with circular horizontal sections.** Circles centered on the $z$-axis have equations of the form $x^2+y^2=R(z)^2$. A simple choice for a radius that increases with positive height, vanishes at $z=0$, and produces vertical parabolas is

$$
z=x^2+y^2.
$$

This is one possible equation; the problem does not demand uniqueness.

**Step 2. Verify the section at $z=0$.** Substituting $z=0$ gives

$$
x^2+y^2=0.
$$

Since both squares are nonnegative for real coordinates, their sum can vanish only when $x=0$ and $y=0$. Therefore the section contains just the origin $(0,0,0)$.

**Step 3. Verify the horizontal circles for $z=c>0$.** Substitution gives

$$
x^2+y^2=c.
$$

This is a circle in the plane $z=c$, centered at $(0,0,c)$, with radius

$$
R(c)=\sqrt c.
$$

The square-root function increases with $c>0$, so higher horizontal sections have larger radii. For $c<0$ no real points exist, as expected for this upward-opening surface.

**Step 4. Verify the vertical parabolas.** Consider any vertical plane through the $z$-axis. If its horizontal unit direction is $(\cos\phi,\sin\phi,0)$, a point in this plane can be parameterized by

$$
x=s\cos\phi,\qquad y=s\sin\phi,\qquad s\in\mathbb R.
$$

Substituting into the proposed equation gives

$$
z=s^2\cos^2\phi+s^2\sin^2\phi=s^2.
$$

Thus every such vertical section is the parabola $z=s^2$, opening upwards with vertex at the origin. In particular, $x=0$ gives $z=y^2$, while $y=0$ gives $z=x^2$.

### Answer

A valid equation is

$$
z=x^2+y^2.
$$

It has a single-point section at $z=0$, circular sections of increasing radius $\sqrt z$ for $z>0$, and upward-opening parabolic vertical sections through $Oz$.

## Geometric visualization

![Exact geometric visualization for Exercise 12](figures/problem_12.png)

The proposed surface $z=x^2+y^2$ has parabolic vertical sections and horizontal circles with radii $1$ at $z=1$ and $2$ at $z=4$.
