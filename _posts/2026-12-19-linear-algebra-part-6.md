---
layout: post
title: 'Linear Algebra, Part 6'
date: 2026-12-19 20:51:14 -0500
intro: A change of basis changes coordinates, not the underlying vector or transformation.
series: Linear Algebra
---

To find coordinates in a basis, we solve for the coefficients of its basis vectors.

In humanspeak: pick the vector you want to make, then ask, “How much of each building-block arrow do I need to add together to make that vector?” The answers are the **coefficients**, the numbers we multiply the building blocks by. Put those numbers in a list and you've got the vector's coordinates *in that basis*.

For example, with the arrows $$(1,1)$$ and $$(1,-1)$$, we can make $$(3,1)$$ by taking 2 of the first and 1 of the second:

$$2(1,1)+1(1,-1)=(3,1).$$

So $$(2,1)$$ is the coordinate recipe for that vector using those arrows. The vector itself is still the same arrow, we've just described how to build it with a particular set of ingredients.

In $$\mathbb{R}^n$$, put those basis vectors into the columns of a matrix $$P$$. If $$x_B$$ is the coordinate column in the new basis and $$x_E$$ is the coordinate column in the standard basis, then:

$$x_E=Px_B.$$

Let's give those letters something to do. In Part 3 we used the basis arrows $$(1,1)$$ and $$(1,-1)$$. Put them into the columns of $$P$$:

$$P=\begin{bmatrix}1&1\\1&-1\end{bmatrix}.$$

The coordinates $$(2,1)$$ in this basis mean “two of the first arrow and one of the second.” Multiplying by $$P$$ builds the actual vector in standard coordinates:

$$P\begin{bmatrix}2\\1\end{bmatrix}=\begin{bmatrix}3\\1\end{bmatrix}.$$

That's our earlier $$(3,1)$$ again. $$x_B$$ says how to build it with the new basis; $$x_E$$ says how to build it with the standard horizontal and vertical arrows.

Because the columns form a basis, every vector has exactly one such coordinate column. That makes $$P$$ invertible, so:

$$x_B=P^{-1}x_E.$$

The little $$-1$$ means “the inverse of this matrix,” not “negate every entry.” $$P^{-1}$$ undoes the coordinate conversion: feed it $$(3,1)$$ in standard coordinates and it returns $$(2,1)$$ in our new basis.

## One Transformation, Two Matrices

Suppose a linear transformation is represented by the matrix $$A$$ in standard coordinates. To apply it to a vector whose coordinates are in the new basis:

1. Convert the vector to standard coordinates, using $$P$$.
2. Apply the transformation, using $$A$$.
3. Convert the result back to the new coordinates, using $$P^{-1}$$.

The combined matrix is:

$$A_B=P^{-1}AP.$$

Matrix multiplication acts from right to left, so the order matches those three steps. The matrices $$A$$ and $$A_B$$ may look different, but they describe the same transformation in different coordinate systems. Such matrices are called **similar**.

For a numerical trip, let $$A$$ double the standard horizontal coordinate and leave the vertical coordinate alone. Starting with our new-basis coordinates $$(2,1)$$:

1. $$P$$ turns $$(2,1)$$ into the standard coordinates $$(3,1)$$.
2. $$A$$ turns $$(3,1)$$ into $$(6,1)$$.
3. $$P^{-1}$$ describes that result in the new basis as $$(3.5,2.5)$$, because $$3.5(1,1)+2.5(1,-1)=(6,1)$$.

The vector changed in step 2, because that's the transformation's job. Steps 1 and 3 changed only how we described a vector.

## A Computation Strategy

Finding the inverse of $$P$$ directly is not always the easiest route. Instead, to find the new coordinates $$x_B$$, solve the system:

$$Px_B=x_E.$$

Gaussian elimination organizes the steps for solving such systems. For large computations, a carefully chosen basis can make the calculation much more efficient than using a general-purpose method without considering the structure of the problem.

Gaussian elimination is the name for systematically simplifying equations while keeping their solutions the same. For example, we can add or subtract one equation from another to get rid of an unknown. We don't need its full procedure to follow the coordinate changes above.

A basis is therefore more than a way to name coordinates. It can change a hard-looking calculation into one that is easier to carry out.
