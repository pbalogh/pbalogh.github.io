---
layout: post
title: 'Sessions 2 and 3: When Are Maps the Same?'
date: 2026-12-20 08:24:03 -0500
intro: Compare maps by their outputs, then count the choices a map can make.
book: conceptual-mathematics
series: Conceptual Mathematics Part I
permalink: /conceptual-mathematics/sessions-2-3/
---

**Read alongside:** Sessions 2 and 3, printed pages 22–36, of the second edition of *Conceptual Mathematics*.

Can two functions be written differently and still be the same map? Yes. For maps of sets, we care whether they have the same domain and codomain and give the same output for every input. The steps used to calculate those outputs can be different.

In TypeScript terms, imagine two well-behaved functions with the same input and output types that return the same value for every input. That's a comparison of their behavior, not JavaScript's `===` test for whether they're the same function object.

For example, over the integers, let $$f(n)=n+n$$ and $$g(n)=2n$$. Both are maps $$\mathbb Z\to\mathbb Z$$, but that's not why they're the same map. They're the same because $$n+n=2n$$ for *every* integer $$n$$.

Now let $$h(n)=3n$$. It's also a map $$\mathbb Z\to\mathbb Z$$, but it isn't the same map: at input $$1$$, $$f$$ gives $$2$$ and $$h$$ gives $$3$$. The arrow $$\mathbb Z\to\mathbb Z$$ tells us the domain and codomain, not which output goes with each input.

It's like these TypeScript functions:

```ts
const f = (n: bigint): bigint => n + n;
const g = (n: bigint): bigint => 2n * n;
const h = (n: bigint): bigint => 3n * n;
```

All three have the same `(n: bigint) => bigint` signature. That doesn't make them interchangeable: `f(1n)` is `2n`, while `h(1n)` is `3n`. The type signature tells us what can go in and what kind of thing comes out, not the particular result. `bigint` is a useful programming comparison here, but the mathematical statement is about all integers.

As programmers, we might reach for a few tests. Those can find a difference, but for an infinite domain, a handful of passing examples can't tell us the maps agree everywhere. We need an argument that covers every input.

## Following a route

Remember our two kinds of diagram? If $$f:A\to B$$ and $$g:B\to C$$, an internal diagram lets us follow an element through both maps. An external diagram lets us step back and see the route: $$A\xrightarrow{f}B\xrightarrow{g}C$$. Either way, $$g\circ f$$ is one map from $$A$$ to $$C$$.

An identity leaves each element where it started. And if we have three compatible maps, we can group their compositions either way without changing their order. Associativity lets us move the parentheses, not swap the maps.

## Counting possible maps

How many different maps can we make? Suppose the domain has two distinct elements and the codomain has four. We have four choices for the first input, and four choices for the second. That's $$4\times4=16$$ maps.

Here's one way to make those choices in TypeScript:

```ts
type Button = "left" | "right";
type Color = "red" | "blue" | "green" | "yellow";

const colors: Record<Button, Color> = {
  left: "red",
  right: "blue",
};

const colorFor = (button: Button): Color => colors[button];
```

The table gives us an output for each input: `colorFor("left")` returns `"red"`, and `colorFor("right")` returns `"blue"`. We could choose any of the four colors for `left` and, independently, any of the four for `right`. They can even be the same color. Each of those 16 tables describes a different assignment of outputs to inputs.

We're counting mathematical maps, though, not pieces of TypeScript source code. We could write the same assignment with an `if` statement instead of a table, or in plenty of other ways, and it would still describe the same map of sets. A real TypeScript function can also do things a mathematical function can't, like change its answer depending on mutable state.

With $$m$$ elements in a finite domain and $$n$$ in a finite codomain, the same reasoning gives us $$n^m$$ maps.

What if a set is empty? There is exactly one map from the empty set to any set, even itself: there are no inputs that need an output. Any two such maps agree on every input, because there aren't any inputs to disagree about. Quite possibly the world's easiest assignment, no inputs, no complaints.

TypeScript's `never` gives us a first picture of a type with no values. So an empty domain looks more like an argument of type `never`:

```ts
const fromEmpty = (value: never): string => value;
```

In ordinary type-checked code, there's no `never` value we can pass in. The return works because `never` is assignable to `string`, but there's no valid input on which to see a return value.

That's different from `() => never`: that function takes **no arguments** and can be called as `f()`, but it never returns normally, perhaps because it throws or loops forever. No argument is not the same as an argument with no possible value.

This is still an analogy. TypeScript's `never` is a type-system concept, and JavaScript callers or unsafe casts can get around the type checker. The claim that there is exactly one empty map is a mathematical one, not a count of TypeScript function implementations.

But there is no map from a nonempty set to the empty set, because we'd have nowhere to send an input. In the empty-to-empty case, the counting convention $$0^0=1$$ records that one empty map.

Try drawing a tiny example as you read. Then change the domain or codomain and count again. Which choices have changed?
