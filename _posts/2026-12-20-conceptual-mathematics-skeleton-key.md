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

## A tiny compression problem

Before we get to categories, let's try a programmer's question: **if we turn some data into a shorter code, can we get the original back?** Start with just two colors:

```ts
type Color = "red" | "blue";
type Code = "r" | "b";

const encodeColor = (color: Color): Code =>
  color === "red" ? "r" : "b";

const decodeColor = (code: Code): Color =>
  code === "r" ? "red" : "blue";

decodeColor(encodeColor("red"));  // "red"
decodeColor(encodeColor("blue")); // "blue"
```

Each color gets its own code, so these two values survive a round trip. Now suppose our input can also be `"red-2"`, but we keep only the color when we encode it:

```ts
type Label = Color | "red-2";

const encodeLabel = (label: Label): Code =>
  label === "blue" ? "b" : "r";

encodeLabel("red");   // "r"
encodeLabel("red-2"); // "r"
encodeLabel("blue");  // "b"

decodeColor(encodeLabel("red-2")); // "red", not "red-2"
```

<figure>
  <img src="{{ '/images/compression-lost-information.svg' | relative_url }}" alt="With two colors, red becomes r and returns to red, while blue becomes b and returns to blue. After adding red-2, both red and red-2 become r. The code r alone does not say which of the two was the original.">
</figure>

The problem isn't that `decodeColor` needs to be cleverer. It receives the same `"r"` for two different originals. With only that code, a decoder has no way to know which one to return every time. To recover the exact original, we'd need to preserve the distinction, perhaps with another code or extra data.

This little code is an illustration, not a practical compression format. But the same question matters in bigger systems:

- **Lossy images:** compression can discard detail. Decompression produces an image, but in general can't recover the exact original from the compressed data alone.
- **Database migrations:** if we keep only the calendar date from a timestamp, different times can become the same date. The date alone can't tell us the original time.
- **Logs and analytics:** a count can tell us how many requests happened, but not their individual order or details if those weren't retained elsewhere.

The useful question is not just “can I write a function back?” It's **“which round trip gets me back to where I started, and for which inputs?”** Here, `encodeLabel(decodeColor(code))` gives the original code for both codes, but `decodeColor(encodeLabel(label))` can't recover every label. Those two directions can behave differently.

Category theory gives us tools for asking that kind of question about maps and how they fit together. It doesn't make information reappear, but it can help us notice exactly where we stopped being able to recover it. We'll revisit this idea with tickets in [Sessions 8 and 9]({{ '/conceptual-mathematics/sections-and-idempotents/' | relative_url }}).

## What else can category theory do?

Information loss is just one example of a broader power: category theory helps us reason about how pieces connect, and what remains true when we combine or transform them.

A few programmer-friendly examples:

- **Composition:** If each pipeline stage keeps a promise, we can often establish a promise about the whole pipeline without inspecting every detail at once.
- **Reusable patterns:** A `map` over a list, an optional value, or a tree has the same basic idea: transform the contents while preserving the surrounding structure. Functors make that shared pattern precise.
- **Building the right thing:** Products, sums, and other constructions describe what a component does through how other components connect to it. This can help us recognize the same design in different domains.
- **Combining data:** A database join can be understood as pairing records whose keys match, an example of a construction called a *pullback*. The same pattern appears whenever two things must agree on a shared value.
- **Changing representations safely:** A commuting diagram expresses a practical promise: whether we transform then process, or process then transform, we get the same result. That's useful when comparing implementations or representations.

The visceral payoff is less “now I can write a program I couldn't before” and more **“I can recognize the same problem in unfamiliar clothing, reuse its solution, and know exactly what must be true for it to work.”**

## Is there a catalog of patterns?

Yes! There's a large collection of reusable constructions and theorems, though not one canonical “Gang of Four” catalog. The connection to design patterns is real: each pattern describes a recurring problem, a way to build a solution, and conditions under which it works.

| If your problem looks like... | A pattern to investigate |
|---|---|
| “I need to combine independent summaries.” | **Monoids:** summarize chunks and combine the results. Associativity lets you regroup work; changing order also requires commutativity. |
| “I need to bring records together when their keys agree.” | **Pullbacks:** construct matching pairs, as in a set-based inner join. |
| “A value can be one of several different kinds.” | **Coproducts:** represent alternatives with tags, then handle each case. |
| “I need to transform values without changing their container's shape.” | **Functors:** capture the shared idea behind mapping over lists, optional values, and other structures. |

These aren't necessarily discoveries unique to category theory. Its contribution is a language for recognizing the common structure, plus laws and theorems you can carry between settings. You still have to check that your particular situation satisfies the assumptions.

Two useful starting points are [*Category Theory for Programmers*](https://bartoszmilewski.com/2014/10/28/category-theory-for-programmers-the-preface/), which connects the ideas to programming, and [*Seven Sketches in Compositionality*](https://arxiv.org/abs/1803.05316), which explores applications including databases, circuits, and dynamical systems.

The selling point: **learn to recognize a problem's shape, and you gain access to a library of patterns, along with reasons they work.**

## Can category theory help us be creative?

**Yes, it can help you *see possible designs*, not just check designs you already have.** It does this by changing the questions you ask: What relationships matter? What structure should survive a transformation? Is there a smaller pattern hiding inside this problem?

For example, suppose you're building a dashboard from millions of request logs. You might first imagine loading all the logs and calculating the totals. A different question suggests another design: **can I summarize each batch, then combine the summaries?**

If a summary contains a request count and an error count, you can combine two summaries by adding their respective counts. Now the same idea supports streaming, parallel workers, and merging results from different servers. You've moved from “how do I process this huge list?” to “how do small summaries combine?”

Those summaries and their combining operation form a *monoid*, the same kind of structure we'll explore later with step counts. Recognizing it suggests a whole family of designs, along with properties to check.

It's a bit like learning perspective in drawing: it doesn't decide what to draw, but it gives you new ways to imagine and construct a scene. **Category theory won't supply the insight automatically**, and you don't need it to invent the dashboard solution. But its patterns can make promising questions and connections easier to notice.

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
