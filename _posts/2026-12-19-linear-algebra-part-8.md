---
layout: post
title: 'Linear Algebra, Part 8'
date: 2026-12-19 20:51:16 -0500
intro: The dot product connects coordinates to lengths, angles, and projections.
series: Linear Algebra
---

Vector spaces give us addition and scaling, but those operations alone do not tell us how long a vector is or what angle lies between two vectors. To talk about geometry, we need an additional operation: an **inner product**.

## The Dot Product

For vectors $$v=(\alpha_1,\ldots,\alpha_n)$$ and $$w=(\beta_1,\ldots,\beta_n)$$ in $$\mathbb{R}^n$$, the standard inner product is:

$$\langle v,w\rangle=\alpha_1\beta_1+\cdots+\alpha_n\beta_n.$$

The length, or **norm**, of $$v$$ is:

$$\|v\|=\sqrt{\langle v,v\rangle}.$$

In two dimensions this is the Pythagorean formula. In any dimension, it measures the length using the coordinates.

For nonzero vectors, the inner product also determines their angle $$\theta$$:

$$\langle v,w\rangle=\|v\|\|w\|\cos(\theta).$$

In particular, two nonzero vectors are perpendicular exactly when their inner product is zero.

## Projection and Distance

To find the projection of $$w$$ onto the line in the direction of a nonzero vector $$v$$, use:

$$\operatorname{proj}_v(w)=\frac{\langle v,w\rangle}{\|v\|^2}v.$$

The difference $$w-\operatorname{proj}_v(w)$$ is perpendicular to the line. Its norm measures how far $$w$$ is from that line.

If a subspace has a perpendicular basis, we can project onto each basis direction and add the results. The leftover vector is perpendicular to the whole subspace, and its length measures the distance to that subspace.

This gives us a way to define which line or plane best fits a collection of data points. The next note uses that geometric idea to introduce singular value decomposition.
