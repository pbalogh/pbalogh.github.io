---
layout: post
title: 'Linear Algebra, Part 3'
date: 2026-12-19 20:51:11 -0500
intro: Bases give a compact coordinate system for a vector space.
series: Linear Algebra
---

We have seen that vectors can be added and scaled. A **linear combination** of vectors $$v_1,\ldots,v_k$$ is any expression of the form:

$$a_1v_1+\cdots+a_kv_k,$$

where each $$a_i$$ is a scalar.

The set of all linear combinations of a collection of vectors is called their **span**.

## The Standard Basis

In $$\mathbb{R}^2$$, let:

$$e_1=(1,0),\qquad e_2=(0,1).$$

Every vector $$(x,y)$$ can be written:

$$ (x,y)=x e_1+y e_2.$$

So $$e_1$$ and $$e_2$$ span the plane. They also provide a unique way to write every vector, because the first coordinate fixes the coefficient of $$e_1$$ and the second fixes the coefficient of $$e_2$$.

Together, they form the **standard basis** of $$\mathbb{R}^2$$.

## Other Bases, Other Coordinates

The standard basis is not the only choice. Consider:

$$v_1=(1,1),\qquad v_2=(1,-1).$$

For any $$(x,y)$$, choose:

$$a=\frac{x+y}{2},\qquad b=\frac{x-y}{2}.$$

Then:

$$av_1+bv_2=(a+b,a-b)=(x,y).$$

These two vectors also span the plane, and the coefficients are uniquely determined. They give a different coordinate system for the same vectors.

A **basis** is a spanning set with no unnecessary vectors. Equivalently, its vectors are linearly independent: the only way to combine them to get the zero vector is to use zero for every coefficient.

That independence guarantees unique coordinates. If one vector had two different combinations, subtracting them would create a nonzero combination equal to zero.

Choosing a basis is like choosing how to describe a point. The point does not change, but a useful set of basis vectors can make a problem much easier to express or compute.

Next, we will see how every basis of a finite-dimensional vector space has the same number of vectors, which lets us define dimension.
