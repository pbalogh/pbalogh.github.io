---
layout: post
title: 'Polynomials, Part 10'
date: 2026-12-18 09:37:00 -0500
intro: Sharing a secret when three people must work together.
series: Polynomials
---

Last time, we hid a secret in a line and gave out points from that line.

Two people with different points could recover the line's value at zero. One person alone couldn't tell which of the seven possible secrets we'd used, provided we chose the other coefficient uniformly at random.

But what if we want *three* people to be needed?

## One More Coefficient

Two different points determine a polynomial of degree at most 1.

Three different points determine one of degree at most 2.

So let's use a polynomial with an x-squared term:

$$f(x) = s + ax + bx^2 \pmod 7$$

The secret is s, because when x is zero, both of the other terms disappear.

The letters a and b are the two coefficients, the numbers multiplying x and x-squared. Each time we share a secret, we choose them and use the resulting polynomial to make the shares.

We choose a and b independently and uniformly from 0 through 6. That includes zero. We don't insist that b be nonzero, even though that means an individual polynomial might happen to be simpler than degree 2.

Why allow that? Because ruling out a coefficient changes the possibilities an observer has to consider. For the secrecy argument below, every pair of coefficients needs to be equally likely.

## Make Some Points

Let's use secret 3 again. For this demonstration, suppose our random choices for a and b are 2 and 1:

$$f(x) = 3 + 2x + x^2 \pmod 7$$

When x is 1, we get 3 + 2 + 1, or 6.

When x is 2, we get 3 + 4 + 4, or 11, which wraps to 4.

When x is 3, we get 3 + 6 + 9, or 18, which also wraps to 4.

So our first three points are:

- (1, 6)
- (2, 4)
- (3, 4)

The two outputs that happen to be 4 aren't a problem. The **inputs** are the things that must be different.

It's like two houses having the same paint color. We can still tell the houses apart by their addresses. Here the input is the address, and the output is the color.

We can make more points and give one to each person. On this seven-number clock, we have six nonzero inputs available: 1 through 6. We don't give out x = 0, because its output is the secret itself!

## Three People Come Together

Suppose the people with our first three points want to recover the secret. They can interpolate at x = 0, using the same recipe as before, but with clock arithmetic.

The fraction part for the first point, evaluated at zero, is:

$$\frac{(0 - 2)(0 - 3)}{(1 - 2)(1 - 3)} \equiv 3 \pmod 7$$

The top is $$(-2)(-3)=6$$, and the bottom is $$(-1)(-2)=2$$. On our clock, 6 divided by 2 is 3, because $$2 * 3 = 6$$.

For the second point, it's:

$$\frac{(0 - 1)(0 - 3)}{(2 - 1)(2 - 3)} \equiv 4 \pmod 7$$

This top is 3, and the bottom is -1, which wraps to 6. What times 6 gives 3 on our clock? It's 4: $$6 * 4 = 24$$, which wraps to 3.

And for the third:

$$\frac{(0 - 1)(0 - 2)}{(3 - 1)(3 - 2)} \equiv 1 \pmod 7$$

Here the top and bottom are both 2, so the answer is 1.

Those divisions mean multiplication by modular inverses, just as in Part 9. Multiply each result by its point's output and add:

$$6 * 3 + 4 * 4 + 4 * 1 = 38 \equiv 3 \pmod 7$$

The numbers 3, 4, and 1 are the weights for the first, second, and third shares. Each share gets its own weight, then we add the weighted outputs. We only need the answer on our clock, so 38 wraps around to 3.

There's our secret!

Any three shares at distinct nonzero inputs would recover the same value at zero, not just these three. The interpolation recipe works over this prime-sized clock because every nonzero denominator has an inverse.

## What About Two People?

Two points aren't enough to pin down a degree-at-most-2 polynomial.

But “there are multiple curves” isn't quite the whole privacy argument. We also need those possibilities to be equally likely under the way we chose the random coefficients.

Imagine two people have shares at two different nonzero inputs. Pick any secret from 0 through 6. Together with those two shares, that would give us three points: the candidate secret at input zero, plus the two shares.

Exactly one polynomial of degree at most 2 passes through those three points on our prime-sized clock.

In other words, the two people can say, “If the secret were 0, here's the polynomial that would fit. If it were 1, here's another.” The same goes for each of the seven possible secrets. The shares fit every one of those possibilities.

Our construction chooses every possible pair of coefficients with the same probability. So for *each* candidate secret, exactly one equally likely coefficient pair fits the two observed shares. The shares don't favor one secret over another.

The same conclusion holds for one share, and it depends on choosing both coefficients uniformly and independently. It isn't enough to pick numbers that merely “look random.”

## The Bigger Pattern

For a threshold of k people:

1. Put the secret at input zero.
2. Choose k - 1 coefficients independently and uniformly from the field.
3. Use them to make a polynomial of degree at most k - 1.
4. Give out points at distinct nonzero inputs.
5. Any k valid shares can interpolate the value at zero.

Here “threshold” is just the minimum number of shares needed for this reconstruction, assuming they're valid and have different inputs. On our little clock we have only six nonzero inputs, so we can't hand out more than six distinct shares using this particular setup.

The privacy argument extends too: fewer than k shares leave every possible secret compatible with the same number of equally likely coefficient choices.

The words “field,” “uniformly,” and “nonzero” are doing real work here. Over a prime-sized clock, division by a nonzero value has the inverse we need. Our clock of size 7 makes the arithmetic manageable, but it doesn't make a useful secure system.

This is the idea behind Shamir's secret sharing. A real implementation needs a suitably large field, secure randomness, a way to encode the secret, and protection against bad or altered shares. Don't use this little clock to protect anything important.

And that's quite a trip from “give me a number and I'll give you a number.” We started with polynomials, learned to assemble a curve through chosen points, and found a way to split up access to a secret.
