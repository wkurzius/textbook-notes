---
title: 3.2 Translations
layout: page
course: Geometry
prev-link: ./3-1-reflections.html
next-link: ./3-3-rotations.html
---

- Translate a figure and write a rule for a translation
- Find the image of a figure after a composition of rigid motions
- Prove that a translation is a composition of two reflections

## Assignment

- One **vocabulary**{: .envision-vocab-purple} definition
- Option 1: **p119**{: .envision-hw-blue} 15--26, 30--34 (17 problems, [PDF link](./pdf/aga_gm_0302_pps.pdf){: target="\_blank"})
- Option 2: **IXL**{: .ixl} (SmartScore ≥70 on each)
    - [Translations: graph the image](https://www.ixl.com/math/geometry/translations-graph-the-image){: target="\_blank"}
    - [Translations: find the coordinates](https://www.ixl.com/math/geometry/translations-find-the-coordinates){: target="\_blank"}
    - [Translations: write the rule](https://www.ixl.com/math/geometry/translations-write-the-rule){: target="\_blank"}

---

Translations are our second **rigid motion** transformation, along with reflections from last section. Translations are simply shifts, so the figure moves along a line to a new position.

<!-- prettier-ignore -->
> ![A translation](./img/3-2-translation.png){: width="200"}
>
> **Figure 3.2.1** A triangle translated up 2 units and right 1.
{: .figure}

More specifically, the points of the figure all move the same distance along parallel lines, like in the triangle above.

<!-- prettier-ignore-start -->
### Example: Determine New Coordinates
{: .example-head}
<!-- prettier-ignore-end -->

What is the graph of $T_{(7,-4)}(\triangle EFG)$, where $E=(-5,4)$, $F=(-1,5)$, and $G=(-2,-1)$?

**SOLUTION** The notation above is just shorthand for "translate the triangle 7 units to the right and 4 units down". With any geometry problem, drawing it out is recommended, but you can figure out the new points with some arithmetic.

The two numbers given for the translation are added to each coordinate being translated. In our problem, each $x$-coordinate will increase by $7$ and each $y$-coordinate by $-4$. So here are our new points.

$$
\begin{align}
E' &= (-5 + 7,  4 - 4) = (2, 0) \\
F' &= (-1 + 7,  5 - 4) = (6, 1) \\
G' &= (-2 + 7, -1 - 4) = (5, -5) \\
\end{align}
$$

<!-- prettier-ignore -->
> ![Translation of EFG](./img/3-2-efg-translate.png){: width="300"}
>
> **Figure 3.2.2** $\triangle EFG$ translated $7$ units right and $4$ units down.
{: .figure}

$\blacksquare$
{: .qed}

<!-- prettier-ignore-start -->
### Example: Write the Rule
{: .example-head}
<!-- prettier-ignore-end -->

What translation maps $\triangle STU$ to $\triangle S'T'U'$?

<!-- prettier-ignore -->
> ![STU to S'T'U'](./img/3-2-write-rule.png){: width="250"}
>
> **Figure 3.2.3** The translation of $\triangle STU$.
{: .figure}

**GRAPHICAL SOLUTION** Rather than deal with every point, focus on one. If we look at $S$ and it's image $S'$, we can determine the translation and then check the others to make sure it works. The coordinates for both are $S(-5,6)$ and $S'(-6,2)$.

If you have it drawn, you can make vertical and horizontal lines to see how the point was moved.

<!-- prettier-ignore -->
> ![S to S'](./img/3-2-point-movement.png){: width=""}
>
> **Figure 3.2.4** Just the translation of $S$ to $S'$.
{: .figure}

In this case it moved left $1$ and down $4$. Both of those are in the negative directions, so the notation is $T_{(-1,-4)}$.

**ARITHMETIC SOLUTION** Without a drawing, you can still get the transformation. We want the distance between the two coordinates, so we'll use subtraction _with absolute value_. Subtracting the $x$-values gives us ${\|-6-(-5)\| = 1}$ and the $y$-values yield ${\|2-6\|=4}$.

With the distances done, now you can do the signs. We moved left and down, which are both negative, so our rule is $T_{(-1,-4)}$.

$\blacksquare$
{: .qed}

## Transformation Composition

Transformation composition means doing more than one transformations. The notation for this an open circle $\circ$.

$$
\begin{align}
R_{y=1} \circ T_{(-2,5)}
\end{align}
$$

The above just means reflect over the line $y=1$ and then translate that result left $2$ and up $5$.

You can combine them in some cases, specifically when it's multiple translations. In that case, it's just an addition problem.

$$
\begin{align}
T_{(1, -1)} \circ T_{(2, 2)} = T_{(3,1)}
\end{align}
$$

In the $x$ direction, we move right $1$ and right again $2$, so $3$ total. Vertically, it's down $1$ and up $2$ which results in just moving up $1$.

## Reflecting over Parallel Lines

This last bit is an interesting relationship between reflections and translations. It turns out that if you reflect something twice, specifically over two parallel lines, the result is just a translation. And the distance it moves it twice the distance been the parallel lines.

<!-- prettier-ignore -->
> ![Double reflection](./img/3-2-double-reflection.png){: width="500"}
>
> **Figure 3.2.5** Point $A$ reflected twice, which is just a translation twice the distance between the lines of reflections.
{: .figure}

<!-- prettier-ignore -->
> ### Reflection over Parallel Lines
>
> A reflection over parallel lines is equivalent to a perpendicular translation twice the distance between the lines.
{: .definition}

So, if a figure is reflected over the line $y=2$ and then again over $y=7$, then the result is a translation up by $10$.

If you want to check out this relationship, I made a tool on [GeoGebra you can check out here](https://www.geogebra.org/calculator/jfumxfpt){: target="\_blank"}.
