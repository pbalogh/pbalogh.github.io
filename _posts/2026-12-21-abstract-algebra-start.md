---
layout: post
title: "A Friendly Start to Abstract Algebra"
date: 2026-12-21 09:00:00 -0500
intro: An original reading companion to Judson, with a route toward operads.
book: abstract-algebra
series: Abstract Algebra Getting Started
permalink: /abstract-algebra/start/
---

*Especially for TypeScript programmers*

What do adding integers, rotating an object, and rearranging a collection have in common? Not much in their day jobs. But each gives us things we can combine, and we can ask what rules that combining obeys.

These notes accompany Thomas Judson's [*Abstract Algebra: Theory and Applications*](https://math.libretexts.org/Bookshelves/Abstract_and_Geometric_Algebra/Abstract_Algebra%3A_Theory_and_Applications_%28Judson%29). We'll move slowly, use small examples, and keep the original book nearby. When a definition feels like it arrived by parachute, we'll stop and unpack it.

## Why are we here?

One destination (my big Ahabian white whale) is Saima Samchuck-Schnarch's [*An Introduction to Operad Theory*](https://alistairsavage.ca/pubs/Samchuck-Schnarch-Operads.pdf). Her introduction recommends Judson for abstract algebra and assumes some familiarity with groups, rings, linear algebra, and tensor products.

For now, we'll focus on groups, permutations, and how algebraic structures relate. We'll add other background when it becomes useful, rather than promising to absorb an entire library before looking at an operad.

## Bring your programming instincts

In TypeScript, a function can have a perfectly sensible signature and still give the wrong answer. Algebraic structures work with similarly important *behavioral promises*: a combination rule may have to be associative, have an identity, or make every move reversible. A type signature alone doesn't establish those laws.

We'll use code to explore particular finite examples. A mathematical set isn't automatically a TypeScript type, and JavaScript's `number` isn't the set of all mathematical integers. Those are useful comparisons, not reasons to pretend the differences disappear.

We start with [Chapter 3, Groups](https://math.libretexts.org/Bookshelves/Abstract_and_Geometric_Algebra/Abstract_Algebra%3A_Theory_and_Applications_%28Judson%29/03%3A_Groups). The book also has earlier chapters on background and integers, so dip into those whenever they're helpful.
