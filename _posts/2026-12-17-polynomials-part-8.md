---
layout: post
title: 'Polynomials, Part 8'
date: 2026-12-17 18:25:46 -0500
intro: Why only one sufficiently simple polynomial fits our points.
series: Polynomials
---

We've made a polynomial through our points. We've even made a computer evaluate it for us.

But here's an annoying question: is it the *only* polynomial that works?

That question has a surprisingly important little catch.

## Can Another Curve Hit the Same Points?

Our three points are:

- (2, 7)
- (5, 11)
- (6, 8)

Suppose we call the polynomial we made $$p(x)$$.

I can make a new function like this:

$$p(x) + (x - 2)(x - 5)(x - 6)$$

Does it still pass through our three points?

When x is 2, the extra thing has a zero in it, because 2 - 2 is zero. So we're adding zero to $$p(2)$$.

The same thing happens at 5 and 6. One of the factors is zero, so the extra thing disappears.

We have a different polynomial, but it gives us the same answers at all three points!

The new function isn't the same everywhere. For example, at x = 0, the extra piece is $$(-2)(-5)(-6)=-60$$. So there it gives an answer 60 less than $$p(0)$$, even though it agrees with $$p$$ at our three chosen inputs.

In fact, we can multiply that extra thing by 2, or 100, or any other number, and it will still disappear at our three inputs.

So if someone says, “There's only one polynomial through those three points,” the answer is: **not so fast**.

## There's a Limit

Our original three-point polynomial has degree at most 2. That means no power of x higher than 2 survives once we simplify it.

The “at most” part is important. A line counts too: its highest power is 1, which is no more than 2. A constant counts as well. We're setting a ceiling, not demanding an x-squared term.

The extra thing we just added has three x-containing factors. When we multiply them out, we get an x-cubed term. So our new polynomial has degree 3.

Here's the more careful claim:

> Given three points with different x values, exactly one polynomial of degree at most 2 passes through them.

We already know at least one exists. We built it! The interesting question now is why there can't be a *second* polynomial of degree at most 2 that does the same job.

## Pretend We Found Another One

Let's call our two candidates $$p(x)$$ and $$q(x)$$.

We're pretending both have degree at most 2, and both pass through our three points.

So at x = 2, both give us 7.

At x = 5, both give us 11.

At x = 6, both give us 8.

What happens if we subtract one candidate from the other?

$$r(x) = p(x) - q(x)$$

At x = 2, we get 7 - 7, or 0.

At x = 5, we get 11 - 11, or 0.

At x = 6, we get 8 - 8, or 0.

So our difference $$r(x)$$ has three different inputs that make it zero. These inputs are called **roots** of the polynomial.

And since neither $$p$$ nor $$q$$ had a power higher than 2, subtracting them can't create an x-cubed term. Our difference has degree at most 2, unless it's the zero polynomial, which we'll get to in a minute.

## A Quick Detour: What Is a Root?

Yes, a root is an **input that makes the polynomial return zero**.

Not the zero that comes out. The number we put *in* to get that zero.

Let's try a small polynomial:

$$(x - 2)(x + 3)$$

What happens if we put in 2?

$$(2 - 2)(2 + 3) = 0 * 5 = 0$$

So 2 is a root.

What if we put in -3?

$$(-3 - 2)(-3 + 3) = -5 * 0 = 0$$

So -3 is a root too.

We can see both zero-makers right there in the factors. One becomes zero at 2; the other becomes zero at -3. Since either one can make the whole product zero, both inputs are roots.

On a graph, a real root is an x value where the curve meets the x-axis. At that input, the output, the height of the curve, is zero.

“Meets” doesn't always mean “crosses,” though. The polynomial $$(x - 2)^2$$ is zero at 2, but its graph touches the axis there and turns back. The factor x - 2 appears twice, but 2 is still just **one distinct root**.

Can a polynomial have no real roots? Sure. $$x^2 + 1$$ is always at least 1 when x is real, so it never returns zero for a real input. If we allow complex inputs, it has roots there. Which roots we can talk about depends on what kinds of inputs we're allowing.

And can a polynomial have *every* real number as a root? Yes, the polynomial that's zero everywhere. That's the special case coming up in our proof.

Now, back to our difference $$r(x)$$, which is zero at three distinct inputs.

## Too Many Zeroes

Here's the useful fact: a **nonzero** polynomial of degree at most 2 can't have three different roots.

Why?

When a polynomial is zero at a number, you can factor out “x minus that number.” For example, if it is zero at 2, it has an x - 2 factor.

Why should that be true? Polynomial division gives us a quotient and a remainder. If we divide by $$x-2$$, the remainder is just a number, so we can write the original polynomial as $$(x-2) * (\text{quotient}) + \text{remainder}$$.

Now put in 2. The part with $$x-2$$ becomes zero, leaving only the remainder. If 2 is a root, the original polynomial gives zero there, so the remainder must be zero too. That leaves $$x-2$$ as a factor.

If it's also zero at a different number, say 5, it must have an x - 5 factor too. A third different root gives us a third factor.

And the second root belongs to the remaining quotient: at x = 5, the first factor, $$x-2$$, is 3, not zero. So for the whole product to be zero, the quotient must be zero there. We can repeat the argument for the next distinct root.

But a nonzero polynomial with those three factors has degree at least 3. It can't also have degree at most 2.

Our difference has three roots, and it can't have degree 3. So it can't be a *nonzero* polynomial.

That leaves the zero polynomial: the one that gives zero for every x.

And if $$p(x) - q(x)$$ is zero everywhere, then $$p$$ and $$q$$ are the same polynomial.

We didn't find two different candidates after all.

## The Exception That Matters

Why did I keep saying **nonzero**?

Because the zero polynomial is zero at every input. It has more than three roots, more than a million roots, more than any finite number of roots.

That's exactly the exception we needed! Our difference has lots of roots because it's zero everywhere.

## More Points

The same argument works with more than three points.

For n points with distinct inputs, our interpolation recipe constructs a polynomial of degree at most n - 1. If there were two such polynomials, their difference would have n distinct roots while having degree at most n - 1.

A nonzero polynomial of degree at most n - 1 can't have n distinct roots. So the difference must be zero, and the two candidates must actually be the same.

Notice the two halves of the argument:

1. **Existence:** our recipe makes a polynomial that works.
2. **Uniqueness:** no *other* polynomial within that degree limit can work.

Both halves matter. And so does that degree limit. Once we allow higher-degree polynomials, we can add extra factors that vanish at all our chosen points, just like we did at the beginning.

Next, let's use that “enough points pin down a polynomial” idea for something that sounds less like homework: sharing a secret.
