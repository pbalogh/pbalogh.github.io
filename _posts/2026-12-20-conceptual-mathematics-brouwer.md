---
layout: post
title: "Session 10: Fixed Points and a Remarkable Boundary"
date: 2026-12-20 08:24:10 -0500
intro: A continuous map can be forced to leave something exactly where it found it.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/brouwer/
---

**Read alongside:** Session 10, printed pages 120–131, of the second edition of *Conceptual Mathematics*.

Stir a cup of coffee, and some point of the liquid must end up exactly where it started. That's the intuition behind a famous theorem, but only under a mathematical model: the motion must give a continuous map from a closed disk to itself. Actual coffee has three dimensions, splashes, evaporates, and has not read the assumptions.

A **fixed point** of a map $$f:X\to X$$ is a point $$x$$ with $$f(x)=x$$. In humanspeak, it's an input where the function agrees with the identity function: both return that same input. The two functions don't have to agree everywhere.

In TypeScript, a finite model might look like this:

```ts
type Mode = "waiting" | "running" | "finished";
const settle = (mode: Mode): Mode =>
  mode === "running" ? "finished" : mode;
```

`"waiting"` and `"finished"` are fixed points: `settle` leaves each one unchanged. But `"running"` isn't, because `settle("running")` returns `"finished"`. We can check this particular finite set by enumeration. Brouwer's fixed-point theorem says something much stronger: every continuous map from a closed disk to itself has a fixed point. It also applies to closed balls in higher dimensions. Neither an arbitrary TypeScript function nor an arbitrary space qualifies.

## What does the boundary have to do with it?

A **retraction** of a disk onto its boundary would be a continuous map from the whole disk to the boundary that leaves every boundary point fixed. Brouwer's no-retraction theorem says there is no such map. Notice the two requirements: landing on the boundary *and* fixing every point already there.

It's not forbidden to map the disk to the rim. For example, sending everything to the north edge is continuous and lands on the rim, but it moves the other rim points. What we can't have is a map that lands on the rim, is continuous, **and** leaves the whole rim fixed.

Losing information isn't enough, by itself, to rule out a retraction. For example, sending every point of the interval $$[0,1]$$ to $$0$$ is a continuous retraction onto the one-point set $$\{0\}$$: it leaves that point fixed, even though many inputs share its output. The disk and its entire rim pose a more particular geometric problem.

Why would a map with no fixed point be a problem? Let's **pretend**, for the sake of contradiction, that we have a continuous map $$f$$ that sends the disk into itself and moves every point. We'll use it to cook up a *different* map, $$r$$, from the disk to its boundary.

Pick a point $$x$$ in the disk. Its destination under $$f$$ is another point, $$f(x)$$. Because we're pretending $$f$$ has no fixed points, those two points are different. Now:

1. Stand at $$x$$ and face directly **away from** $$f(x)$$.
2. Travel in a straight line until you reach the rim of the disk.
3. Call that rim point $$r(x)$$. If $$x$$ is already on the rim, you're there already, so $$r(x)=x$$.

<figure>
  <img src="{{ '/images/brouwer-rays.svg' | relative_url }}" alt="Two disks show the construction. In the first, a dashed line runs from f(x) to an interior point x, and an arrow continues from x to r(x) on the rim. In the second, x is already on the rim, so r(x) is the same point x.">
  <figcaption>Each picture shows one input and its destination under the proposed map, not a whole fixed-point-free map.</figcaption>
</figure>

The dashed line helps you find the direction. You're not walking from $$x$$ *toward* its destination $$f(x)$$, you're walking the other way, from $$f(x)$$ through $$x$$ and onward. If $$x$$ is inside the disk, that direction reaches the rim at exactly one point. If $$x$$ is on the rim, the construction returns $$x$$ itself.

Repeat this for every input $$x$$ and you've described a new function: `r(x)` returns the rim point found by this procedure. Since $$f(x)$$ is never $$x$$ under our assumption, there's always a direction to follow.

Why would $$r$$ be continuous? The intuition is that as $$x$$ moves a little, $$f(x)$$ moves a little too, because $$f$$ is continuous. The direction from $$f(x)$$ through $$x$$, and the place where it meets the rim, change continuously as well, as long as the two points never coincide. That's a geometric fact that needs a proof, the picture alone doesn't establish it. But the nonzero gap is doing important work: it gives the direction a meaning at every point.

So, under our assumption, $$r$$ would be a continuous map from the disk to its boundary that leaves every boundary point fixed. That's precisely the forbidden retraction. If someone claims this recipe works everywhere for a continuous $$f$$ from the disk to itself, we know something in their claim must be wrong: the retraction it promises is impossible.

The recipe itself isn't faulty wherever $$x$$ and $$f(x)$$ are distinct. The problem is the assumption that they are distinct *everywhere*. We haven't actually built the forbidden retraction, we've shown that a fixed-point-free $$f$$ would let us build one.

Here's the escape hatch: if $$f(x)=x$$, our recipe breaks at that point. You can't face away from $$f(x)$$ when it's exactly where you're standing, there is no direction to follow. You could still *choose* a rim point, but our recipe doesn't tell you which one, and an arbitrary choice doesn't necessarily give a continuous map.

For example, suppose $$f$$ sends every point to the center of the disk. Away from the center, our recipe sends points straight outward to the rim. At the center itself, $$f(x)=x$$, so the recipe has no direction. If we choose the north edge as its result there, points approaching the center from the south still get sent to the south edge. The resulting map wouldn't be continuous at the center.

We already know the forbidden retraction can't exist. So, for a continuous $$f$$ from the disk to itself, our recipe **must break somewhere**. We're not choosing where to break it to avoid a contradiction; the impossibility of the retraction tells us there must be a point where $$f(x)=x$$. That's the fixed point.

This shows how no retraction implies the fixed-point theorem. In the other direction, a retraction could be followed by the antipodal map, which sends each boundary point to the point opposite it. That composite would have no fixed point, contradicting Brouwer's theorem. The two results are closely related, not two names for the same statement.

This explains the connection, but it doesn't prove the no-retraction theorem. The book develops the deeper argument. The useful habit here is to watch how a supposed counterexample is turned into a map with an impossible property.
