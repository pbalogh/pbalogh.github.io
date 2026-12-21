---
layout: post
title: "Groups: Moves You Can Undo"
date: 2026-12-21 09:00:01 -0500
intro: In a group, combining two elements gives another element of the group, and every element has an inverse.
book: abstract-algebra
series: Abstract Algebra Groups
permalink: /abstract-algebra/groups/
---

**Read alongside:** [Chapter 3, Groups](https://math.libretexts.org/Bookshelves/Abstract_and_Geometric_Algebra/Abstract_Algebra%3A_Theory_and_Applications_%28Judson%29/03%3A_Groups), of *Abstract Algebra: Theory and Applications*.

You've met a **monoid** in our *Conceptual Mathematics* notes: a set with one chosen way to combine two elements, an identity, and an associative combination rule. A **group** adds one more requirement: every element has an inverse.

Let's make that less like a vocabulary ambush. Suppose the only moves available for a light switch are `"stay"` and `"flip"`. We can combine two moves by doing the first, then the second.

Here, the **elements** are the moves themselves. `"stay"` is the identity: doing nothing before or after a move leaves that move's overall effect unchanged.

An **inverse** is a move that undoes another move, so that together they have the same effect as the identity. If the switch starts off, two flips take it on and then back off. The same works if it starts on, so `"flip"` is its own inverse. `"stay"` is its own inverse too: doing nothing twice still does nothing.

Here's one way to combine the moves in TypeScript:

```ts
type Move = "stay" | "flip";

const combine = (first: Move, second: Move): Move =>
  first === second ? "stay" : "flip";

combine("flip", "flip"); // "stay"
combine("stay", "flip"); // "flip"
```

The first example shows `"flip"` undoing itself. The second shows `"stay"` acting as the identity, it leaves `"flip"` unchanged. The function returns a description of the combined **move**, not the current state of the switch.

## The group checklist

- **Closure:** Combining two moves gives another move in our set. Every pair of `"stay"` and `"flip"` produces one of those two options.
- **Associativity:** For three moves in their original order, grouping the first two or the last two gives the same result. This isn't permission to rearrange them.
- **Identity:** `"stay"` changes nothing when combined with either move, on either side.
- **Inverses:** Each move has an undo button. `"stay"` undoes itself, and `"flip"` also undoes itself.

These four claims are about the rule's behavior. TypeScript checks that `combine` accepts and returns a `Move`; it doesn't prove the group laws. For this tiny example, we can check every possible pair and triple.

## Not everything can be undone

The natural numbers including zero form a monoid under addition, but not a group: `0` is the identity, yet there is no natural number you can add to `3` to get back to `0`. The integers *do* form a group under addition because negative integers supply the missing inverses.

The set and the operation belong together. “The integers form a group” is incomplete until we say what operation we're using. Integer addition works; integer multiplication does not give every integer an inverse *within the integers*.

Our switch group also happens to be **commutative**, doing these moves in the opposite order doesn't change the result. Groups do not have to be commutative. We'll meet rearrangements where order matters.
