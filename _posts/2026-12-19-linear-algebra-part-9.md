---
layout: post
title: 'Linear Algebra, Part 9'
date: 2026-12-19 20:51:17 -0500
intro: Singular value decomposition finds low-dimensional subspaces that best fit data.
series: Linear Algebra
---

Suppose we have a collection of data vectors in $$\mathbb{R}^n$$. We can ask which line or plane comes closest to all of them. A precise version is to choose a $$k$$-dimensional subspace that minimizes the sum of the squared distances from the data vectors to the subspace.

This is a way to compress data. Instead of storing every coordinate, we can project the data onto a smaller space that preserves the directions accounting for most of the data's variation.

## The Best-Fitting Line

Let the rows of a matrix $$A$$ be the data vectors $$w_1,\ldots,w_m$$. A line through the origin is determined by a unit vector $$v$$. Project each data vector onto that line.

The Pythagorean theorem says the squared length of each data vector is the squared length of its projection plus the squared error left over. The data vectors' lengths do not depend on our choice of line, so minimizing the total squared error is equivalent to maximizing the total squared projection:

$$\sum_{i=1}^{m}\langle w_i,v\rangle^2=\|Av\|^2.$$

So the best-fitting line points in the direction of a unit vector $$v$$ that maximizes $$\|Av\|$$.

Call the best direction $$v_1$$. To find the best-fitting plane, choose the next unit vector $$v_2$$ perpendicular to $$v_1$$ that maximizes the same quantity. Continue by choosing each new direction perpendicular to the earlier ones. The resulting vectors are the **singular vectors**, and their corresponding values $$\sigma_i=\|Av_i\|$$ measure how much the data aligns with each direction.

## The Decomposition

The singular value decomposition writes a matrix as:

$$A=U\Sigma V^\mathsf{T}.$$

The columns of $$V$$ are the singular vectors in the input space, the diagonal entries of $$\Sigma$$ are the singular values, and the columns of $$U$$ describe their images in the output space. The largest singular values come first.

The first $$k$$ singular vectors span the best-fitting $$k$$-dimensional subspace. Keeping only those directions gives a lower-dimensional approximation of the data. This can make later computations faster and can reduce the influence of small, noisy directions, provided that this approximation is suitable for the data.

The interpretation depends on a modeling choice. In a movie-rating table, for instance, the coordinates encode ratings, not a literal definition of a movie or a person. The directions are useful because they fit the data's linear structure, not because they necessarily correspond to obvious real-world categories.

## Finding the First Direction

One iterative method starts with a vector that has some component in the direction of the leading singular vector. It repeatedly multiplies by $$A^\mathsf{T}A$$ and normalizes:

$$x\longmapsto\frac{A^\mathsf{T}Ax}{\|A^\mathsf{T}Ax\|}.$$

If the largest singular value is strictly bigger than the second largest, and the starting vector has a nonzero component in the leading direction, these steps converge toward the first singular vector. The leading direction grows faster than the others with each multiplication.

Singular value decomposition brings together the themes of this chapter: bases provide coordinates, matrices represent linear maps, and inner products turn coordinates into geometry. With those pieces in place, we can use linear algebra to find useful low-dimensional models for data.
