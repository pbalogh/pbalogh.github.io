---
layout: post
title: 'p-adic Numbers, Part 2: Digits, Clocks, and Branches'
date: 2026-12-30 08:50:01 -0500
intro: How the right-hand digits of a binary number record a path through a tree.
book: p-adic-numbers
series: p-adic Numbers Getting Started
permalink: /p-adic-numbers/part-2/
---

Last time, we gave numbers a new way to be close. One and seventeen were close because their difference, 16, could be divided by 2 four times.

That works. But it leaves a reasonable question: **why should dividing a difference by 2 tell us anything interesting?**

Let's answer it with clocks, then with digits, then with a tree. Three outfits, same idea.

## Clocks That Get Better at Telling Numbers Apart

Imagine a clock with 8 positions, numbered 0 through 7. To put a whole number on it, divide by 8 and keep the remainder. For example, 17 leaves remainder 1, so it lands at position 1.

One and seventeen land together on clocks of size 2, 4, 8, and 16. But on a clock of size 32, they land at different positions:

| Clock size | Position of 1 | Position of 17 | Same? |
|---|---:|---:|---|
| 2 | 1 | 1 | Yes |
| 4 | 1 | 1 | Yes |
| 8 | 1 | 1 | Yes |
| 16 | 1 | 1 | Yes |
| 32 | 1 | 17 | No |

Think of each larger clock as a more detailed inspection. The first four can't tell our numbers apart. The fifth can.

By comparison, 1 and 9 agree on the clocks of size 2, 4, and 8, but the clock of size 16 separates them. So 1 and 17 stay indistinguishable for one level longer.

That's what our 2-adic distance rewards: **more levels of agreement mean a smaller distance**.

This is the same as counting factors of 2. Two numbers land at the same place on a clock of size 16 exactly when their difference is divisible by 16. And 16 is four factors of 2 multiplied together:

$$16=2\cdot2\cdot2\cdot2=2^4.$$

The difference between 17 and 1 is 16. It's divisible by $$2^4$$, but not by $$2^5=32$$. So their 2-adic distance is $$1/2^4=1/16$$.

## Now Let's Use Binary

Binary is just a way to write numbers using powers of 2. Instead of columns for ones, tens, hundreds, and so on, we have columns for ones, twos, fours, eights, and so on. Each column gets a 0 or a 1.

Let's write our three numbers with enough leading zeroes to line them up:

| Number | 16s | 8s | 4s | 2s | 1s |
|---|---:|---:|---:|---:|---:|
| 1 | 0 | 0 | 0 | 0 | 1 |
| 9 | 0 | 1 | 0 | 0 | 1 |
| 17 | 1 | 0 | 0 | 0 | 1 |

For example, the last row says 17 is one 16, no 8s, no 4s, no 2s, and one 1. Yes, 16 + 1 = 17.

Now compare the digits **from the right**, starting with the ones column.

- One and nine share their first three digits from the right: `001`. They differ at the 8s column.
- One and seventeen share their first four digits from the right: `0001`. They differ at the 16s column.

So the digits tell us the same story as the clocks! One and seventeen match for longer.

Why start at the right? The remainder on division by 2 depends on the ones digit. The remainder on division by 4 depends on the ones and twos digits. For division by 8, we need the ones, twos, and fours digits. Each larger clock asks for one more digit, working toward the left.

The leading zeroes are just there to help us compare. They don't change the numbers.

## Digits as Directions

Let's make a tree. At the first branch, choose the remainder on the 2-position clock. At the second, choose the next binary digit, which determines the remainder on the 4-position clock. Keep going.

```text
start
└── ones digit 1
    └── twos digit 0
        └── fours digit 0
            ├── eights digit 1:  9, ...
            └── eights digit 0:  1, 17, ...
                ├── sixteens digit 0:  1, ...
                └── sixteens digit 1:  17, ...
```

<figure>
  <img src="{{ '/images/p-adic-binary-branching.svg' | relative_url }}" alt="A partial binary digit tree. The paths for 1, 9, and 17 share ones digit 1, twos digit 0, and fours digit 0. At the eights digit, 9 takes branch 1, while 1 and 17 take branch 0. At the sixteens digit, 1 takes branch 0 and 17 takes branch 1.">
  <figcaption>The same partial tree as a picture. Each label is the next digit we inspect, and the paths keep going beyond the examples shown.</figcaption>
</figure>

We've left out the branches our examples don't use. The labels aren't the only numbers on those branches, either. For instance, 33 follows 1 through the 16s digit and splits off later.

The path for each number reads its binary digits **right to left**. As we travel down the tree, we find out more low-order digits, the ones attached to smaller powers of 2.

This is a little different from comparing ordinary written words. With words, we usually compare the left-hand beginnings. Here the shared “beginning” of the path is at the **right-hand end** of the usual binary notation.

> **A familiar tree: Huffman codes**
>
> If you've met Huffman coding, the branching picture may feel like an old friend. A Huffman code also follows 0-or-1 choices from the root of a tree. You stop at a leaf to read a symbol, and the codes are arranged so that no complete code is the beginning of another. Common symbols can get shorter paths, saving bits on average.
>
> Our tree has a different job. Its branches reveal a number's binary digits starting at the **right-hand end**, and its paths keep going as we ask for more digits. A longer shared path tells us about 2-adic closeness, not how common a symbol is. Same friendly tree shape, different question.

## How Far Apart Are the Branches?

For two different whole numbers, count how many binary digits they share from the right before the first difference. Call that count $$k$$. Their 2-adic distance is:

$$\frac{1}{2^k}.$$

For 1 and 9, the first three digits from the right match, so $$k=3$$ and the distance is $$1/8$$. For 1 and 17, four match, so the distance is $$1/16$$.

If their very first digits differ, then $$k=0$$, and the distance is $$1/2^0=1$$. If we're comparing a number with itself, the distance is 0.

Why does this count agree with our old rule? Sharing the first $$k$$ binary digits means the two numbers have the same remainder on the $$2^k$$ clock. Their difference must therefore be divisible by $$2^k$$.

For example, 1 and 9 share three digits from the right, `001`. Those digits describe their shared remainder of 1 on the $$2^3=8$$ clock. Nine is one full trip around that clock beyond 1, so their difference is $$9-1=8$$, divisible by 8.

Their next binary digits differ, though: in the 8s column, 1 has a 0 and 9 has a 1. So they land at different positions on the next clock, the 16-position clock. Their difference, 8, isn't divisible by 16.

In general, if the numbers differ at the next digit, their difference isn't divisible by $$2^{k+1}$$. So there are exactly $$k$$ factors of 2 in the difference.

No new kind of distance snuck in while we weren't looking. The clock, the digits, and the factors are three ways to see the same one.

## What About Other Primes?

For 3-adic distance, we use powers of 3 instead: clocks of size 3, 9, 27, and so on. Base 3 uses the digits 0, 1, and 2, so each remainder group splits into **three** groups at the next level.

For example, 2 and 11 differ by 9, or $$3^2$$. They agree on clocks of size 3 and 9, then split on the clock of size 27. Their 3-adic distance is $$1/9$$.

Different prime, different ruler, different tree of remainder groups. We haven't shown how to compare two whole trees, but now we can see why a single p-adic number can be thought of as following a path through one.

Next, we'll ask what happens when that path never stops. That's where an infinite string of binary digits can describe a perfectly good number, and where “getting closer” starts to do some surprising work.
