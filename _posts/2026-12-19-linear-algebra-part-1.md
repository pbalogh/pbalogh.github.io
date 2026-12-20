---
layout: post
title: 'Linear Algebra, Part 1'
date: 2026-12-19 20:51:09 -0500
intro: Vector spaces let us study addition and scaling beyond coordinate tuples.
series: Linear Algebra
---

The word **vector** often brings to mind a tuple such as $$(2, -1)$$. But vectors can be other kinds of objects too. What matters is not what the objects are made of, but whether they can be added and scaled in ways that obey familiar arithmetic rules.

A set with those operations and rules is called a **vector space**.

## What the Rules Need to Do

In a vector space, adding two vectors gives another vector. There is a zero vector, and every vector has an additive inverse. Addition is associative and commutative.

We can also multiply a vector by a real number, called a **scalar**. Scaling behaves consistently with addition:

$$a(u+v)=au+av,\qquad (a+b)v=av+bv,$$

and successive scaling combines as expected:

$$a(bv)=(ab)v,\qquad 1v=v.$$

These laws make addition and scaling behave like the arithmetic we already know, without requiring the vectors themselves to be numbers.

## Different Objects, Same Pattern

The usual coordinate space $$\mathbb{R}^n$$ is a vector space. Add tuples one coordinate at a time, and scale each coordinate by the same real number.

Polynomials also form a vector space. Add their coefficients term by term, and scale each coefficient. The zero vector is the zero polynomial.

Functions from a set $$X$$ to the real numbers form a vector space too. Add two functions by adding their outputs at each input, and scale a function by scaling all its outputs.

These examples look different, but the operations obey the same rules. A theorem proved from those rules can apply to all of them.

## A Geometric Picture

In $$\mathbb{R}^2$$, we can draw vectors as arrows from the origin. Adding vectors places the tail of one at the head of the other. Scaling stretches, shrinks, or reverses the direction of an arrow.

The vectors that are scalar multiples of one nonzero vector form a line through the origin. If we first shift that line by another vector, we get a parallel line that may not pass through the origin.

A vector space gives us addition and scaling, but not automatically distances or angles. Those require additional structure. For now, we will focus on what addition and scaling alone let us say.

The functions between vector spaces that preserve these operations are called linear maps.
