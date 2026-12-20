---
layout: post
title: 'Article I: Objects, Maps, and Composition'
date: 2026-12-20 08:24:02 -0500
intro: Start with finite sets to see what the arrows and their composition mean.
book: conceptual-mathematics
series: Conceptual Mathematics Part I
permalink: /conceptual-mathematics/article-1/
---

**Read alongside:** Article I and its category summary, printed pages 13–21, of the second edition of *Conceptual Mathematics*.

Before the book gives us a general definition of a category, it introduces one we can get our hands on: finite sets, with functions between them. Let's keep that example nearby as the new vocabulary arrives.

## A map is more than a signature

Let's take $$A=\{a,b,c\}$$ and $$B=\{0,1\}$$. A map $$f:A\to B$$ could send $$a$$ and $$b$$ to $$0$$, and $$c$$ to $$1$$.

Each element of $$A$$, the **domain**, gets exactly one output in $$B$$, the **codomain**. Think of the domain as the function's argument type and the codomain as its return type: for `(item: Item) => Bit`, those are `Item` and `Bit`.

Two inputs can land on the same output, as $$a$$ and $$b$$ do here. And we don't have to use every element of the codomain, just as a function doesn't have to return every value allowed by its return type.

The arrow tells us where the map starts and where it ends. In TypeScript, we might picture this particular assignment like so:

```ts
type Item = "a" | "b" | "c";
type Bit = 0 | 1;
const f = (item: Item): Bit => item === "c" ? 1 : 0;
```

The signature points in the right direction, but remember our wrinkle from the introduction: TypeScript functions can throw, loop forever, or depend on state. When we talk about a map of sets, each input has a definite output.

## Two pictures, two scales

The book gives us two ways to draw a map. An **internal diagram** shows the individual elements and where each one goes, rather like a lookup table listing every input and output. An **external diagram** steps back and draws one arrow, $$A\xrightarrow{f}B$$, for the whole map. Think of the latter as naming a function and showing its input and output types, without listing its individual results.

Could we sketch the internal diagram with TypeScript types instead of drawing arrows? For this small, finite example, we can use **overloads** to describe the input/output pairs:

```ts
// Uses Item and Bit from above.
type Diagram = {
  (item: "a"): 0;
  (item: "b"): 0;
  (item: "c"): 1;
  (item: Item): Bit;
};

declare const diagram: Diagram;
const fromA: 0 = diagram("a");
declare const someItem: Item;
const fromAny: Bit = diagram(someItem);
```

The first three signatures say where each individual input goes. The last one lets us call `diagram` with a value known only to be an `Item`, and tells us the result is a `Bit`. Without it, TypeScript can't pick one of the literal overloads for `someItem`.

What if the first signature were `(item: "a"): 0 | 1` instead? That would allow either output for `"a"`, so it wouldn't tell us which arrow to draw. And a union of separate function types isn't quite the same as an overloaded function type, the latter describes one function with several call signatures.

One important difference from the mathematical diagram: `declare` describes a function to the type checker, it doesn't create one or prove that a real implementation behaves as promised. Our earlier `f` also has the broader `(item: Item) => Bit` type, which doesn't record the individual results in its signature.

Now suppose we have another map, $$g:B\to C$$. We can follow $$f$$ with $$g$$, getting a **composite map** $$g\circ f:A\to C$$. It sends $$x$$ to $$g(f(x))$$, just like calling `g(f(x))` in TypeScript.

The notation takes a little getting used to: read it from right to left, just as you would the nested function calls. And the middle has to match. In TypeScript terms, we need `f` to return a thing of a type that `g` accepts as an argument. For maps in a category, the codomain of $$f$$ must be the same object as the domain of $$g$$.

## Identity and associativity

There's a particularly uneventful map on every set: the **identity** $$1_A:A\to A$$, which sends each element right back to itself. In TypeScript, think `(value: Item): Item => value`. Add the identity before or after a compatible map and nothing changes.

It has one job, leaving things exactly as it found them. If only every houseguest were so considerate.

Composition is also associative:

$$h\circ(g\circ f)=(h\circ g)\circ f.$$

The parentheses change, but the order doesn't. In our finite-set example, both sides send $$x$$ to $$h(g(f(x)))$$. It's the same pipeline of calls in TypeScript, whether we first package up `f` and `g` or `g` and `h`.

The general definition of a category keeps the objects, arrows, identities, composition, and these laws. What changes is what the objects and arrows can be: arrows need not be functions between sets. As you read the summary, see if you can spot which facts belong to our example and which ones every category needs.
