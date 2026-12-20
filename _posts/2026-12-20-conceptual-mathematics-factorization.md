---
layout: post
title: 'Article II and Session 5: The Missing Step'
date: 2026-12-20 08:24:05 -0500
intro: A composite can tell us what an unknown step must accomplish.
book: conceptual-mathematics
series: Conceptual Mathematics Part II
permalink: /conceptual-mathematics/missing-step/
---

**Read alongside:** Article II, section 2, and Session 5, printed pages 45–49 and 68–80, of the second edition of *Conceptual Mathematics*.

Here's a programming puzzle: we know what a whole pipeline should do, and we know one of its steps. Can we fill in the missing step?

The book considers two versions. Both start with $$h=g\circ f$$, or, in call-shaped notation, `h(x) = g(f(x))`. What changes is which function we are trying to find.

## Can the middle result determine the answer?

In a **determination problem**, we know $$f:A\to B$$ and $$h:A\to C$$, and ask whether a map $$g:B\to C$$ can make $$h=g\circ f$$.

Imagine that `f` sorts items into `"warm"` and `"cool"`. If two items both become `"warm"`, then `g` sees the same input for both. It must give them the same output. So if `h` needs different answers for those two items, no such `g` can work.

```ts
type Item = "a" | "b" | "c";
type Group = "warm" | "cool";

const group = (item: Item): Group =>
  item === "c" ? "cool" : "warm";

const desired = (item: Item): string =>
  item === "c" ? "rest" : "ready";

const describeGroup = (value: Group): string =>
  value === "warm" ? "ready" : "rest";
```

Here `describeGroup(group(item))` agrees with `desired(item)` for all three items. But if `desired("a")` were `"ready"` and `desired("b")` were `"rest"`, the proposed middle step couldn't tell them apart. Once the labels are off the jars, guessing which jam was which gets harder.

For maps of sets, agreement on inputs that $$f$$ sends to the same place is necessary. A solution also needs an output in $$C$$ for any unused element of $$B$$. Such unused inputs can leave room for multiple solutions.

## Can we choose a way through?

In a **choice problem**, we know $$g:B\to C$$ and $$h:A\to C$$, and look for $$f:A\to B$$. For each input in $$A$$, we need to choose an intermediate value in $$B$$ that `g` sends to the desired result.

For example, if both `"morning"` and `"evening"` tickets map to `"weekday"`, either ticket can be a choice when `h` asks for `"weekday"`. But if `h` asks for a category that no ticket maps to, there is no solution.

On finite sets, checking those choices tells us whether a solution exists. Notice that a correct choice needn't be unique, sometimes the missing step has options.
