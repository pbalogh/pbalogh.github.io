---
layout: post
title: 'p-adic Numbers, Part 4: Fractions on the Clocks'
date: 2026-12-30 08:50:03 -0500
intro: How a fraction can have a definite address on each power-of-two clock.
book: p-adic-numbers
series: p-adic Numbers Getting Started
permalink: /p-adic-numbers/part-4/
---

We've been putting whole numbers on clocks. But Part 1 promised that 2-adic distance works for fractions too. How can a fraction have a position on a clock whose positions are whole numbers?

Let's start with $$1/3$$. We aren't going to cut the clock into thirds. Instead, we'll ask an arithmetic question:

**What number on this clock behaves like one third?**

If it's really going to play the role of one third, multiplying it by 3 had better land us at 1.

## One Clock at a Time

On a 2-position clock, 1 works: $$3\cdot1=3$$, and 3 lands at 1.

On a 4-position clock, 3 works: $$3\cdot3=9$$, and 9 lands at 1.

On an 8-position clock, 3 still works: 9 leaves remainder 1 on division by 8.

Here's a longer list:

| Clock size | A position for 1/3 | Check: multiply by 3 |
|---|---:|---|
| 2 | 1 | 3 leaves remainder 1 |
| 4 | 3 | 9 leaves remainder 1 |
| 8 | 3 | 9 leaves remainder 1 |
| 16 | 11 | 33 leaves remainder 1 |
| 32 | 11 | 33 leaves remainder 1 |

We're not saying $$1/3=11$$ as ordinary numbers. We're saying that on the 16- and 32-position clocks, 11 does the job we need from one third.

The technical name for this job is a **multiplicative inverse**: a number we can multiply by 3 to get 1 *on that clock*. Here we'll just call it the clock's answer for $$1/3$$.

## Do the Answers Fit Together?

They'd better! Otherwise they wouldn't describe one path through our tree.

The answer on the 32-position clock is 11. Put 11 on the smaller clocks:

- Dividing 11 by 16 leaves 11.
- Dividing 11 by 8 leaves 3.
- Dividing 11 by 4 leaves 3.
- Dividing 11 by 2 leaves 1.

Those are exactly the earlier answers. Each bigger clock gives us a more detailed address without contradicting the smaller ones.

Why can we find these answers? Three has no factor of 2 in common with any power of 2. In humanspeak, that means if we keep taking **steps of 3** around one of these clocks, we won't get stuck visiting only some of its positions. We'll eventually visit every position, including 1.

Try it on the 8-position clock. Start at 0 and keep adding 3, wrapping around whenever we reach 8:

$$0\rightarrow3\rightarrow6\rightarrow1\rightarrow4\rightarrow7\rightarrow2\rightarrow5\rightarrow0.$$

We've visited all eight positions before returning to the start. In particular, we reached 1 after **three** steps. That's why 3 is the answer for $$1/3$$ on this clock: three steps of size 3 give $$3\cdot3=9$$, which lands at 1.

The same visit-every-position idea works for any power-of-2 clock because 3 shares no factor greater than 1 with its size. So 3 has an inverse on each of those clocks. This is a general fact about modular arithmetic: a whole number has an inverse on a clock exactly when it shares no common factor greater than 1 with the clock size.

Compare steps of 2 on that same 8-position clock: 0, 2, 4, 6, then back to 0. We never reach 1. Both the step size 2 and the clock size 8 have a factor of 2, so the steps only visit the even positions.

## Read the Digits Off the Clocks

The clock answers tell us binary digits from right to left. At the 32-position clock, our answer is 11:

$$11=8+2+1=01011_2.$$

Those five digits record the answers on the clocks of sizes 2 through 32. For example, the rightmost three digits `011` make 3, our answer on the 8-position clock.

Let's go one clock further. On the 64-position clock, 43 works because $$3\cdot43=129$$, which leaves remainder 1. In six binary digits, 43 is `101011`.

The new answer kept our previous five digits on the right and added another digit on the left. We can continue looking for finer and finer answers. The resulting infinite 2-adic digit string represents $$1/3$$.

Surprise: $$1/3$$ is a **2-adic integer**. That term means it belongs to the part of the 2-adic number system described by paths of these nonnegative-power digits. It does *not* mean that $$1/3$$ is an ordinary integer.

## What If the Denominator Has a Factor of 2?

Try the same game with $$1/2$$. On the 2-position clock, we'd need a position that becomes 1 when doubled.

But doubling any whole number gives an even number. It always lands at 0 on that clock, never at 1. So 2 has no inverse on our 2-position clock, and we can't give $$1/2$$ an address in this particular tree of whole-number remainder groups.

That doesn't mean $$1/2$$ is forbidden as a 2-adic number! It means it's **not a 2-adic integer**. The full 2-adic system includes fractions like this as well; the integer tree is only part of the picture.

## Measuring Fractions

To extend our distance rule to a nonzero fraction, count factors of 2 in the numerator and subtract the count in the denominator. First reduce the fraction, then ignore the signs while counting.

For example, $$1/2$$ has zero factors of 2 on top and one on the bottom. Its count is $$0-1=-1$$. We turn that count into a distance from zero in the same way as before, using 2 raised to the negative of the count:

$$\text{distance from 0 to }1/2=2^{-(-1)}=2.$$

Yes, a distance can be bigger than 1! Our earlier distances stayed at or below 1 because we were comparing whole numbers.

For $$1/3$$, neither the numerator nor the denominator has a factor of 2. The count is zero, so its distance from zero is $$2^0=1$$. Its clock addresses are still meaningful, they just tell us about a different question than its distance from zero.

For two fractions, subtract them first and apply this rule to their difference. If the difference is zero, the distance is zero. The same rule agrees with our earlier whole-number distances.

So our map has grown: we have a tree of 2-adic integers, including some ordinary fractions such as $$1/3$$, inside a larger system that also contains $$1/2$$. There's plenty left to explain, but a fraction no longer needs to look out of place.
