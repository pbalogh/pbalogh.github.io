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

Think about mixing colored light on a screen. One way to describe a pixel is to say how much red, green, and blue light it uses. Each number has its own job: changing the red amount doesn't, by itself, change the green or blue amount.

Imagine the three basic ingredients as $$(1,0,0)$$, $$(0,1,0)$$, and $$(0,0,1)$$. For example, the recipe $$(0.5,0.25,0)$$ uses half a unit of the first ingredient, a quarter of the second, and none of the third. We can write the same recipe as:

$$0.5(1,0,0)+0.25(0,1,0)+0(0,0,1)=(0.5,0.25,0).$$

Those three ingredients are a basis for our *space of three-number recipes*. Together they can make any such recipe, and none is redundant: we can't make the blue ingredient by mixing only the red and green ones. Leave one out, and we've lost a way to adjust one of the numbers independently.

There's a catch to the color analogy. A real screen's red, green, and blue lights can't reproduce every color a person can see. And physical light amounts can't be negative, while our vector space allows any real-number coordinates, including negative ones. So the basis is for the mathematical space of RGB number triples, not for every visible color.

The same idea works with arrows. To build every arrow on a plane, we need two independent directions; for a line through the origin, we need just one. We can choose different arrows, but we can't get a whole plane from only one arrow.

Why can't we sneak in a third basis arrow on the plane? Once we have two independent arrows there, we can already make every vector in the plane, including that third arrow. So the third would be redundant.

The reason is an exchange argument. Suppose a space is spanned by a list of $$m$$ vectors, and we have a linearly independent list of $$n$$ vectors. Take the first vector from the independent list. Since the spanning list can build every vector in the space, it can build this one too. At least one of the spanning vectors must have a nonzero coefficient in that expression, otherwise the new vector would be in the span of the previously chosen independent vectors. Solve for that spanning vector and replace it with the new one. The list still spans the space.

Repeat with each vector from the independent list. Each step uses a different vector from the spanning list, so we can do this at most $$m$$ times. Therefore $$n\leq m$$.

If both lists are bases, each is both spanning and linearly independent. Applying the inequality in both directions shows that their sizes must match.

That paragraph is a sketch of the general argument. Its core idea is the same as the plane example: an independent list can't have more genuinely new ingredients than a list that already builds the whole space.

So $$\mathbb{R}^2$$ has dimension two, no matter which pair of independent vectors we use as its basis. The coordinates may change, but the dimension does not.

## Subspaces

A subset $$W$$ of a vector space $$V$$ is a **subspace** when the same addition and scaling operations make $$W$$ a vector space too. In practice, this means sums and scalar multiples of vectors in $$W$$ stay in $$W$$, and $$W$$ contains the same zero vector as $$V$$.

In the plane, a line through the origin is a subspace: adding two vectors on it or scaling one keeps us on the line. A parallel line that misses the origin is not a subspace, because it does not contain the zero vector.

For example, all the pairs $$(t,0)$$ form the horizontal line through zero. Add $$(2,0)$$ and $$(3,0)$$ and you get $$(5,0)$$, still on the line. Double $$(2,0)$$ and you get $$(4,0)$$, still there. But the parallel line of pairs $$(t,1)$$ doesn't even contain $$(0,0)$$, and doubling $$(2,1)$$ takes us off it to $$(4,2)$$.

More generally, the span of $$k$$ linearly independent vectors is a $$k$$-dimensional subspace. Dimension counts how many independent directions are needed, not how the subspace is positioned or labeled.

This way of counting gives us a bridge from abstract vector spaces to concrete calculations. Next, we will encode linear maps as tables of numbers.
