---
layout: post
title: 'Polynomials, Part 4'
intro: Adding a third point, one zero at a time.
series: Polynomials
---

Last time, we built a polynomial by adding simpler pieces together. That idea turns up elsewhere in math, too: Fourier synthesis builds up a signal by adding waves. It's a fascinating detour, and [this interactive explanation](https://www.jezzamon.com/fourier/) lets you play with it. For now, though, let's get back to our polynomials and see what happens when we add a third point.

## What We Already Have

We wanted a function that would give us these two points:

- Give it 2, get 7.
- Give it 5, get 11.

And we made one! We made two smaller pieces and added them.

The first piece took care of 2. It gave us 7 when we put in 2, and 0 when we put in 5.

The second piece took care of 5. It gave us 0 when we put in 2, and 11 when we put in 5.

So when we added the pieces, we got the answers we wanted:

For 2: 7 + 0 = 7.

For 5: 0 + 11 = 11.

The zeroes were doing a lot of work there. Each piece could give us its answer without messing up the other piece's answer.

Think of each piece as having its own turn to talk. The piece for 2 says “7” when we ask about 2, and “nothing to add” when we ask about 5. The piece for 5 does the opposite.

We're going to keep that arrangement. We're just inviting one more piece to the conversation.

## One More Point

Now let's say we want a third point:

- Give it 2, get 7.
- Give it 5, get 11.
- Give it 6, get 8.

What happens if we put 6 into the function we already made?

Our function was:

$$\frac{13}{3} + \frac{4x}{3}$$

So when x is 6, we get:

$$\frac{13}{3} + \frac{4 * 6}{3} = \frac{37}{3}$$

That's not 8.

> No kidding, dumbass!

We didn't ask our function to give us 8 for 6. We only told it what to do for 2 and 5, and it did exactly that.

And just to be clear, $$37/3$$ is the output we *got*, not an error message. It's about 12.33, which is a perfectly respectable number. It's just not the 8 we wanted.

But now we have a new requirement. Can we adjust our approach so that all three points work?

## Three Pieces This Time

Let's try the same trick as before, but with three pieces instead of two.

We want a piece that takes care of 2:

- When x is 2, this piece gives us 7.
- When x is 5, it gives us 0.
- When x is 6, it gives us 0.

We also want a piece that takes care of 5:

- When x is 2, this piece gives us 0.
- When x is 5, it gives us 11.
- When x is 6, it gives us 0.

And finally, a piece that takes care of 6:

- When x is 2, this piece gives us 0.
- When x is 5, it gives us 0.
- When x is 6, it gives us 8.

If we can make those three pieces, then adding them will do what we want.

For 2, we'll get 7 + 0 + 0.

For 5, we'll get 0 + 11 + 0.

And for 6, we'll get 0 + 0 + 8.

The question is how to make a piece that gives us **two** zeroes.

## The Zeroes Come First

Let's concentrate on the piece that takes care of 2.

We want it to give us 0 when x is 5. How do we do that?

$$x - 5$$

When x is 5, that's 5 - 5, which is 0.

We also want it to give us 0 when x is 6:

$$x - 6$$

When x is 6, that's 6 - 6, which is 0.

So how do we make one thing that gives us 0 in *either* case?

Multiply them!

$$(x - 5)(x - 6)$$

If x is 5, the first part is 0. And 0 times anything is 0.

If x is 6, the second part is 0. And anything times 0 is also 0.

> No kidding, dumbass!

Notice that we don't need *both* parentheses to become zero. Either one is enough. A single zero in a multiplication makes the whole product zero.

That's two requirements taken care of. But we still need this piece to do something useful when x is 2.

## Make It Give Us One

Let's put 2 into what we have so far:

$$(2 - 5)(2 - 6) = (-3)(-4) = 12$$

We want 7 eventually, not 12. But remember what we did last time: first make something that gives us 1 in the case we care about. *Then* multiply it by the answer we actually want.

How do we turn that 12 into a 1? Divide it by 12!

But instead of writing just 12 on the bottom, let's write the calculation that made it:

$$\frac{(x - 5)(x - 6)}{(2 - 5)(2 - 6)}$$

Now look at what happens when x is 2. The top and bottom are the same:

$$\frac{(2 - 5)(2 - 6)}{(2 - 5)(2 - 6)} = 1$$

This is the same idea as $$12/12=1$$. The bottom isn't changing along with x, it's the fixed number 12. We wrote it in a longer way so we could see where it came from.

And our zeroes are still there. When x is 5 or 6, the top is 0, and 0 divided by our nonzero bottom is still 0.

So this fraction gives us:

- 1 for 2.
- 0 for 5.
- 0 for 6.

To turn that 1 into the 7 we actually want, multiply the whole thing by 7:

$$7 * \frac{(x - 5)(x - 6)}{(2 - 5)(2 - 6)}$$

There's our first piece!

## Do It Again for Five

Now we want a piece that gives us 1 for 5, and 0 for the other two inputs.

Start with the zeroes.

We want 0 for 2, so we need:

$$x - 2$$

We want 0 for 6, so we need:

$$x - 6$$

Multiply them:

$$(x - 2)(x - 6)$$

Now what should go on the bottom?

We want the top and bottom to be identical when x is **5**, because that's when we want this fraction to be 1. So we put 5 wherever x appears on top:

$$\frac{(x - 2)(x - 6)}{(5 - 2)(5 - 6)}$$

When x is 5, that's:

$$\frac{(5 - 2)(5 - 6)}{(5 - 2)(5 - 6)} = 1$$

When x is 2 or 6, one of the things on top is 0, so the whole fraction is 0.

And since we want 11 for 5, we multiply by 11:

$$11 * \frac{(x - 2)(x - 6)}{(5 - 2)(5 - 6)}$$

That's our second piece.

## And Once More for Six

This time we want 1 for 6, and 0 for 2 and 5.

The zero for 2 comes from:

$$x - 2$$

The zero for 5 comes from:

$$x - 5$$

Multiply those together, then put in the bottom what we get when x is 6:

$$\frac{(x - 2)(x - 5)}{(6 - 2)(6 - 5)}$$

When x is 6, the top and bottom match, so the fraction is 1. When x is 2 or 5, the top is 0.

We want 8 for 6, so multiply by 8:

$$8 * \frac{(x - 2)(x - 5)}{(6 - 2)(6 - 5)}$$

That's all three pieces.

## Add Them Up

Here they are together:

$$7 * \frac{(x - 5)(x - 6)}{(2 - 5)(2 - 6)}
+ 11 * \frac{(x - 2)(x - 6)}{(5 - 2)(5 - 6)}
+ 8 * \frac{(x - 2)(x - 5)}{(6 - 2)(6 - 5)}$$

That's a lot to look at. So don't look at all of it at once!

Look at the first piece. It gives us 7 for 2, and 0 for 5 and 6.

Look at the second. It gives us 11 for 5, and 0 for 2 and 6.

Look at the third. It gives us 8 for 6, and 0 for 2 and 5.

Let's check the whole thing, one input at a time:

- For 2: 7 + 0 + 0 = 7.
- For 5: 0 + 11 + 0 = 11.
- For 6: 0 + 0 + 8 = 8.

It works!

## But Is It a Polynomial?

Those fractions look a little intimidating, especially after we spent so much time saying a polynomial is a bunch of things added together.

But look at the bottoms. There aren't any x's in them. They're just numbers:

$$7 * \frac{(x - 5)(x - 6)}{12}
+ 11 * \frac{(x - 2)(x - 6)}{-3}
+ 8 * \frac{(x - 2)(x - 5)}{4}$$

Each top is two things containing x multiplied together. If we multiply them out, we'll get some x-squared terms, some x terms, and some plain numbers. Dividing by those numbers on the bottom only changes the coefficients.

We *could* multiply everything out and collect those terms. But leaving the pieces as they are makes it much easier to see why the function gives us the answers we wanted.

This is a quadratic polynomial, meaning its highest power of x is 2. That's different from our earlier polynomial, which had no power of x higher than 1 and gave us a line.

For example, the first numerator becomes $$x^2-11x+30$$. The other pieces can be expanded the same way. Their x-squared terms *could* cancel when we add them, so seeing x-squared in each piece isn't enough on its own to guarantee a quadratic. For these particular three points, though, they don't cancel.

## The Pattern

For each point, we made one piece.

On top, we multiplied together an “x minus” for every **other** input. Those are the zeroes that keep this piece out of the other pieces' way.

On the bottom, we used the same calculation with this piece's own input in place of x. That makes the fraction 1 at the input this piece is responsible for.

Then we multiplied by the output we wanted there, and added the pieces.

There's one important restriction: the inputs have to be different. Otherwise, one of those bottom calculations would include a zero, and we can't divide by zero. Also, a function can't give two different outputs for the same input.

For any three points with different x values, this recipe gives us a polynomial of degree *at most* 2 through those points. Sometimes the points already lie on a line, so the squared terms cancel and we end up with a simpler polynomial. In our example, the third point wasn't on the line, so we needed the quadratic.

And we can keep going. Another point means another piece, and another zero to include in each of the existing pieces. The arithmetic gets longer, but the idea stays the same: make each piece speak up at its own point and stay quiet at all the others.
