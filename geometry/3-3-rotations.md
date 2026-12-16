---
title: 3.3 Rotations
layout: page
course: Geometry
prev-link: ./3-2-translations.html
next-link: ./3-4-classification-of-rigid-motions.html
---

- Rotate a figure and write a rule for a rotation
- Prove that a rotation can be written as the composition of two reflections

## Assignment

- Option 1: **p127**{: .envision-hw-blue} 11--12, 14, 16--22, 25--26, 28--29 (14 problems, [PDF link](./pdf/aga_gm_0303_pps.pdf){: target="_blank"})
- Option 2: **IXL**{: .ixl} (SmartScore ≥70 on each)
  - [Rotate polygons about a point](https://www.ixl.com/math/geometry/rotate-polygons-about-a-point){: target="_blank"}
  - [Rotations: graph the image](https://www.ixl.com/math/geometry/rotations-graph-the-image){: target="_blank"}
  - [Rotations: find the coordinates](https://www.ixl.com/math/geometry/rotations-find-the-coordinates){: target="_blank"}

---

Our last rigid transformation is **rotation**, which is when a point or figure is spun around a point by a number of degrees. The last part of that is key: you need a point and you need an angle measure. You can see how the result changes by [messing with this tool on GeoGebra](https://www.geogebra.org/calculator/phcgxj4w){: target="_blank"}.

<!-- prettier-ignore -->
> ![80 degree rotatio](./img/3-3-rotation.png){: width=""}
>
> **Figure 3.3.1** A triangle rotated by $80^\circ$ around $P$.
{: .figure}

Worth noting is that the distances to the rotation point are congruent. For example, ${\overline{AP}\cong\overline{A'P}}$. The distances each point travels is not equal, though. The further away from the rotation point, the further its journey. Anyone who runs track might know this instinctively. The inside lane is the shortest, so they start further back.

## 90° Origin Rotations

Rotations of arbitrary degrees are [difficult to compute](https://en.wikipedia.org/wiki/Rotation_%28mathematics%29#Two_dimensions){: target="_blank"}, and even then they still use the origin as the point of rotation. In this class, we are going to stick with $90^\circ$ rotations only because the rules for them are simple.

<!-- prettier-ignore -->
> ### 90° Rotation About the Origin
>
> $$\begin{align}
> r_{(90^\circ,O)}(x,y) = (-y,x)
> \end{align}$$
>
> To rotate a point $90^\circ$ counterclockwise about the origin, swap the $x$ and $y$ coordinates and then negate the new $x$-coordinate.
{: .definition}

<!-- prettier-ignore-start -->
### Example: Rotate 90° CCW
{: .example-head}
<!-- prettier-ignore-end -->

Let $A=(3,5)$, $B=(1,7)$, and $C=(2,-4)$. Rotate $\triangle ABC$ $90^\circ$ counterclockwise about the origin.

**SOLUTION** To get our new points, swap the coordinates and flip the sign of your new $x$-coordinate.

$$\begin{align}
A(3,5) &\to A'(-5,3) \\
B(1,7) &\to B'(-7,1) \\
C(2,-4) &\to C'(4,2)
\end{align}$$

Note that the $x$-coordinate of $C'$ became positive since the original $y$-coordinate was already negative.

$\blacksquare$
{: .qed}

<!-- prettier-ignore-start -->
### Example: Rotate 180°
{: .example-head}
<!-- prettier-ignore-end -->

Let $A=(-4,7)$, $B=(0,8)$, and $C=(2,-1)$. Rotate $\triangle ABC$ $180^\circ$ about the origin.

**SOLUTION** The "counterclockwise" part doesn't appear here since $180^\circ$ is halfway round, so either direction leads to the same result.

Rotating $180^\circ$ is the same as doing $90^\circ$ twice, so we just need to apply our rule twice. Swap and negate, then swap and negate again.

$$\begin{align}
&A(-4,7) &&\to (-7,-4) &&\to A'(4,-7)\\
&B(0,8)  &&\to (-8,0)  &&\to B'(0,-8)\\
&C(2,-1) &&\to (1,2)   &&\to C'(-2,1)
\end{align}$$

$\blacksquare$
{: .qed}

You'll never guess what happens when it's a $270^\circ$ rotation …
