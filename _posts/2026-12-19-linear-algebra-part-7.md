---
layout: post
title: 'Linear Algebra, Part 7'
date: 2026-12-19 20:51:15 -0500
intro: Every finite-dimensional vector space has the same linear structure as a coordinate space.
series: Linear Algebra
---

Two vector spaces can be made of very different objects and still have the same linear structure. To say precisely what “the same” means, we use an **isomorphism**.

An isomorphism is a linear map that is also a bijection. It preserves addition and scaling, and it pairs every vector in one space with exactly one vector in the other.

## Coordinates Give an Isomorphism

Let $$V$$ be an $$n$$-dimensional vector space, with basis $$v_1,\ldots,v_n$$. Every vector $$x\in V$$ has a unique expression:

$$x=\alpha_1v_1+\cdots+\alpha_nv_n.$$

Send $$x$$ to its coordinate vector:

$$x\longmapsto(\alpha_1,\ldots,\alpha_n).$$

This map preserves addition and scalar multiplication, and it is a bijection. Therefore $$V$$ is isomorphic to $$\mathbb{R}^n$$.

## An Example with Polynomials

Consider polynomials of degree at most $$m$$. The vectors:

$$1,t,t^2,\ldots,t^m$$

form a basis, so this space has dimension $$m+1$$. The coefficient map:

$$a_0+a_1t+\cdots+a_mt^m\longmapsto(a_0,a_1,\ldots,a_m)$$

identifies that polynomial space with $$\mathbb{R}^{m+1}$$ as a vector space.

This does not say that polynomials and coordinate lists are identical in every way. Polynomials also have operations such as multiplication and composition. The isomorphism describes just the structure we are considering here, addition and scalar multiplication.

The finite-dimensional condition matters. The space of all polynomials has no finite basis, so it is not covered by the statement that an $$n$$-dimensional space is isomorphic to $$\mathbb{R}^n$$.
