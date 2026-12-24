---
layout: post
title: 'Polynomials, Part 5'
date: 2026-12-17 14:53:00 -0500
intro: Turning the interpolation pattern into a set of instructions.
series: Polynomials
---

Last time, we made a polynomial that passed through three points.

We didn't do it by staring at the points until a polynomial popped into our heads. We made three smaller pieces, each with a very specific job, and then added those pieces together.

That worked. But what if we want *four* points? Or ten? Or a hundred?

I'm not volunteering to do all that arithmetic by hand. Luckily, we don't have to. We just need to get clear about the instructions we're following.

## What Was Each Piece Doing?

Let's bring back our three points:

- Give the function 2, get 7.
- Give it 5, get 11.
- Give it 6, get 8.

Our first piece was in charge of the point (2, 7).

Its job was to give us 7 when x was 2, and to stay out of the way when x was 5 or 6.

We built it like this:

$$7 * \frac{(x - 5)(x - 6)}{(2 - 5)(2 - 6)}$$

The 7 on the outside is the answer we want.

The x - 5 and x - 6 on top are there to make this piece zero at the other two inputs.

And the bottom is what we get when we put 2, the input we care about for this piece, into the top. That makes the fraction equal to 1 when x is 2.

So the outside gives us 7, while the fraction decides whether this piece is switched on or off at the inputs we care about.

Not off *everywhere else*, mind you. We only arranged for it to be zero at 5 and 6. Give it some other input, and it can give you something other than 0 or 7.

That distinction matters. We're building a polynomial that passes through our chosen points, not a little guard who checks IDs and refuses every other input.

## Let's Add a Fourth Point

Suppose we also want the function to take 7 and give us 4.

Now our list is:

- (2, 7)
- (5, 11)
- (6, 8)
- (7, 4)

Let's focus on the first piece again, the one responsible for (2, 7).

It still needs to give us 7 when x is 2.

It still needs to give us 0 when x is 5 or 6.

But now it *also* needs to give us 0 when x is 7. Otherwise it might interfere with the new piece that's responsible for giving us 4.

How do we make the top zero when x is 7?

$$x - 7$$

> No kidding, dumbass!

So we multiply that into the top along with the other zero-makers:

$$(x - 5)(x - 6)(x - 7)$$

When x is 5, the first part is zero. When x is 6, the second part is zero. And when x is 7, the third part is zero. In each case, the whole thing is zero.

What about x = 2, the input this piece actually cares about? None of those three factors is zero. Good! We still have something we can turn into 1.

## Fix the Bottom

We can't just leave the bottom as it was. We've added another thing to the top, so the top and bottom won't match when x is 2 anymore.

What do we get if we put 2 into our new top?

$$(2 - 5)(2 - 6)(2 - 7)$$

Let's put that on the bottom:

$$\frac{(x - 5)(x - 6)(x - 7)}{(2 - 5)(2 - 6)(2 - 7)}$$

When x is 2, the top and bottom are identical, so the fraction is 1.

When x is 5, 6, or 7, the top is zero.

If you'd like to see the actual number on the bottom, it's $$(-3)(-4)(-5)=-60$$. That's not a problem. A negative number divided by that same negative number is still 1.

Multiply by the output we want for 2, and our revised first piece is:

$$7 * \frac{(x - 5)(x - 6)(x - 7)}{(2 - 5)(2 - 6)(2 - 7)}$$

That's one piece done. We need four pieces altogether, one for each point.

## Same Job, Different Point

What would the piece for (7, 4) look like?

It needs to give us 4 when x is 7. It also needs to give us zero when x is 2, 5, or 6.

So we start with the three zero-makers on top:

$$(x - 2)(x - 5)(x - 6)$$

Then we make the bottom match what we get when x is 7:

$$(7 - 2)(7 - 5)(7 - 6)$$

And we multiply the fraction by 4, the output we want:

$$4 * \frac{(x - 2)(x - 5)(x - 6)}{(7 - 2)(7 - 5)(7 - 6)}$$

See the resemblance? The numbers have changed, but the instructions haven't.

For the first piece, 2 was the input we kept, so 5, 6, and 7 made the zeroes. For this piece, we're keeping 7, so 2, 5, and 6 make the zeroes. Same job, different employee.

## The Instructions

For each point in our list:

1. Look at that point's input and output.
2. On top of a fraction, multiply together an “x minus” for every *other* input.
3. On the bottom, multiply the same things, but use this point's input instead of x.
4. Multiply the fraction by this point's output.

Then add all the pieces.

There's one detail in step 2 worth stopping for: **every other input**. When we're making the piece for 2, we use 5, 6, and 7. We don't also put x - 2 on top. If we did, our piece would be zero right where we wanted it to speak up!

The inputs must all be different, too. Otherwise one of the numbers on the bottom would be zero, and division by zero would stop this whole plan.

We're very close to something a programmer can work with. We have a list of points, and for each point, we go through the list again to find the other inputs. That sounds suspiciously like a loop inside another loop.

The outside loop asks, “Which piece am I making?” The inside loop asks, “Which other inputs should make this piece zero?” Once the inside loop has finished, we add the piece to our answer and let the outside loop pick the next one.
