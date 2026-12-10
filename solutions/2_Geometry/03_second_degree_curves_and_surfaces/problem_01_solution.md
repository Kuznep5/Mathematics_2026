# Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the four curves

$$
x^2+y^2=9,
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1,
$$

$$
y^2=8x,
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1.
$$

For **each** equation, identify its most important geometric features and make a sketch. Explain which parts of each equation determine its type, orientation, and scale.

## Solution

### Given

Four second-degree equations in the plane, all written in canonical form and centered or positioned at the origin.

### Find

The type and key features of each curve, the algebraic reason for its classification, and enough exact geometric information to construct sketches.

### Method and steps

**Step 1. Recognize the circle.** The equation

$$
x^2+y^2=9=3^2
$$

has equal positive coefficients for both squared coordinates and no linear or mixed terms. It is the circle with center $O=(0,0)$ and radius $r=3$. The four axis intercepts are $(3,0)$, $(-3,0)$, $(0,3)$, and $(0,-3)$. For instance, $(3,0)$ satisfies $3^2+0^2=9$.

**Step 2. Recognize the ellipse.** Both squared terms in

$$
\frac{x^2}{4^2}+\frac{y^2}{3^2}=1
$$

have positive signs, but the denominators are unequal. This is an ellipse centered at $(0,0)$, with horizontal semiaxis $a=4$ and vertical semiaxis $b=3$. Its vertices are $(\pm4,0)$, and its co-vertices are $(0,\pm3)$. The larger denominator under $x^2$ shows that its major axis is horizontal. The focal distance is $\sqrt{a^2-b^2}=\sqrt7$.

**Step 3. Recognize the parabola.** Exactly one coordinate is squared in

$$
y^2=8x=4\cdot2\,x.
$$

Comparison with $y^2=4px$ gives $p=2$. Hence the vertex is $(0,0)$, the symmetry axis is $y=0$, and the parabola opens towards increasing $x$. Its focus is $(2,0)$ and its directrix is $x=-2$. The points $(2,4)$ and $(2,-4)$ satisfy the equation because $4^2=8\cdot2$.

**Step 4. Recognize the hyperbola.** The squared terms have opposite signs in

$$
\frac{x^2}{3^2}-\frac{y^2}{2^2}=1.
$$

This is a hyperbola centered at the origin. Its transverse axis is horizontal, with $a=3$, $b=2$, and vertices $(\pm3,0)$. Its two branches open towards positive and negative $x$, respectively. Its asymptotes are

$$
y=\frac23x,\qquad y=-\frac23x.
$$

The focal distance is $\sqrt{a^2+b^2}=\sqrt{13}$; its foci are $(\pm\sqrt{13},0)$.

**Step 5. Check how the equations control the shapes.** Equal positive squared coefficients give a circle; positive terms with different scales give an ellipse; one squared variable gives a parabola; and the difference of two squared terms equal to a positive constant gives a hyperbola. The axis indicated by the larger positive denominator determines the long axis of the ellipse, whereas the positive squared term identifies the transverse direction of this hyperbola.

### Answer

1. Circle: center $(0,0)$, radius $3$.
2. Ellipse: center $(0,0)$, semiaxes $4$ along $Ox$ and $3$ along $Oy$.
3. Parabola: vertex $(0,0)$, opens right, focus $(2,0)$.
4. Hyperbola: center $(0,0)$, vertices $(\pm3,0)$, asymptotes $y=\pm2x/3$.

## Geometric visualization

![Exact geometric visualization for Exercise 1](figures/problem_01.png)

Four canonical conics are shown to scale. The parabola focus and directrix, and hyperbola asymptotes, are drawn from their equations.
