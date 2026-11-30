---
title: 5.1 Continuous Probability Functions
layout: page
course: Prob & Stats
prev-link: ./4-2-mean-or-expected-value-and-standard-deviation.html
next-link: ./5-2-the-uniform-distribution.html
---

## Chapter Objectives

- Recognize and understand continuous probability density functions in general
- Recognize the uniform probability distribution and apply it appropriately
- Recognize the exponential probability distribution and apply it appropriately

## Assignment

- All **vocabulary** (see [Key Terms](https://openstax.org/books/statistics/pages/1-key-terms) for definitions)
- [5.1 Practice](https://openstax.org/books/statistics/pages/5-practice){: target="_blank"} 1–15
- [Khan Academy: Probability in density curves](https://www.khanacademy.org/math/statistics-probability/random-variables-stats-library/random-variables-continuous/e/probability-density-curves){: target="blank"}
- Read the next section in the book

---

With discrete probability functions, calculating probability involved basic counting and dividing. This won't work with continuous probability functions because you can't count something that is uncountable. (Can you count all the numbers that fall between 0 and 1?).

So continuous probability functions tend to be represented with shapes and curves. And the probability of specific events are portions of that shape. Meaning **probability = area**.

<!-- prettier-ignore -->
> ![](./img/5-1-continuous-area-probability.webp)
> 
> **Figure 5.1.1** A continuous probability distribution. The probability that a random point will be in the shaded area is equal to the area of the shape that is shaded.
{: .figure}

When dealing with continuous functions, probability statements typically look at ranges of a values. Visually, this looks like shading in a portion of the function's "shape". Finding the area of the shaded portion and comparing it to the total area will give you the probability.

<!-- prettier-ignore -->
## Example
{: .example-head}

Given the continuous probability function below, find the following.

1. $P(x < 10)$
2. $P(x > 6)$
2. $P( 4 < x < 15 )$

<!-- prettier-ignore -->
> ![](./img/5-1-example-distribution.webp)
>
> **Figure 5.1.2** Continuous distribution with $x$ values ranging from $0$ to $20$. It has a uniform probability of $1/20$.
{: .figure}

**SOLUTION** Before getting to each, let's find the total area. This will be our divisor for all our probability calculations

$$\begin{align}
\frac{1}{20} \cdot 20 = 1
\end{align}$$

Since we got 1, all the areas we find below will also be the probability without any extra calculations.

1. With $x<10$, that means we are looking at an area starting at $0$ and going all the way to $10$.

    $$\begin{align}
    P(x<10) = 10 \cdot \frac{1}{20}=\frac{1}{2}
    \end{align}$$

2. The area here goes from $6$ to $20$, and some subtraction tells us that distance is $14$.

    $$\begin{align}
    P(x>6) = 14 \cdot \frac{1}{20}=\frac{7}{10}
    \end{align}$$

3. We can do something similar here and subtract to get a distance of $11$, but I suggest subtracting areas. We will quickly move on to non-uniform distributions and no more rectangles.

$$\begin{align}
P( 4 < x < 15 ) &= P(x<15) - P(x<4) \\
      P(x < 15) &= 15\cdot\frac{1}{20}=\frac{3}{4} \\
      P(x < 4)  &= 4\cdot\frac{1}{20}=\frac{1}{5} \\
P( 4 < x < 15 ) &= \frac{3}{4} - \frac{1}{5} \\
                &= \frac{11}{20}
\end{align}$$

> ![](./img/5-1-example-multiple-areas.png)
>
> **Figure 5.1.3** Finding the larger area and subtracting the smaller one will be helpful with more complicated areas, like in Figure 5.1.1.
{: .figure}
  
$\blacksquare$
{: .qed}

Although I worked with fractions for each, feel free to use calculators and decimals.
