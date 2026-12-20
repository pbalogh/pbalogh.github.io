---
layout: post
title: 'Eigenvalues, Part 2'
date: 2026-12-19 20:51:21 -0500
intro: Inner products let symmetric maps decompose into perpendicular directions.
series: Eigenvalues
---

For vectors in $$\mathbb{R}^n$$, the usual inner product is

$$\langle x,y\rangle=\sum_{i=1}^{n}x_i y_i.$$

It gives us length, $$\|x\|=\sqrt{\langle x,x\rangle}$$, and a way to say two vectors are orthogonal: their inner product is zero.

## Symmetry and Orthogonality

A real matrix $$A$$ is symmetric when $$A^\mathsf{T}=A$$. For such a matrix, eigenvectors belonging to distinct eigenvalues are orthogonal. More importantly, the spectral theorem says that a real symmetric matrix has an orthonormal basis of eigenvectors.

In that basis, the matrix acts by scaling each coordinate independently. The same transformation that looked like a complicated mix of coordinates in one basis becomes a set of simple stretches in another.

For example, if $$Q$$ has orthonormal eigenvectors as columns, then:

$$A=Q\Lambda Q^\mathsf{T},$$

where $$\Lambda$$ is diagonal and contains the eigenvalues.

## Why This Is Useful

An orthonormal eigenbasis makes repeated applications of a matrix easier to understand. Each eigen-direction is scaled repeatedly, so eigenvalues with larger magnitude can dominate as we apply the map again and again.

The assumptions matter: symmetry is what guarantees this particularly tidy real decomposition. It is not safe to assume every matrix can be diagonalized this way.
