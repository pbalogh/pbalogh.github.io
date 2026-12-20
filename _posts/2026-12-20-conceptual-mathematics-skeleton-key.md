---
layout: post
title: 'A Skeleton Key to Conceptual Mathematics'
date: 2026-12-20 08:24:00 -0500
intro: An original reading companion to Lawvere and Schanuel, especially for TypeScript programmers.
book: conceptual-mathematics
series: Getting Started
permalink: /conceptual-mathematics/skeleton-key/
---

*Especially for TypeScript programmers*

You've probably seen a function like `(value: A) => B` more times than you can count. It takes an `A` and gives you a `B`. You already have a feel for plugging functions together, following data through them, and asking whether two routes get the same result.

Let's bring that experience along as we read the second edition of *Conceptual Mathematics: A First Introduction to Categories*, by F. William Lawvere and Stephen H. Schanuel. These notes are a companion to the book, a place to slow down, try small examples, and get our bearings before returning to the original.

We're not going to say that category theory is secretly TypeScript, or that its objects are the same thing as types. Programming gives us some friendly places to start. When the comparison stops helping, we'll say so and follow the mathematics.

## A familiar starting point

Here's that familiar function shape:

```ts
type Transform<A, B> = (value: A) => B;
```

It looks a lot like a mathematical function from a set $$A$$ to a set $$B$$. Such a function assigns exactly one output in $$B$$ to every input in $$A$$. In the signature, `A` is the input type and `B` is the return type, a useful first picture of the function's domain and codomain.

There is a wrinkle: a TypeScript signature can't promise that the code won't throw, run forever, or depend on changing state. Mathematical functions don't have those surprises. We'll keep that difference in mind as we use signatures to get comfortable with the notation.

The type checker is helpful, but it doesn't follow our code home at night.

The questions ahead may already feel familiar: What things are we working with? How can we get from one to another? When can we put those steps together? The book gives those questions precise mathematical answers, and we'll use code to help us see what's going on.

## How to use these notes

Keep the book nearby and read each note alongside the indicated pages. References use the printed page numbers in the second edition.

The book has two kinds of reading: Articles introduce ideas, and Sessions revisit them through discussion and examples. Session 1 gives us a preview. Then Article I and Sessions 2 and 3 get us started with sets and maps. We'll follow the same route.
