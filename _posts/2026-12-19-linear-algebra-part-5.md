---
layout: post
title: 'Linear Algebra, Part 5'
date: 2026-12-19 20:51:13 -0500
intro: Once we choose bases, a matrix records what a linear map does to each basis vector.
series: Linear Algebra
---

A linear map can be described by a formula, but it can also be represented by a matrix. The matrix is not the map by itself, it is the map written using chosen bases for its input and output spaces.

## A Map Is Determined by a Basis

Suppose $$f:V\to W$$ is linear, and $$v_1,\ldots,v_n$$ is a basis for $$V$$. Every input has a unique expression:

$$x=\alpha_1v_1+\cdots+\alpha_nv_n.$$

Linearity gives:

$$f(x)=\alpha_1f(v_1)+\cdots+\alpha_nf(v_n).$$

So if we know what $$f$$ does to each basis vector, we know what it does to every vector.

Now choose a basis for $$W$$ as well. Write each output $$f(v_i)$$ in that basis. Those output coordinates become the entries in column $$i$$ of a matrix. The matrix has one column for each input basis vector and one row for each output coordinate.

## A Small Calculation

Consider the map from $$\mathbb{R}^3$$ to $$\mathbb{R}^2$$ represented by:

$$A=\begin{bmatrix}2&1&-1\\0&3&4\end{bmatrix}.$$

For the input vector $$x=(1,2,-1)$$, matrix-vector multiplication gives:

$$Ax=\begin{bmatrix}2&1&-1\\0&3&4\end{bmatrix}
\begin{bmatrix}1\\2\\-1\end{bmatrix}
=\begin{bmatrix}5\\2\end{bmatrix}.$$

Each output coordinate is a row of the matrix dotted with the input coordinates.

The matrix turns the abstract instruction “apply this linear map” into an organized calculation. It also depends on the bases we selected, change the bases and the matrix may change even though the underlying map has not.

## Composing Maps

Matrices preserve more than individual map outputs. If the output basis for one map is the input basis for the next, then composing the maps corresponds to multiplying their matrices:

$$M(g\circ f)=M(g)M(f).$$

This is why matrices are useful: they turn operations on linear maps into concrete algebra. The next question is how to change the coordinates when a different basis makes a calculation easier.
