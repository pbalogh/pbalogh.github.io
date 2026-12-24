---
layout: post
title: 'Polynomials, Part 9'
date: 2026-12-18 09:11:00 -0500
intro: A secret, a line, and a tiny clock of numbers.
series: Polynomials
---

Suppose we want to give a secret to two people, but we don't want either person to learn it alone.

Together, they should be able to recover it.

We already know something that sounds useful: two points with different inputs pin down a line. What if we hide the secret on that line, then give each person a different point?

There's a catch, though. Just drawing a random-looking line with ordinary real numbers isn't enough to promise secrecy. We need to be much more precise about what numbers we use and how we pick them.

So let's make the world's smallest, least practical secret-sharing example.

## A Clock with Seven Numbers

Imagine a clock labeled 0 through 6. After 6, it wraps around to 0.

We'll do arithmetic on that clock. Another way to say this is that we're working **modulo 7**.

For example:

$$5 + 4 = 9$$

Nine wraps around to 2 on our clock, so:

$$5 + 4 \equiv 2 \pmod 7$$

The symbol means the two sides have the same remainder when divided by 7.

If that notation is new, read $$\equiv$$ as “lands on the same clock number as,” and read “mod 7” as “on our seven-number clock.” We're not claiming 9 and 2 are the same ordinary number.

We can add, subtract, and multiply this way. For this post, whenever we say the answer is a number from 0 to 6, we mean its clock value.

## Put the Secret at Zero

Let's pretend our secret is 3.

We'll make a line with 3 as its value when x is 0:

$$f(x) = 3 + 2x \pmod 7$$

The 2 is a coefficient we've chosen for this demonstration. In a real run of the scheme, it has to be chosen randomly, as we'll discuss below.

“Coefficient” just means the number multiplying x. And we're putting the secret at zero because the x part disappears there: $$3 + 2 * 0 = 3$$.

Let's calculate a couple of points.

When x is 1:

$$3 + 2 * 1 = 5 \pmod 7$$

So one point is (1, 5).

When x is 2:

$$3 + 2 * 2 = 7 \equiv 0 \pmod 7$$

So another point is (2, 0).

We give one point to each person. The x value goes with the output, because without it we don't know which input produced that output.

Let's give (1, 5) to one person and (2, 0) to the other. Each pair is a **share**, a piece of information we're handing out. Neither person gets a little copy of the secret hidden inside a box.

## Can We Get Back to Zero?

We have the points (1, 5) and (2, 0). We want the value at x = 0.

Remember our two-point interpolation recipe? For points $$(x_1, y_1)$$ and $$(x_2, y_2)$$, it gives each point a piece:

$$f(x) = y_1 * \frac{x - x_2}{x_1 - x_2} + y_2 * \frac{x - x_1}{x_2 - x_1}$$

The first piece is responsible for point 1. Its fraction gives us 1 at the first input and 0 at the second input. Then we multiply by the first output.

Let's build that first piece with our actual points. Point 1 is (1, 5), and point 2 is (2, 0).

Start with the top of the fraction. We want it to be zero at the *other* input, which is 2:

$$x - 2$$

For the bottom, put the input we're responsible for, 1, in place of x:

$$1 - 2$$

That gives us:

$$\frac{x - 2}{1 - 2}$$

When x is 1, the top and bottom match, so the fraction is 1. When x is 2, the top is zero, so the fraction is zero.

Multiply by 5, the output we want at point 1, and we have the first piece:

$$5 * \frac{x - 2}{1 - 2}$$

Now we're ready to ask for the secret. We want the value at x = 0, so we put 0 wherever x appears in the fraction:

$$\frac{0 - 2}{1 - 2}$$

With ordinary numbers, that's 2. But we're working on our seven-number clock, so let's check it there too.

The top is -2, which wraps to 5. The bottom is -1, which wraps to 6. So we're asking: what does 5 divided by 6 mean on this clock?

## Wait, How Do We Divide on a Clock?

Let's start with ordinary numbers. If I ask “what's 12 divided by 6?”, I'm asking “what can I multiply by 6 to get 12?”

The answer is 2, because 6 times 2 is 12.

On our clock, we can ask the same kind of question: “what can I multiply by 6 to get 5, *after wrapping around*?”

We could try each clock number until we find one. But there's a trick that works more generally.

One warning before we go on: clock arithmetic doesn't always let us divide by every number. Here our clock has a prime number of positions, and we'll only divide by nonzero values. That gives the denominators we're using an inverse.

Remember that multiplying by 1 leaves a number alone. So let's look for a clock number that turns 6 into 1 when we multiply them.

Try 6 itself:

$$6 * 6 = 36 \equiv 1 \pmod 7$$

It works! Thirty-six is five groups of seven, with 1 left over. We call 6 the **modular inverse** of 6 on this clock. “Inverse” is a fancy way of saying that multiplying by it undoes multiplication by 6.

Here's why. Suppose our mystery answer is some number we'll call z. We're looking for a z that satisfies:

$$6 * z \equiv 5 \pmod 7$$

Multiply both sides by 6. (We're using 6 because it's the inverse of 6 on this clock. If the inverse were a different number, we'd use that instead. For example, the inverse of 3 is 5, because 3 times 5 wraps to 1.)

On the left, the two sixes become 1 on our clock, leaving just z. On the right, we get 5 times 6:

$$z \equiv 5 * 6 = 30 \equiv 2 \pmod 7$$

So the answer is 2. Let's check it the way we checked ordinary division: 6 times 2 is 12, which wraps to 5. That's exactly what we wanted.

This is why, **on the seven-number clock**, dividing by 6 is the same as multiplying by 6. It isn't the rule for ordinary division, and a different clock or denominator can have a different inverse.

## Back to Our Fraction

Our fraction's top wrapped to 5 and its bottom wrapped to 6. We just found that 5 divided by 6 on this clock is 2.

The first piece therefore gives us 5 times 2, which wraps to 3.

What about the second piece? Swap the jobs: its top needs to be zero at the first input, 1, and its bottom uses its own input, 2:

$$0 * \frac{x - 1}{2 - 1}$$

The second point's output is 0, so its entire piece is 0.

Add the pieces, and we get 3. That's our secret.

Let's recap what just happened. We started with a formula that gave us 3 at x = 0, and used it to make the points (1, 5) and (2, 0). Then we pretended we didn't know the formula and worked backward from those two points.

The interpolation recipe gives us a formula from the points. But we don't have to write out the whole simplified formula to find the secret: we can plug in x = 0 and recover its value there, 3.

We're not doing ordinary floating-point division and rounding the answer. We're multiplying by a modular inverse. Because 7 is prime, every nonzero clock value has one. That's one reason to use a prime-sized clock.

## What Does One Person Know?

Say someone has only the point (1, 5). They know the output is 5 when x is 1. Do they know our secret?

No. They know the original formula for the line containing the secret (which is what we're trying to solve for here) has the form “secret plus coefficient times x,” but there are seven possible secrets and, for each one, a coefficient that fits their point.

For example:

- Secret 3 and coefficient 2, or 3 + 2x, would give (when x is 1, as it is in our point) 3 + 2 = 5.
- Secret 4 and coefficient 1 give 4 + 1 = 5.
- Secret 5 and coefficient 0 give 5 + 0 = 5.

The other possible secrets work the same way, using a coefficient chosen modulo 7.

Here's the crucial part: the coefficient must be chosen **uniformly at random** from all seven clock values, including zero, independently of the secret. Then, for this one share, every possible secret is compatible with exactly one equally likely coefficient. The share alone doesn't favor one possible secret over another.

If we chose coefficients with a bias, or ruled out zero, that argument would no longer work as stated.

This doesn't mean the person must *believe* all seven secrets were equally likely before receiving a share. It means this share, by itself, doesn't give them a reason to change those beliefs: for any particular secret, the observed share was equally likely.

## Why So Fussy About the Clock?

With unrestricted real numbers, merely saying “pick a random coefficient” doesn't tell us a probability distribution that gives this guarantee. Floating-point approximations add another problem: small rounding errors can make exact recovery unreliable.

The finite clock gives us a definite set of possible values and exact arithmetic. The prime gives every nonzero denominator an inverse, so our interpolation fractions have a meaning there.

This tiny clock is only a teaching example. It has just seven possible secrets, which is not enough for practical security. Real systems need a much larger field, a secure random generator, and a carefully reviewed implementation.

Still, the idea is there: hide the secret at input zero, hand out points at nonzero inputs, and use interpolation to recover the value at zero when enough points come together.

Next, let's make “enough” more flexible than just two people.
