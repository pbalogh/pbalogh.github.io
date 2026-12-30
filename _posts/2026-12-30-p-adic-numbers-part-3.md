---
layout: post
title: 'p-adic Numbers, Part 3: An Infinite String of Ones'
date: 2026-12-30 08:50:02 -0500
intro: Why 1 + 2 + 4 + 8 + ... approaches -1 in the 2-adic world.
book: p-adic-numbers
series: p-adic Numbers Getting Started
permalink: /p-adic-numbers/part-3/
---

Last time, we followed binary digits from right to left, one branch at a time. Now let's keep going.

What happens if every digit we encounter is 1?

Before we answer, let's be careful about the word “infinite.” We can't finish writing infinitely many digits. Instead, we'll look at a sequence of perfectly ordinary, finite numbers and ask what they get close to.

## One More One Each Time

Start with 1. Then turn on the 2s digit. Then the 4s digit. Keep adding the next power of 2:

| Step | Sum | Binary |
|---|---:|---|
| 1 | 1 | `1` |
| 2 | 1 + 2 = 3 | `11` |
| 3 | 1 + 2 + 4 = 7 | `111` |
| 4 | 1 + 2 + 4 + 8 = 15 | `1111` |
| 5 | 1 + 2 + 4 + 8 + 16 = 31 | `11111` |

Each step adds a 1 on the **left** of the digits we've already written. The digits on the right don't change.

On the ordinary number line, these numbers get bigger and bigger without settling down. But we're using a different ruler now.

## How Close Are They to Minus One?

Compare each sum with -1. Their difference is the next power of 2:

| Sum | Difference from -1 | 2-adic distance from -1 |
|---|---:|---:|
| 1 | 2 | 1/2 |
| 3 | 4 | 1/4 |
| 7 | 8 | 1/8 |
| 15 | 16 | 1/16 |
| 31 | 32 | 1/32 |

The differences are getting bigger in the ordinary sense, but they're also divisible by more and more factors of 2. So their **2-adic distances** from -1 get smaller and smaller.

After $$n$$ steps, the sum is $$2^n-1$$. Its difference from -1 is $$2^n$$, and its 2-adic distance from -1 is $$1/2^n$$. We can make that distance as small as we like by taking enough steps.

Let's connect that string of binary 1s to another way of writing the same thing. The binary number $$1111_2$$ has a 1 in the ones, twos, fours, and eights columns. So we can describe it as:

$$1111_2=1+2+4+8=15.$$

Add another 1 on the left and we've added the next column, 16: $$11111_2=1+2+4+8+16=31$$. Each longer string is another finite sum from our table.

With that approach, we can describe the *whole sequence* by writing $$1+2+4+8+\cdots$$. The dots mean we keep adding the next power of 2. And since those finite sums get closer and closer to -1 with our 2-adic ruler, we write:

$$1+2+4+8+\cdots=-1\qquad\text{in the 2-adic sense}.$$

This is not a claim that adding positive numbers in the usual real-number sense somehow gives a negative number. In the usual sense, the partial sums don't converge at all. The equals sign here describes their **2-adic limit**, the number they approach according to our new ruler.

## What the Clocks See

Let's check this without relying on the word “limit.”

On the 8-position clock, -1 lands at 7. Why? Start at 0 and move one step backwards. You land at 7. The number 7 itself also lands at 7.

And so do 15, 31, and every later sum in our list. Once we reach 7, each new addition is a multiple of 8, so it doesn't change our position on that clock.

On the 16-position clock, -1 lands at 15. Starting with 15, all the later sums land there too.

Every clock of size $$2^k$$ has its own “enough steps” point. After that, our sums and -1 agree on that clock forever. That's a concrete way to see the convergence.

## So Is Minus One All Ones?

In the 2-adic system, yes. We write:

$$-1=\ldots1111_2.$$

The subscript 2 says these are binary digits. The dots on the left mean the 1s continue through higher and higher powers of 2.

But let's unpack what that notation *means*. It doesn't mean we finished writing an infinite string, or that there's a leftmost digit hiding somewhere. It means the successive finite strings `1`, `11`, `111`, and so on approach -1 in the 2-adic distance.

At any fixed clock size, only finitely many right-hand digits matter. If we're asking about the 8-position clock, the last three digits are enough. And `111` is 7, which is exactly where -1 lands on that clock.

If you've seen fixed-width two's-complement integers in programming, this may look familiar: a row of all 1 bits represents -1 there too. The family resemblance is real, but a computer's fixed number of bits is one finite clock, not the entire infinite 2-adic number.

## An Infinite Carry, Without Magic

What happens if we add 1 to `...1111`?

In binary, 1 + 1 gives 0 and carries 1 to the next column. That meets another 1, so it gives 0 and carries again. The same thing happens at every column:

```text
  ...1111
+ ...0001
  -------
  ...0000
```

That picture is suggestive, but “the carry travels forever and finishes” would be a pretty suspicious explanation.

Here's the safer version. Start with a *finite* string of 1s. In binary, $$111_2+1=1000_2$$, which is ordinary $$7+1=8$$. There is still a 1 left over!

But try a longer string: $$1111_2+1=10000_2$$, or $$15+1=16$$. The remaining 1 has moved one column farther left. Keep going and it moves farther left still, into higher powers of 2. Those powers get closer and closer to zero in the **2-adic** sense.

Now choose any fixed number of right-hand columns to inspect. Once our starting string is long enough, its leftover 1 is to the left of all those columns, and the columns we're inspecting are all zero. This works no matter how many columns we choose.

So what did we just add? The infinite 2-adic string $$\ldots1111_2$$ **is** -1. Adding 1 to it really is adding 1 to -1. The result is **exactly zero**, not just approximately zero: every one of its digits is 0, and those digits determine the 2-adic number. There's no extra digit lurking beyond all the columns. We've found the familiar answer $$-1+1=0$$, written in a new way.

## Are All Infinite Paths Ordinary Integers?

No. The infinite string of 1s happens to represent the ordinary integer -1. Other infinite digit patterns needn't represent any ordinary integer.

For a path to describe a 2-adic integer, its choices must fit together: the remainder on a bigger clock has to agree with the remainder already chosen on each smaller clock. Following one branch at each split takes care of that. At this stage, we're using that as a picture; a careful construction of the number system takes more work.

And **2-adic integer** is a name for a class of 2-adic numbers, not a promise that the number is an ordinary whole number. We'll meet a fraction among them next.

The big shift is this: higher powers of 2 are enormous on the ordinary number line, but their 2-adic distances from zero get smaller. So adding another high-power digit can be a tiny adjustment in our new sense of distance.
