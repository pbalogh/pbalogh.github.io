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

`choose` is a section for `classify`; equivalently, `classify` is a retraction for `choose`. Start with a color, let `choose` pick a ticket, and `classify` brings you back to that color. In other words, `classify(choose(color))` returns `color`. It isn't a full inverse, because `classify` sends both red tickets to `"red"`.

```ts
type Ticket = "red-1" | "red-2" | "blue-1" | "blue-2";
type Color = "red" | "blue";

const classify = (ticket: Ticket): Color =>
  ticket === "red-1" || ticket === "red-2" ? "red" : "blue";

const choose = (color: Color): Ticket =>
  color === "red" ? "red-1" : "blue-1";
```

<figure>
  <img src="{{ '/images/section-one-way-undo.svg' | relative_url }}" alt="Starting with red, choose returns red-1 and classify returns red. Starting with blue, choose returns blue-1 and classify returns blue. Red-2 also classifies as red, so choose cannot recover every original ticket.">
  <figcaption><code>choose</code> picks a ticket; <code>classify</code> takes that chosen ticket back to its color. It doesn't recover every original ticket.</figcaption>
</figure>

```ts
classify(choose("red")); // "red"
classify(choose("blue")); // "blue"
choose(classify("red-2")); // "red-1", not "red-2"
```

The first two lines show the promised undo: start with a color and get it back. The last line shows why this isn't a full inverse. We have two tickets to choose from for red and two for blue, so there are $$2\times2=4$$ sections. If a color had no ticket, there would be no section: you can't choose a representative from an empty group, no matter how persuasive your meeting invitation.

Let's list the four complete choice functions. Each one is a function from a color to a ticket:

```ts
type Section = (color: Color) => Ticket;

const sections: Section[] = [
  color => color === "red" ? "red-1" : "blue-1",
  color => color === "red" ? "red-1" : "blue-2",
  color => color === "red" ? "red-2" : "blue-1",
  color => color === "red" ? "red-2" : "blue-2",
];

const colors: Color[] = ["red", "blue"];
const isSection = (section: Section): boolean =>
  colors.every(color => classify(section(color)) === color);

sections.map(isSection); // [true, true, true, true]
```

Each row passes the round-trip check, and the list shows all four combinations: two choices for red times two choices for blue.

## Repeat until nothing changes

An **idempotent** map is a map $$e:B\to B$$ with $$e\circ e=e$$. In TypeScript terms, applying the corresponding function twice gives the same result as applying it once, for every input in the mathematical model.

```ts
type Shade = "red" | "blue" | "green";
const normalize = (shade: Shade): Shade =>
  shade === "green" ? "red" : shade;
```

After one call, `"green"` has become `"red"`; `"red"` and `"blue"` stay put. Another call changes nothing, so `normalize(normalize(shade))` agrees with `normalize(shade)` for all three shades. Idempotent doesn't mean “does nothing,” it means “doing it again has no further effect.”

Think of each call to `normalize` as one transition in a DFA-style state diagram:

<figure>
  <img src="{{ '/images/idempotent-shade-state-diagram.svg' | relative_url }}" alt="Each arrow is one normalize call. Green moves to red, while red and blue loop back to themselves. The path green, red, red shows that a second call makes no further change.">
  <figcaption>Green changes once, then stays red. Red and blue are already settled, so each call leaves them alone.</figcaption>
</figure>

Why does this follow a discussion of sections and retractions? If $$s:A\to B$$ and $$r:B\to A$$ satisfy $$r\circ s=1_A$$, then $$e=s\circ r:B\to B$$ is idempotent:

$$e\circ e=s\circ(r\circ s)\circ r=s\circ1_A\circ r=e.$$

For the shades, take $$A=\{\text{red},\text{blue}\}$$ and $$B=\{\text{red},\text{blue},\text{green}\}$$. Let $$r$$ turn green into red and leave the others alone, and let $$s$$ include the two smaller-set colors in $$B$$. Their composite $$s\circ r$$ is our `normalize` map.

<figure>
  <img src="{{ '/images/idempotent-section-retraction-diagram.svg' | relative_url }}" alt="Three columns show B, then A, then B again. The map r sends green to red and leaves red and blue fixed. The map s includes red and blue back into B, while the green state in the final B is not reached.">
  <figcaption>Apply r first, then s. Green lands on red, and red and blue stay fixed. The composite is exactly <code>normalize</code>.</figcaption>
</figure>

The TypeScript code helps us check the example. The equation explains the pattern in any category where those two arrows satisfy the round trip.
