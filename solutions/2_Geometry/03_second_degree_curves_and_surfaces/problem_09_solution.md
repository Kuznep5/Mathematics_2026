# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the three semiaxis lengths, describe the horizontal cross-section at $z=0$, and explain how the cross-sections $z=c$ change as $c$ varies with $|c|<4$.

## Solution

### Given

The ellipsoid $x^2/9+y^2/4+z^2/16=1$ and a family of horizontal planes $z=c$.

### Find

The semiaxis lengths, the $z=0$ cross-section, and the equations, sizes and existence conditions for all horizontal sections with $|c|<4$.

### Method and steps

**Step 1. Identify the semiaxes.** Compare the equation with

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c_0^2}=1.
$$

The center is $(0,0,0)$, and the semiaxis lengths are $a=3$ along $Ox$, $b=2$ along $Oy$, and $c_0=4$ along $Oz$. The widest extent is in the $z$ direction.

**Step 2. Determine the central section $z=0$.** Substituting $z=0$ leaves

$$
\frac{x^2}{9}+\frac{y^2}{4}=1.
$$

This is an ellipse in the $xy$-plane centered at $(0,0,0)$, with semiaxes $3$ along $x$ and $2$ along $y$.

**Step 3. Derive the general section $z=c$.** Substituting a constant $c$ for $z$ gives

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}.
$$

For $|c|<4$, set $q=1-c^2/16>0$ and divide by $q$:

$$
\frac{x^2}{9q}+\frac{y^2}{4q}=1.
$$

Thus the horizontal cross-section at height $c$ is an ellipse centered at $(0,0,c)$, with semiaxis lengths

$$
a(c)=3\sqrt{1-\frac{c^2}{16}},\qquad b(c)=2\sqrt{1-\frac{c^2}{16}}.
$$

**Step 4. Describe the progression.** As $|c|$ increases from $0$ toward $4$, the factor $\sqrt{1-c^2/16}$ decreases from $1$ toward $0$. The sections become smaller but retain the same shape ratio $a(c):b(c)=3:2$. For example, at $c=2$ they have semiaxes $3\sqrt3/2$ and $\sqrt3$.

**Step 5. Examine the boundary.** At $c=\pm4$, the section equation becomes $x^2/9+y^2/4=0$, so it consists of the single point $(0,0,\pm4)$. If $|c|>4$, the right side is negative, but the left side is nonnegative, so there is no real intersection.

### Answer

Ellipsoid semiaxes $(3,2,4)$. At $z=c$ for $|c|<4$, an ellipse centered at $(0,0,c)$ has semiaxes $3\sqrt{1-c^2/16}$ and $2\sqrt{1-c^2/16}$. At $|c|=4$ the section is a point; beyond it, empty.

## Geometric visualization

![Exact geometric visualization for Exercise 9](figures/problem_09.png)

The ellipsoid has semiaxes $3,2,4$. The level $z=0$ has the largest ellipse; the sections at $z=\pm2$ are smaller.
