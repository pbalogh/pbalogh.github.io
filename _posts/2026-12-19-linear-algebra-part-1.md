---
layout: post
title: 'Linear Algebra, Part 1'
date: 2026-12-19 20:51:09 -0500
intro: Vector spaces let us study addition and scaling beyond coordinate tuples.
series: Linear Algebra
---

The word **vector** often brings to mind a tuple such as $$(2, -1)$$. But vectors can be other kinds of objects too. What matters is not what the objects are made of, but whether they can be added and scaled in ways that obey familiar arithmetic rules.

A set with those operations and rules is called a **vector space**.

That's a lot to pack into two sentences. Let's unpack it.

Start with a pair of numbers, say $$(2,-1)$$. We can add another pair, one position at a time:

$$(2,-1)+(3,4)=(5,3).$$

We can also multiply the whole pair by a number:

$$2(2,-1)=(4,-2).$$

That number doing the multiplying is called a **scalar**. The fancy word is handy because it lets us distinguish the number 2 from the vector $$(2,-1)$$ that we're scaling.

For now, our scalars are real numbers, the familiar number-line numbers, including fractions and negatives. So multiplying by -1 flips both signs: $$-1(2,-1)=(-2,1)$$.

## What the Rules Need to Do

In a vector space, adding two vectors gives another vector. There is a zero vector, and every vector has an additive inverse. Addition is associative and commutative.

In humanspeak:

- **Another vector:** adding two allowed vectors doesn't throw us out of the space.
- **Zero vector:** there's a vector that leaves every vector unchanged when we add it. For pairs, that's $$(0,0)$$.
- **Additive inverse:** every vector has an “undo” for addition. The undo for $$(2,-1)$$ is $$(-2,1)$$, because they add to $$(0,0)$$.
- **Associative and commutative:** we can regroup additions, and we can swap their order, without changing the result.

The other rules tell us how those scalars behave. Scaling plays nicely with addition:

$$a(u+v)=au+av,\qquad (a+b)v=av+bv,$$

and successive scaling combines as expected:

$$a(bv)=(ab)v,\qquad 1v=v.$$

For example, doubling two vectors after adding them gives the same answer as doubling each first and then adding. And scaling by 3 and then 2 has the same effect as scaling by 6.

These laws make addition and scaling behave like the arithmetic we already know, without requiring the vectors themselves to be numbers.

## Different Objects, Same Pattern

The usual coordinate space $$\mathbb{R}^n$$ is a vector space. Add tuples one coordinate at a time, and scale each coordinate by the same real number.

That symbol just means “lists of n real numbers.” So $$\mathbb{R}^2$$ is the space of pairs, and $$\mathbb{R}^3$$ is the space of triples. The superscript tells us how many coordinates there are, not that we're raising a particular number to a power.

Polynomials also form a vector space. Add their coefficients term by term, and scale each coefficient. The zero vector is the zero polynomial.

For example, $$(1+2x)+(3+x)=4+3x$$, and $$2(1+2x)=2+4x$$. In this space, a vector can be a whole polynomial. It doesn't need to look like an arrow or a list.

Functions from a set $$X$$ to the real numbers form a vector space too. Add two functions by adding their outputs at each input, and scale a function by scaling all its outputs.

These examples look different, but the operations obey the same rules. A theorem proved from those rules can apply to all of them.

## A Geometric Picture

In $$\mathbb{R}^2$$, we can draw vectors as arrows from the origin. Adding vectors places the tail of one at the head of the other. Scaling stretches, shrinks, or reverses the direction of an arrow.

The vectors that are scalar multiples of one nonzero vector form a line through the origin. If we first shift that line by another vector, we get a parallel line that may not pass through the origin.

A vector space gives us addition and scaling, but not automatically distances or angles. Those require additional structure. For now, we will focus on what addition and scaling alone let us say.

The functions between vector spaces that preserve these operations are called linear maps.

“Preserve” is doing some work in that sentence. It means we can add or scale before using the function, or use the function first and then add or scale, and get the same answer. That's what we'll test next.
