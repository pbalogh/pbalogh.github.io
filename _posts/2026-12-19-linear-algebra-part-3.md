---
layout: post
title: 'Linear Algebra, Part 3'
date: 2026-12-19 20:51:11 -0500
intro: Bases give a compact coordinate system for a vector space.
series: Linear Algebra
---

We have seen that vectors can be added and scaled. A **linear combination** of vectors $$v_1,\ldots,v_k$$ is any expression of the form:

$$a_1v_1+\cdots+a_kv_k,$$

where each $$a_i$$ is a scalar. Remember, a **scalar** is a number we multiply a vector by to scale it. For example, 2 doubles it, 1/2 halves it, and -1 reverses its direction. Zero shrinks it all the way to the zero vector.

The set of all linear combinations of a collection of vectors is called their **span**.

Let's give those words a little less room to hide. Take $$(1,0)$$ and $$(0,1)$$. Multiply the first by 3, multiply the second by -2, and add:

$$3(1,0)+(-2)(0,1)=(3,-2).$$

That's one linear combination. The **span** is the whole collection of vectors we can make by picking any numbers for those multipliers. With these two ingredients, we can make every pair of real numbers.

## The Standard Basis

In $$\mathbb{R}^2$$, let:

$$e_1=(1,0),\qquad e_2=(0,1).$$

Every vector $$(x,y)$$ can be written:

$$ (x,y)=x e_1+y e_2.$$

So $$e_1$$ and $$e_2$$ span the plane. They also provide a unique way to write every vector, because the first coordinate fixes the coefficient of $$e_1$$ and the second fixes the coefficient of $$e_2$$.

Together, they form the **standard basis** of $$\mathbb{R}^2$$.

In other words, the first arrow supplies the horizontal part, and the second supplies the vertical part. To make $$(3,-2)$$, we need exactly 3 of the first and -2 of the second. Those two numbers are its coordinates in this basis.

## Other Bases, Other Coordinates

The standard basis is not the only choice. Consider:

$$v_1=(1,1),\qquad v_2=(1,-1).$$

For any $$(x,y)$$, choose:

$$a=\frac{x+y}{2},\qquad b=\frac{x-y}{2}.$$

Then:

$$av_1+bv_2=(a+b,a-b)=(x,y).$$

These two vectors also span the plane, and the coefficients are uniquely determined. They give a different coordinate system for the same vectors.

For a concrete example, $$(3,1)=2(1,1)+1(1,-1)$$. In the standard basis we call that vector $$(3,1)$$; in this new basis its coordinates are $$(2,1)$$. Same arrow, different instructions for building it.

A **basis** is a spanning set with no unnecessary vectors. Equivalently, its vectors are linearly independent: the only way to combine them to get the zero vector is to use zero for every coefficient.

“No unnecessary vectors” means none of them can be made from the others. If we tried to use $$(1,0)$$ and $$(2,0)$$ as our two ingredients, the second is just twice the first. They only reach the horizontal line, and the zero vector has more than one recipe: $$2(1,0)-1(2,0)=(0,0)$$ as well as $$0(1,0)+0(2,0)=(0,0)$$.

That independence guarantees unique coordinates. If one vector had two different combinations, subtracting them would create a nonzero combination equal to zero.

Choosing a basis is like choosing how to describe a point. The point does not change, but a useful set of basis vectors can make a problem much easier to express or compute.

Next, we will see how every basis of a finite-dimensional vector space has the same number of vectors, which lets us define dimension.
