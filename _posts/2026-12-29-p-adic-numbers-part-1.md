---
layout: post
title: 'p-adic Numbers, Part 1: A Different Kind of Close'
date: 2026-12-29 15:35:00 -0500
intro: What if numbers were close because they agreed on more and more remainders?
book: p-adic-numbers
series: p-adic Numbers Getting Started
permalink: /p-adic-numbers/part-1/
---

These are notes for working through Fernando Q. Gouvêa's *p-adic Numbers: An Introduction*, third edition. The book brings together number theory, algebra, and analysis. We're going to take our time with the ingredients, starting with a very strange idea of distance.

We're also curious about trees. There's a connection between p-adic closeness and paths that share branches, and we'll get a first look at it here. That's an extra motivation for our notes, not a promise that p-adic numbers automatically compare whole trees.

## Close According to Whom?

On the ordinary number line, 9 is closer to 1 than 17 is. Nine is eight steps away from one, while seventeen is sixteen steps away.

No surprises there.

But suppose we aren't asking how many steps apart two numbers are. Suppose we're asking a different question:

**How many times can we divide their difference by 2 before we run out of whole-number divisions?**

We'll call numbers *closer* when their difference can be divided by 2 more times. That sounds like a bizarre thing to call distance. It is! But it's a precise rule, and it turns out to be useful.

Let's try it.

- The difference between 9 and 1 is 8. We can divide 8 by 2 three times: 8 → 4 → 2 → 1.
- The difference between 17 and 1 is 16. We can divide 16 by 2 four times: 16 → 8 → 4 → 2 → 1.

So by this new rule, **17 is closer to 1 than 9 is**. The ordinary number line and our new rule haven't disagreed about the arithmetic. They're answering different questions.

## Give the New Distance a Number

We'd like more than “closer” or “farther.” Let's give each pair a distance.

For two *different whole numbers*, count the factors of 2 in their difference. Start at 1 and halve it once for each factor. If the numbers are the same, their distance is 0.

| Pair | Difference | Factors of 2 | New distance |
|---|---:|---:|---:|
| 1 and 2 | 1 | 0 | 1 |
| 1 and 3 | 2 | 1 | 1/2 |
| 1 and 9 | 8 | 3 | 1/8 |
| 1 and 17 | 16 | 4 | 1/16 |
| 1 and 1 | 0 | not counted | 0 |

More factors of 2 mean a smaller distance. Order doesn't matter, either: 1 and 9 have the same distance as 9 and 1. We can take the positive difference when we're counting factors.

This is called the **2-adic distance**. The “2” tells us which number we're repeatedly dividing by. More generally, p-adic numbers use a prime number $$p$$, such as 2, 3, or 5. A prime is a whole number greater than 1 whose only positive whole-number divisors are 1 and itself.

We're starting with whole numbers because they're friendly. P-adic distance extends to fractions too, and the full p-adic number system includes more than fractions. We haven't constructed that system yet, so let's not pretend we have!

## Same Remainder, Same Neighborhood

There's another way to spot those factors of 2. Let's ask what remainder we get after dividing by 2, then by 4, then by 8, and so on.

Two whole numbers have the same remainder when divided by a number exactly when their difference is divisible by that number. For example, 1, 9, and 17 all leave remainder 1 when divided by 8. Their differences are divisible by 8.

| Number | Remainder on division by 2 | by 4 | by 8 | by 16 |
|---|---:|---:|---:|---:|
| 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 1 | 1 | 9 |
| 17 | 1 | 1 | 1 | 1 |

All three agree through division by 8. But at 16, 9 lands in a different remainder group. One and seventeen still agree.

That's another way to see why 1 and 17 are closer in our 2-adic distance: their remainders agree for longer as we keep doubling the divisor.

## Wait, That Sounds Like a Tree

Yes! Start with all whole numbers. At each step, sort them by their remainder for the next power of 2. Each group splits into two smaller groups. Here's the part of the tree containing our three numbers:

```text
all whole numbers
└── remainder 1 mod 2:  1, 9, 17, ...
    └── remainder 1 mod 4:  1, 9, 17, ...
        └── remainder 1 mod 8:  1, 9, 17, ...
            ├── remainder 1 mod 16:  1, 17, ...
            └── remainder 9 mod 16:  9, ...
```

“Mod 8” is short for “when divided by 8.” Each line above shows **one part** of the full tree. We've omitted the other branches, not declared them empty.

The paths for 1 and 17 stay together through one more split than the paths for 1 and 9. That shared history is the picture behind our distance: the longer two distinct numbers stay in the same remainder groups, the closer they are.

In fact, for distinct whole numbers, if they agree through remainder groups up to $$2^k$$ but split at $$2^{k+1}$$, their 2-adic distance is $$1/2^k$$. If they split immediately at the first division by 2, then $$k=0$$ and their distance is 1.

This compares **numbers, or paths in one particular hierarchy**. Comparing two entire trees is a separate problem: we'd have to say what counts as a meaningful difference between the trees. The shared-branch idea may help, but it doesn't choose that comparison for us.

## A Surprisingly Strong Triangle

Ordinary distance has a triangle rule: going directly from one point to another can't be longer than taking a detour through a third.

Our new distance has a stronger version. Among any three numbers, the distance between two of them is no bigger than the **larger** of the other two distances. This is called the **ultrametric inequality**. Let's see a concrete example before worrying about the name.

For 1, 9, and 17:

- 1 to 9: difference 8, distance 1/8.
- 9 to 17: difference 8, distance 1/8.
- 1 to 17: difference 16, distance 1/16.

The two larger distances are equal! Think back to the tree: 1 and 17 stay together after 9 has branched off. So from 9's point of view, they're equally distant, even though they're closer to each other.

Why does this work in general? If the difference from the first number to the second is divisible by $$2^k$$, and the difference from the second to the third is too, then their sum, the difference from the first to the third, is also divisible by $$2^k$$. So if both legs of a detour are within $$1/2^k$$, the direct distance is within that same bound. The direct route can't exceed the larger leg.

## A First Glimpse of an Infinite Trip

Here are some numbers, each one one less than the next power of 2:

$$1,\;3,\;7,\;15,\;31,\ldots$$

On the ordinary number line, they run off to the right. But compare each one with **minus one**:

| Number | Difference from -1 | 2-adic distance from -1 |
|---|---:|---:|
| 1 | 2 | 1/2 |
| 3 | 4 | 1/4 |
| 7 | 8 | 1/8 |
| 15 | 16 | 1/16 |
| 31 | 32 | 1/32 |

Their 2-adic distances from -1 get smaller and smaller. In fact, they approach zero. So this sequence approaches -1 **in the 2-adic sense**, even though it doesn't approach -1 on the ordinary number line.

Same numbers, different meaning of “approach.” We're not changing addition or declaring that 31 equals -1. We're changing how we measure distance.

To get the full 2-adic numbers, we first extend this distance to the rational numbers, the numbers we can write as fractions of integers. Then we enlarge that system so that every sequence whose terms eventually get arbitrarily close to one another has a limit. That process is called **completion**. There's more to justify there, including which sequences represent the same number. For now, the important thing is the invitation: start with a different ruler, and you can end up with a different number system.

Next we'll get more comfortable with remainders and base-2 digits, and see why a p-adic expansion grows in the opposite direction from the decimal expansions we usually write.
