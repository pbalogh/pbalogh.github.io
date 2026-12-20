---
layout: post
title: 'Session 6: Sorting and Naming'
date: 2026-12-20 08:24:07 -0500
intro: One map can sort its inputs and name some of its outputs.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/sorting-and-naming/
---

**Read alongside:** Session 6, printed pages 81–85, of the second edition of *Conceptual Mathematics*.

The same function can answer two rather different questions. Given an input, what group does it belong to? Given an output, which inputs lead to it?

Let's give three mugs some jobs:

```ts
type Mug = "striped" | "spotted" | "plain";
type Job = "tea" | "coffee" | "pencils";

const jobFor: Record<Mug, Job> = {
  striped: "tea",
  spotted: "coffee",
  plain: "tea",
};

const jobOf = (mug: Mug): Job => jobFor[mug];
```

Mathematically, think of a map from the set of mugs to the set of jobs. The code is a small table for that map, assuming its entries stay put while we're looking.

## Sorting the inputs

A **fiber** is the whole bucket of inputs that produce one particular output. Pick an output, follow its arrows backward, and collect every input you find. The bucket might have many things in it, one thing, or nothing at all.

<figure>
  <img src="{{ '/images/fiber-mugs.svg' | relative_url }}" alt="Striped and plain mugs point to tea, the spotted mug points to coffee, and no mug points to pencils. The tea fiber contains two mugs, the coffee fiber one, and the pencils fiber is empty.">
  <figcaption>One bucket for each job, including an empty one for pencils.</figcaption>
</figure>

For `"tea"`, that bucket contains the striped and plain mugs. Mathematicians call it the fiber **over** `"tea"`. In TypeScript, we can find it by filtering a list containing each mug once:

```ts
const mugs: Mug[] = ["striped", "spotted", "plain"];
const teaMugs = mugs.filter(mug => jobOf(mug) === "tea");
// ["striped", "plain"]
```

We're collecting *all* the inputs that land on `"tea"`, not finding a single reverse function. The tea bucket is allowed to be crowded.

The coffee fiber has one mug. The pencils fiber is empty. A value can belong to the codomain, or return type in our analogy, without actually being returned for any input. The pencils will have to find another accommodation.

Each mug lands in exactly one fiber because our mathematical map gives every input exactly one output. Different fibers don't overlap.

### A small detour: fiber bundles

Fibers turn up in geometry, too. Picture a space, called the **total space**, organized over another space, called the **base**. A map called the **projection** sends each point in the total space to a point on the base. All the points that land on one particular base point make up its fiber.

A **fiber bundle** has extra structure: locally, it looks like a patch of the base paired with the same kind of fiber. Our mug example is just a map of sets, its fibers even have different sizes, so it isn't a fiber bundle in the usual sense.

Here's one simple picture: pair a continuous interval $$U$$ with another interval $$F$$ to make a rectangle. Each vertical line is a copy of $$F$$, and projecting down sends that entire line to one point of $$U$$. We've highlighted only three fibers, but there's one over **every** point of the base.

Imagine sweeping a vertical pencil stroke all the way across the base. Each stroke is one fiber, and together they fill the rectangle. That's a lot of pencil strokes.

<figure>
  <img src="{{ '/images/fiber-bundle.svg' | relative_url }}" alt="A rectangle represents a base interval U paired with a fiber interval F. Three vertical segments are highlighted, and each projects to a corresponding point on the base interval below.">
  <figcaption>A simple product bundle: each highlighted fiber sits over one point of the base.</figcaption>
</figure>

This rectangle is itself a product bundle. More generally, a fiber bundle looks like a product in small patches, even if it can't be described as one product globally. Fibers can be discrete rather than intervals, too; in a topological fiber bundle, the projection is still a continuous map.

## Naming the outputs

We can also read the same map the other way around: use mug names as labels for jobs. `"striped"` names tea, and so does `"plain"`. Our labeling can repeat an output and can leave another output unnamed.

This is a way of *looking at* the map, not an inverse function from jobs back to mugs. Tea has two possible mug names, and pencils has none. If we want a reverse function, we need more than a hopeful glance at the table.

As you read Session 6, try switching viewpoints without changing any arrows. Sorting pays attention to groups of inputs; naming pays attention to which outputs the inputs pick out.
