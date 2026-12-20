---
layout: post
title: 'Session 7: Coordinates Are a Choice'
date: 2026-12-20 08:24:08 -0500
intro: A reversible naming scheme gives each object a coordinate, but other schemes may work too.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/coordinates/
---

**Read alongside:** Session 7, printed pages 86–90, of the second edition of *Conceptual Mathematics*.

A naming scheme can give the same name to different objects or leave some possible names unused. An isomorphism avoids both: it pairs each object with exactly one name and each name with exactly one object.

Suppose we want numbers for three desks:

```ts
type NumberedSeat = 1 | 2 | 3;
type Desk = "window" | "door" | "corner";

const deskFor: Record<NumberedSeat, Desk> = {
  1: "window",
  2: "door",
  3: "corner",
};
const numberFor: Record<Desk, NumberedSeat> = {
  window: 1,
  door: 2,
  corner: 3,
};
```

Read each table as a function. Looking up a number and then looking up the resulting desk gives us the original number. Going from a desk to its number and back gives us the original desk.

The two `Record` types make sure the keys and values have the advertised shapes, but they don't prove the tables are inverses. We can check this finite example entry by entry. A type checker is a good colleague; it has not volunteered to rearrange the furniture.

## Which number is the desk?

There's nothing inevitable about calling the window desk number 1. We could swap the names of two desks and make a different, equally reversible scheme.

That's the useful distinction: a coordinate is a name chosen *within a scheme*. Changing the scheme changes the name, not the desk. In the book's geometric examples, choices such as origin, direction, and scale play a similar role.

An isomorphism lets us transport questions between two objects using the chosen maps. But the maps matter, and an isomorphism in a category must have an inverse among that category's arrows, not merely a conversion that looks plausible in TypeScript.
