---
layout: post
title: 'Linear Algebra, Part 6'
date: 2026-12-19 20:51:14 -0500
intro: A change of basis changes coordinates, not the underlying vector or transformation.
series: Linear Algebra
---

To find coordinates in a basis, we solve for the coefficients of its basis vectors. In $$\mathbb{R}^n$$, put those vectors into the columns of a matrix $$P$$. If $$x_B$$ is the coordinate column in the new basis and $$x_E$$ is the coordinate column in the standard basis, then:

$$x_E=Px_B.$$

Because the columns form a basis, every vector has exactly one such coordinate column. That makes $$P$$ invertible, so:

$$x_B=P^{-1}x_E.$$

## One Transformation, Two Matrices

Suppose a linear transformation is represented by the matrix $$A$$ in standard coordinates. To apply it to a vector whose coordinates are in the new basis:

1. Convert the vector to standard coordinates, using $$P$$.
2. Apply the transformation, using $$A$$.
3. Convert the result back to the new coordinates, using $$P^{-1}$$.

The combined matrix is:

$$A_B=P^{-1}AP.$$

Matrix multiplication acts from right to left, so the order matches those three steps. The matrices $$A$$ and $$A_B$$ may look different, but they describe the same transformation in different coordinate systems. Such matrices are called **similar**.

## A Computation Strategy

Finding the inverse of $$P$$ directly is not always the easiest route. Instead, to find the new coordinates $$x_B$$, solve the system:

$$Px_B=x_E.$$

Gaussian elimination organizes the steps for solving such systems. For large computations, a carefully chosen basis can make the calculation much more efficient than using a general-purpose method without considering the structure of the problem.

A basis is therefore more than a way to name coordinates. It can change a hard-looking calculation into one that is easier to carry out.
