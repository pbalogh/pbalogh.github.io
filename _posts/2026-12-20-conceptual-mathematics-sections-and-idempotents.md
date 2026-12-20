---
layout: post
title: 'Sessions 8 and 9: Choices That Settle Down'
date: 2026-12-20 08:24:09 -0500
intro: Count possible sections, then see what happens when a round trip is repeated.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/sections-and-idempotents/
---

**Read alongside:** Sessions 8 and 9, printed pages 91–107, of the second edition of *Conceptual Mathematics*.

In Session 8, drawing a map makes its possible sections easier to see. Let's try our own tiny example.

Suppose `classify` sends two red tickets to `"red"` and two blue tickets to `"blue"`. A section must pick a ticket for each color so that `classify` gives that color back.

```ts
type Ticket = "red-1" | "red-2" | "blue-1" | "blue-2";
type Color = "red" | "blue";

const classify = (ticket: Ticket): Color =>
  ticket === "red-1" || ticket === "red-2" ? "red" : "blue";

const choose = (color: Color): Ticket =>
  color === "red" ? "red-1" : "blue-1";
```

`classify(choose(color))` returns `color` for both choices. We have two tickets to choose from for red and two for blue, so there are $$2\times2=4$$ sections. If a color had no ticket, there would be no section: you can't choose a representative from an empty group, no matter how persuasive your meeting invitation.

## Repeat until nothing changes

An **idempotent** map is a map $$e:B\to B$$ with $$e\circ e=e$$. In TypeScript terms, applying the corresponding function twice gives the same result as applying it once, for every input in the mathematical model.

```ts
type Shade = "red" | "blue" | "green";
const normalize = (shade: Shade): Shade =>
  shade === "green" ? "red" : shade;
```

After one call, `"green"` has become `"red"`; `"red"` and `"blue"` stay put. Another call changes nothing, so `normalize(normalize(shade))` agrees with `normalize(shade)` for all three shades. Idempotent doesn't mean “does nothing,” it means “doing it again has no further effect.”

Why does this follow a discussion of sections and retractions? If $$s:A\to B$$ and $$r:B\to A$$ satisfy $$r\circ s=1_A$$, then $$e=s\circ r:B\to B$$ is idempotent:

$$e\circ e=s\circ(r\circ s)\circ r=s\circ1_A\circ r=e.$$

For the shades, take $$A=\{\text{red},\text{blue}\}$$ and $$B=\{\text{red},\text{blue},\text{green}\}$$. Let $$r$$ turn green into red and leave the others alone, and let $$s$$ include the two smaller-set colors in $$B$$. Their composite $$s\circ r$$ is our `normalize` map.

The TypeScript code helps us check the example. The equation explains the pattern in any category where those two arrows satisfy the round trip.
