---
layout: post
title: 'Linear Algebra, Part 2'
date: 2026-12-19 20:51:10 -0500
intro: A linear map preserves addition and scalar multiplication.
series: Linear Algebra
---

A vector space is defined by addition and scaling. A function between vector spaces is especially useful when it preserves those two operations.

Let $$X$$ and $$Y$$ be vector spaces, and let $$f:X\to Y$$. The function is **linear** if, for all vectors $$u,v\in X$$ and scalars $$c$$:

$$f(u+v)=f(u)+f(v),$$

and:

$$f(cv)=cf(v).$$

The addition on the left happens in $$X$$, and the addition on the right happens in $$Y$$. The notation is compact because the vector spaces tell us which operation is meant.

## Evaluating a Polynomial

Take the vector space of polynomials and the vector space of real numbers. For a fixed number $$a$$, define evaluation by:

$$\operatorname{eval}_a(p)=p(a).$$

This function is linear. Adding two polynomials and then evaluating gives:

$$\operatorname{eval}_a(p+q)=(p+q)(a)=p(a)+q(a).$$

Scaling a polynomial and then evaluating gives:

$$\operatorname{eval}_a(cp)=(cp)(a)=c\,p(a).$$

So evaluation preserves both operations.

Another example is the function from $$\mathbb{R}^3$$ to $$\mathbb{R}^2$$ given by:

$$(a,b,c)\mapsto(-2a+3b,c).$$

It takes a triple of numbers to a pair, using linear combinations of the inputs.

## A Consequence

Every linear map sends the zero vector to the zero vector. Using scalar multiplication:

$$f(0_X)=f(0\cdot 0_X)=0\cdot f(0_X)=0_Y.$$

Here, $$0_X$$ and $$0_Y$$ are the zero vectors in the input and output spaces. This is a small example of how the definition carries useful consequences. We chose the two conditions because they preserve the vector-space operations, then properties follow from those conditions.

Next, we will use linear combinations to describe how a small collection of vectors can build an entire space.
