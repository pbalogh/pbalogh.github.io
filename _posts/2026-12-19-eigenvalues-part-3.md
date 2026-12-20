---
layout: post
title: 'Eigenvalues, Part 3'
date: 2026-12-19 20:51:22 -0500
intro: A complicated motion can often be understood as a combination of simpler modes.
series: Eigenvalues
---

Eigenvectors are useful when a system changes over time. If the state is represented by a vector $$x$$ and one time step applies a matrix $$A$$, then after several steps the state is $$A^k x$$.

When the matrix has an eigenbasis, we can decompose the starting state into eigen-directions. Each component then evolves by repeated scaling with its eigenvalue.

## Modes in a Wave

Many wave models describe a changing shape as a combination of simpler patterns. A pattern that keeps its shape while its amplitude changes is a natural candidate for an eigenvector of the evolution operator.

If a mode has eigenvalue $$\lambda$$ for one time step, its amplitude after $$k$$ steps is multiplied by $$\lambda^k$$. Values with magnitude less than one decay, values greater than one grow, and values on the unit circle neither grow nor decay in magnitude.

This turns a coupled system into separate questions about individual modes.

## The Model Still Matters

The eigenvectors and eigenvalues describe the chosen linear model. They do not automatically explain every physical detail of a real wave. The state variables, boundary conditions, and time-step rule all affect the matrix.

The advantage is a method of analysis: identify a useful linear transformation, find its invariant directions, and study how each direction changes.
