---
layout: post
title: 'Polynomials, Part 7'
date: 2026-12-17 18:24:00 -0500
intro: Putting our nested interpolation loops to work in Python.
series: Polynomials
---

Last time, we took the recipe we'd been developing and wrote it with sigma and capital pi.

The sigma said to add one piece for each point. The pi said to build each piece by multiplying fractions for the other points.

And if those sound like loops, well, let's write the loops!

## What Are We Asking the Computer to Do?

Let's use our familiar points:

```python
points = [(2, 7), (5, 11), (6, 8)]
```

Each pair is an input and the output we want for that input.

We're going to write a function that takes those points and an x value, and evaluates the interpolating polynomial at that x.

“Evaluates” just means **puts the x value into the polynomial and works out the answer**. If evaluating a restaurant menu worked this way, we'd put in “lunch” and get back a sandwich.

So if we ask for x = 2, we should get 7. If we ask for x = 5, we should get 11.

There's an important distinction here: this function will give us an **answer for one x**. It won't print a polynomial or give us a list of coefficients. That's a different, and slightly bigger, programming job.

## Start with the Addition

We know our answer is going to be a bunch of pieces added together. So let's start with a total:

```python
total = 0
```

And we need one piece per point:

```python
for i, (input_i, output_i) in enumerate(points):
    # Make the piece for this point.
```

`enumerate` gives us the position as well as the point. Python counts positions from 0, so for our three points, i will be 0, 1, and 2.

In the last post, we numbered the points 1, 2, and 3. That's fine too! The numbering is just a way to keep track of where we are. We do need to be consistent, though, so the code uses Python's numbering throughout.

When i is 0, `input_i` is 2 and `output_i` is 7. When i is 1, they're 5 and 11. And so on.

## Give the Inner Loop a Job

For each point, we need to multiply a fraction for every *other* point.

So, inside the outer loop, let's start a product at 1:

```python
weight = 1
```

Why 1? Because we're going to multiply things into `weight`, and multiplying by 1 leaves the first thing alone. If we started at 0, we'd be stuck with 0.

Now we need to visit the points again:

```python
for j, (input_j, output_j) in enumerate(points):
    # Use this point unless it's the one we're working on.
```

Here's the bit that can feel weird at first: while j moves through the inner loop, i is still there.

For example, the outer loop can be working on i = 0, the point (2, 7). The inner loop can then visit j = 0, j = 1, and j = 2. Once it's finished, the outer loop moves i to 1, and the inner loop starts over.

We only need the other point's input for this calculation, so in the actual code we'll call its output `_`. That's a common Python convention for a value we aren't using.

## Skip Ourselves

If i and j are the same position, the inner loop is looking at the very point the outer loop is working on.

We don't want that. Last time we wrote this restriction as “j is not i.” In Python:

```python
if j != i:
    # Multiply in the fraction for this other point.
```

This matters for two reasons. We don't want our piece to zero itself out at its own input. And if we didn't skip it, the bottom of the fraction would be `input_i - input_i`, or zero.

## The Fraction

For each other point, we multiply by this:

```python
(x - input_j) / (input_i - input_j)
```

The top makes the piece zero when x is the other point's input.

The bottom makes this fraction equal to 1 when x is the current point's input. At that input, the top and bottom are the same.

So inside our `if`, we do:

```python
weight = weight * (x - input_j) / (input_i - input_j)
```

After the inner loop, `weight` is the product of all those fractions. At the current input, it's 1. At each of the other inputs, it's 0.

At inputs that aren't in our list, it can have other values. We're not flipping an actual on/off switch, even if that's a useful way to think about what happens at our chosen points.

For example, while making the piece for input 2 and evaluating at x = 3, the two fractions are $$(3-5)/(2-5)$$ and $$(3-6)/(2-6)$$. Those are $$2/3$$ and $$3/4$$, so `weight` is $$1/2$$. The piece contributes $$7 * 1/2 = 3.5$$.

We didn't ask this piece to be either 0 or 1 at x = 3. Those special values were for our *chosen* inputs.

## Add the Current Piece

Once the inner loop finishes, we multiply `weight` by the output we want for the current point:

```python
piece = output_i * weight
```

And add that piece to our running total:

```python
total = total + piece
```

Then the outer loop moves to the next point and does it again.

## Put It Together

Here it is as one function:

```python
def interpolate_at(points, x):
    if not points:
        raise ValueError("Provide at least one point")

    inputs = [point[0] for point in points]
    if len(set(inputs)) != len(inputs):
        raise ValueError("Point inputs must be distinct")

    total = 0

    for i, (input_i, output_i) in enumerate(points):
        weight = 1

        for j, (input_j, _) in enumerate(points):
            if j != i:
                weight = weight * (x - input_j) / (input_i - input_j)

        total = total + output_i * weight

    return total
```

The first two checks are there because this version of our recipe needs at least one point, and the inputs have to be distinct. If two points have the same input, a denominator can become zero. A function also can't give two different outputs for the same input.

Notice where `weight = 1` is: **inside** the outer loop. Each point needs a fresh product. If we put it outside, fractions from one piece would carry over into the next.

And notice where `total = 0` is: **outside** the outer loop. We want to keep adding pieces to the same total, not start over for each one.

## Try It

```python
points = [(2, 7), (5, 11), (6, 8)]

print(interpolate_at(points, 2))  # 7.0
print(interpolate_at(points, 5))  # 11.0
print(interpolate_at(points, 6))  # 8.0
```

Those are the answers we put in. What about an input we *didn't* put in?

```python
print(interpolate_at(points, 3))  # 10.5
```

That's the value of this interpolating polynomial at 3. We didn't specify it directly, but once we chose our points and this recipe, we had a function we could evaluate there too.

Want to see where 10.5 comes from? At x = 3, the three pieces contribute 3.5, 11, and -4. Add them: 3.5 + 11 - 4 = 10.5. A piece can even be negative between our chosen inputs, nobody told it otherwise.

One programming detail: Python's `/` uses floating-point division for these integer inputs. For larger or less convenient numbers, the answers can have small rounding errors. If we need exact fractional arithmetic, Python's `fractions.Fraction` is one option.

## What Happened to the Formula?

It didn't go anywhere. The formula is doing the work, but now it's spread out across the code.

The outer loop makes one piece per point, just like the sigma. The inner loop multiplies the fractions for the other points, just like the capital pi. The check `j != i` is the instruction to skip the current point.

And that `i` stays available while the inner loop is running. The inner loop changes `j`; it doesn't advance the outer loop to the next `i`. When the inner loop finishes, the outer loop gets its next turn.

We started with a rather intimidating-looking expression. Now it's a pair of loops, some multiplication, and some addition.

> No kidding, dumbass!
