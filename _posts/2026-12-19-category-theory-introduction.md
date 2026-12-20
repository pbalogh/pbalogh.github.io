---
layout: post
title: 'Introduction'
date: 2026-12-19 21:18:00 -0500
intro: Category theory studies objects through the maps between them.
book: category-theory-for-the-sciences
series: Introduction
permalink: /category-theory-for-the-sciences/introduction/
---

For a TypeScript developer, a function signature such as `(value: A) => B` is familiar: it accepts an `A` and returns a `B`. That is a useful starting picture for a mathematical function from a set $$A$$ to a set $$B$$. The analogy is a way into the subject, not a claim that category theory is defined by a programming language.

Category theory focuses on relationships that remain meaningful across different kinds of mathematical objects. Instead of asking only what an object is made of, we can ask which maps go between objects and how those maps compose.

## Objects and Arrows

A category has objects and morphisms, often drawn as arrows. Each object has an identity arrow, and compatible arrows can be composed. In TypeScript, the identity function is easy to recognize:

```ts
const identity = <A>(value: A): A => value;
```

Composition is the familiar act of passing one function's result to another:

```ts
const compose =
  <A, B, C>(g: (value: B) => C, f: (value: A) => B) =>
  (value: A): C => g(f(value));
```

Mathematically, composition must be associative: combining three arrows does not depend on where we put the parentheses.

These rules are small, but they describe many settings. Sets and mathematical functions form a category. A function maps every element of one set to exactly one element of another, identity functions leave elements unchanged, and ordinary function composition supplies the operation on arrows.

## Why This Viewpoint Helps

The same pattern can appear in algebra, geometry, logic, and data. A categorical description lets us compare settings by the maps they allow, rather than by their internal representation.

This is not a shortcut around definitions. To use the abstraction well, we need to know what counts as an object, which maps are allowed, and how they compose. The TypeScript examples assume idealized functions that always return a result and have no hidden effects. Real programs can throw, mutate state, or fail to terminate, so their behavior is not automatically a mathematical function of this kind. Starting with sets and functions gives us a familiar place to check the rules before using them in less familiar examples.
