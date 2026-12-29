---
layout: post
title: 'Linear Algebra, Part 2'
date: 2026-12-19 20:51:10 -0500
intro: A linear map preserves addition and scalar multiplication.
series: Linear Algebra
---

A vector space is defined by addition and scaling. A function between vector spaces is especially useful when it preserves those two operations.

Imagine a machine that doubles a pair: put in $$(x,y)$$ and get out $$(2x,2y)$$. We could add two pairs and *then* put the result through the machine. Or we could put each pair through the machine first and add the outputs.

Using $$(1,2)$$ and $$(3,4)$$, the first route doubles $$(4,6)$$ to get $$(8,12)$$. The second route adds $$(2,4)$$ and $$(6,8)$$, also getting $$(8,12)$$. Linearity asks for that agreement for **every** pair of inputs, and a similar agreement for scaling.

Let $$X$$ and $$Y$$ be vector spaces, and let $$f:X\to Y$$. The function is **linear** if, for all vectors $$u,v\in X$$ and scalars $$c$$:

$$f(u+v)=f(u)+f(v),$$

and:

$$f(cv)=cf(v).$$

The addition on the left happens in $$X$$, and the addition on the right happens in $$Y$$. The notation is compact because the vector spaces tell us which operation is meant.

The first equation says “add, then transform” agrees with “transform each, then add.” The second says “scale, then transform” agrees with “transform, then scale.” We have to check both promises.

Not every machine keeps them. Consider one that takes a pair and adds $$(1,0)$$. It sends the zero vector $$(0,0)$$ to $$(1,0)$$, so it isn't linear. Being a perfectly good function doesn't automatically make it a linear one.

## Evaluating a Polynomial

Take the vector space of polynomials and the vector space of real numbers. For a fixed number $$a$$, define evaluation by:

$$\operatorname{eval}_a(p)=p(a).$$

Read that as “take the polynomial p and plug a into it.” The number a is fixed while we're using this map. The input to the map is the **whole polynomial**, and the output is a number.

For example, if we fix $$a=2$$ and give the map $$p(x)=1+x$$, it returns $$p(2)=3$$. If $$q(x)=2x$$, it returns $$q(2)=4$$. Adding the polynomials first gives $$1+3x$$, which returns 7 at 2. Adding the separate answers also gives 3 + 4 = 7.

This function is linear. Adding two polynomials and then evaluating gives:

$$\operatorname{eval}_a(p+q)=(p+q)(a)=p(a)+q(a).$$

Scaling a polynomial and then evaluating gives:

$$\operatorname{eval}_a(cp)=(cp)(a)=c\,p(a).$$

So evaluation preserves both operations.

Another example is the function from $$\mathbb{R}^3$$ to $$\mathbb{R}^2$$ given by:

$$(a,b,c)\mapsto(-2a+3b,c).$$

It takes a triple of numbers to a pair, using linear combinations of the inputs.

For instance, $$(1,2,3)$$ goes to $$(-2+6,3)=(4,3)$$. “Linear combination” here just means we multiply inputs by numbers and add the results, as with $$-2a+3b$$.

## A Consequence

Every linear map sends the zero vector to the zero vector. Using scalar multiplication:

$$f(0_X)=f(0\cdot 0_X)=0\cdot f(0_X)=0_Y.$$

Here, $$0_X$$ and $$0_Y$$ are the zero vectors in the input and output spaces. This is a small example of how the definition carries useful consequences. We chose the two conditions because they preserve the vector-space operations, then properties follow from those conditions.

The subscripts are name tags: the two spaces might have different kinds of zero. For example, the zero polynomial is the input zero, while the number 0 is the output zero for our evaluation map.

Next, we will use linear combinations to describe how a small collection of vectors can build an entire space.
