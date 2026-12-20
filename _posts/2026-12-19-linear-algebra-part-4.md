---
layout: post
title: 'Linear Algebra, Part 4'
date: 2026-12-19 20:51:12 -0500
intro: Dimension counts the vectors in a basis, and the count does not depend on which basis we choose.
series: Linear Algebra
---

A basis gives us a way to describe every vector in a space. But a vector space can have many different bases. How can we talk about its size without depending on which basis we happened to choose?

## Every Basis Has the Same Size

The key fact is that any two bases of the same vector space have the same number of vectors. This lets us define the **dimension** of a finite-dimensional vector space as the size of any basis.

The reason is an exchange argument. Suppose a space is spanned by a list of $$m$$ vectors, and we have a linearly independent list of $$n$$ vectors. Take the first vector from the independent list. Since the spanning list can build every vector in the space, it can build this one too. At least one of the spanning vectors must have a nonzero coefficient in that expression, otherwise the new vector would be in the span of the previously chosen independent vectors. Solve for that spanning vector and replace it with the new one. The list still spans the space.

Repeat with each vector from the independent list. Each step uses a different vector from the spanning list, so we can do this at most $$m$$ times. Therefore $$n\leq m$$.

If both lists are bases, each is both spanning and linearly independent. Applying the inequality in both directions shows that their sizes must match.

So $$\mathbb{R}^2$$ has dimension two, no matter which pair of independent vectors we use as its basis. The coordinates may change, but the dimension does not.

## Subspaces

A subset $$W$$ of a vector space $$V$$ is a **subspace** when the same addition and scaling operations make $$W$$ a vector space too. In practice, this means sums and scalar multiples of vectors in $$W$$ stay in $$W$$, and $$W$$ contains the same zero vector as $$V$$.

In the plane, a line through the origin is a subspace: adding two vectors on it or scaling one keeps us on the line. A parallel line that misses the origin is not a subspace, because it does not contain the zero vector.

More generally, the span of $$k$$ linearly independent vectors is a $$k$$-dimensional subspace. Dimension counts how many independent directions are needed, not how the subspace is positioned or labeled.

This way of counting gives us a bridge from abstract vector spaces to concrete calculations. Next, we will encode linear maps as tables of numbers.
