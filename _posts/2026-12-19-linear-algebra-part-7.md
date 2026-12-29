---
layout: post
title: 'Linear Algebra, Part 7'
date: 2026-12-19 20:51:15 -0500
intro: Every finite-dimensional vector space has the same linear structure as a coordinate space.
series: Linear Algebra
---

Two vector spaces can be made of very different objects and still have the same linear structure. To say precisely what “the same” means, we use an **isomorphism**.

An isomorphism is a linear map that is also a bijection. It preserves addition and scaling, and it pairs every vector in one space with exactly one vector in the other.

“Bijection” means the pairing works both ways: no two inputs share an output, and no output is left without an input. So we can go there and back without losing our place, while addition and scaling still work.

## Coordinates Give an Isomorphism

Let $$V$$ be an $$n$$-dimensional vector space, with basis $$v_1,\ldots,v_n$$. Every vector $$x\in V$$ has a unique expression:

$$x=\alpha_1v_1+\cdots+\alpha_nv_n.$$

Send $$x$$ to its coordinate vector:

$$x\longmapsto(\alpha_1,\ldots,\alpha_n).$$

This map preserves addition and scalar multiplication, and it is a bijection. Therefore $$V$$ is isomorphic to $$\mathbb{R}^n$$.

Remember the diagonal arrows from Part 3? The vector $$(3,1)$$ was “two of $$(1,1)$$ plus one of $$(1,-1)$$.” Its new coordinate list was $$(2,1)$$. The coordinate map sends the arrow to that list; the reverse map follows the list's instructions to rebuild the arrow.

The basis promises exactly one list for every vector. That's why the coordinate map doesn't lose a vector or give it two different lists.

## An Example with Polynomials

Consider polynomials of degree at most $$m$$. The vectors:

$$1,t,t^2,\ldots,t^m$$

form a basis, so this space has dimension $$m+1$$. The coefficient map:

$$a_0+a_1t+\cdots+a_mt^m\longmapsto(a_0,a_1,\ldots,a_m)$$

identifies that polynomial space with $$\mathbb{R}^{m+1}$$ as a vector space.

Take degree at most 2. The polynomial $$4+3t-2t^2$$ becomes the list $$(4,3,-2)$$. To go back, use those numbers as coefficients of $$1$$, $$t$$, and $$t^2$$. Adding polynomials matches adding their lists position by position, and scaling a polynomial matches scaling its list.

Why three numbers for degree at most 2? We need a place for the constant, the $$t$$ term, *and* the $$t^2$$ term. Powers start at zero, even when our counting fingers don't.

This does not say that polynomials and coordinate lists are identical in every way. Polynomials also have operations such as multiplication and composition. The isomorphism describes just the structure we are considering here, addition and scalar multiplication.

The finite-dimensional condition matters. The space of all polynomials has no finite basis, so it is not covered by the statement that an $$n$$-dimensional space is isomorphic to $$\mathbb{R}^n$$.
