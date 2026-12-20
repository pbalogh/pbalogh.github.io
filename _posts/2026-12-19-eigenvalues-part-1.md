---
layout: post
title: 'Eigenvalues, Part 1'
date: 2026-12-19 20:51:20 -0500
intro: Eigenvectors mark directions a linear map preserves.
series: Eigenvalues
---

A linear transformation can send most vectors in a new direction. An **eigenvector** is a nonzero vector whose direction is preserved: applying the transformation only scales it.

For a matrix $$A$$, this means:

$$Av=\lambda v,$$

where $$v\ne0$$ is an eigenvector and $$\lambda$$ is its eigenvalue. A positive eigenvalue keeps the direction, a negative one reverses it, and zero sends the vector to zero.

## A Two-Vertex Graph

The adjacency matrix of a graph with one edge between two vertices is

$$A=\begin{bmatrix}0&1\\1&0\end{bmatrix}.$$

The vector $$\begin{bmatrix}1\\1\end{bmatrix}$$ is an eigenvector with eigenvalue $$1$$. The matrix swaps the two coordinates, which leaves this vector unchanged.

The vector $$\begin{bmatrix}1\\-1\end{bmatrix}$$ has eigenvalue $$-1$$. Swapping its coordinates reverses its direction.

These two modes separate shared behavior from contrast between the vertices. This is a small example of why eigenvectors can reveal structure in a matrix.

## A Caution About General Matrices

Not every matrix has a full basis of eigenvectors, and eigenvalues need not be real for arbitrary real matrices. Symmetric real matrices have especially useful properties. We will focus on that setting next, where inner products and orthogonality give a clean geometric picture.
