---
layout: post
title: 'Polynomials, Part 6'
date: 2026-12-17 16:58:00 -0500
intro: Reading sums and products as loops.
series: Polynomials
---

Last time, we ended up with a set of instructions for making a polynomial through a list of points.

The instructions involved doing something for each point, and then, inside that job, doing something for each of the *other* points.

If you're a programmer, that probably sounds like a nested loop.

Mathematicians have a way to write those loops down. Actually, they have two ways we need to know about: one for adding things and one for multiplying them.

They look a little scary at first. They're not scary. They're just doing their best to fit a lot of instructions into a small space, which is not always the same thing as being easy to read.

## Let's Add Some Things

Suppose I want to add the numbers 1, 2, and 3:

$$1 + 2 + 3 = 6$$

Simple enough. But suppose I want to describe the job without writing out every addition?

I could say: start at 1, count up to 3, and add each number as you go.

Or, in code:

```python
total = 0
for number in range(1, 4):
    total = total + number
```

In Python, `range(1, 4)` gives us 1, 2, and 3. It stops *before* 4.

After the loop, `total` is 6. We started at zero because adding zero doesn't change the first number we put into the total.

Here's one way to write that same job in math:

$$\sum_{i=1}^{3} i$$

That big symbol is the capital Greek letter sigma. Think of it as saying **add up the things that follow**.

The bottom says to start with i equal to 1. The top says to go through 3. The i on the right says what to add each time.

The letter i isn't a special number here. It's just a name for the counter, like `number` in our Python loop. We could call it j or k, as long as we used the same name consistently.

So we add:

$$1 + 2 + 3$$

The math notation includes the 3. Unlike Python's `range(1, 4)`, the number on top is the last value we actually use.

## The Thing We Add Can Change

Let's make a tiny change:

$$\sum_{i=1}^{3} 2i$$

Same starting point. Same stopping point. But this time we're not adding i itself. We're adding 2 times i.

When i is 1, we add 2.

When i is 2, we add 4.

When i is 3, we add 6.

So the answer is 2 + 4 + 6, or 12.

The important thing is that the expression after the sigma gets another turn for each value of i. It's like the body of our loop.

## Now Multiply Instead

What if, instead of adding 1, 2, and 3, we want to multiply them?

$$1 * 2 * 3 = 6$$

We could write:

```python
result = 1
for number in range(1, 4):
    result = result * number
```

Notice we started with **1** this time, not 0. If we started with 0, every multiplication would leave us with 0. Multiplying by 1, on the other hand, leaves the first number alone.

Math has a symbol for this loop too:

$$\prod_{i=1}^{3} i$$

That's a capital Greek pi. It means **multiply the things that follow**.

It's a different use of the letter pi from the number approximately equal to 3.14. Here, the big symbol is telling us to multiply a collection of things.

Same Greek letter, different job. The capital $$\prod$$ is our multiplication instruction; the familiar little $$\pi$$ is the circle number.

The bottom, top, and expression on the right have the same jobs they had for sigma. Start i at 1, go through 3, and use i each time. The difference is that we multiply the results instead of adding them.

$$1 * 2 * 3 = 6$$

In this particular example, adding and multiplying happened to give us the same answer. That's just luck! If we went through 4 instead, the sum would be 10 and the product would be 24.

## Back to Our Points

Let's use the three points from Parts 4 and 5:

- (2, 7)
- (5, 11)
- (6, 8)

To talk about the points without writing their actual numbers every time, we'll give them positions.

The first point has input $$x_1 = 2$$ and output $$y_1 = 7$$.

The second has input $$x_2 = 5$$ and output $$y_2 = 11$$.

The third has input $$x_3 = 6$$ and output $$y_3 = 8$$.

Those little numbers are **subscripts**. Here they tell us which point we're talking about. They aren't exponents: $$x_2$$ means “the input for point 2,” not “x squared.”

We're numbering our points starting at 1. If you're used to arrays starting at 0, keep an eye on that when translating this into code.

## One Piece at a Time

Remember the piece responsible for the first point, (2, 7)?

$$7 * \frac{(x - 5)(x - 6)}{(2 - 5)(2 - 6)}$$

Let's write it with our new names instead:

$$y_1 * \frac{(x - x_2)(x - x_3)}{(x_1 - x_2)(x_1 - x_3)}$$

It's the same piece! We just replaced 7 with $$y_1$$, 2 with $$x_1$$, 5 with $$x_2$$, and 6 with $$x_3$$.

We can rearrange the fraction a little:

$$y_1 * \frac{x - x_2}{x_1 - x_2} * \frac{x - x_3}{x_1 - x_3}$$

Why do that? Because now we can see two fractions being multiplied. One uses point 2. The other uses point 3.

Both of those are the *other* points. We're making the piece for point 1, so we skip point 1.

## A Loop for the Other Points

Let's give the position of the point we're working on the name i.

While we're making that piece, we'll use a different letter, j, to visit each of the other points. Think of i as the outer loop's position and j as the inner loop's position.

For our first piece, i is 1. The inner loop visits j = 2 and j = 3, but skips j = 1.

Think of i as a sticky note saying “I'm building the piece for 2.” We leave that note alone while j checks the other inputs, 5 and 6. Only when that piece is finished do we move the sticky note to the next point.

Here's the job for each of those visits:

$$\frac{x - x_j}{x_i - x_j}$$

Take it slowly. For our first piece, i stays 1.

When j is 2, we get:

$$\frac{x - x_2}{x_1 - x_2}$$

Our first input is 2 and our second input is 5, so that's $$\frac{x-5}{2-5}$$.

When j is 3, we get:

$$\frac{x - x_3}{x_1 - x_3}$$

And that's $$\frac{x-6}{2-6}$$. No new recipe snuck in while we were looking at the letters.

Multiply those two fractions and we have the fraction part of our first piece.

Why skip j = 1? Because that's the point this piece is *for*. We don't want it to zero itself out there. Also, the bottom would become $$x_1 - x_1$$, which is zero. Dividing by zero is not a thing we can do.

## Meet the Product

With three points, we can spell out both fractions. With a hundred points, that would get old fast.

So we can write the multiplication as:

$$\prod_{\substack{j=1 \\ j \ne i}}^{3} \frac{x - x_j}{x_i - x_j}$$

Read the instructions underneath the big pi as: start j at 1, and skip the value where j equals i. The 3 on top says how far to go.

For the first piece, i is 1, so this multiplies the fractions for j = 2 and j = 3. Exactly what we did above.

For the second piece, i is 2, so it uses j = 1 and j = 3 instead. For the third, it uses j = 1 and j = 2.

In each case, the inner loop skips the point that the current piece is responsible for.

Multiply that product by the current point's output, and you've got one complete piece:

$$y_i * \prod_{\substack{j=1 \\ j \ne i}}^{3} \frac{x - x_j}{x_i - x_j}$$

## Now Add the Pieces

We need one piece for each point. That means one for i = 1, one for i = 2, and one for i = 3.

And once we've made them, we add them.

That's a job for sigma:

$$\sum_{i=1}^{3} y_i * \prod_{\substack{j=1 \\ j \ne i}}^{3} \frac{x - x_j}{x_i - x_j}$$

Whoa. That looks like a lot.

But look at it from the outside in:

1. The sigma says we're going to **add** one piece for each point.
2. The $$y_i$$ says to multiply that piece by the output we want for the current point.
3. The pi says to **multiply** a fraction for every other point.
4. Each fraction gives us a zero at one of those other inputs, and a 1 at the input this piece is responsible for.

That's the same recipe we've been using. The symbols haven't changed the job. They've just given us a compact way to write it down.

## What About More Points?

The 3 in our formula came from the number of points in our example. If we have a different number of points, we can call that number n and use n in both places where we stopped at 3.

The outer job still makes and adds one piece per point. The inner job still multiplies one fraction per *other* point.

For example, with four points, i gets four turns. During each turn, j visits the other three points. With ten points, i gets ten turns and j visits nine other points each time. The number of turns changes; the jobs don't.

Our inputs still need to be different, so none of the denominators are zero. And if there's only one point, there are no other points to multiply over: we treat that empty product as 1, leaving the point's output as our constant polynomial.

Next, we can turn these two loops into code and let the computer do the repetitive part. Which is, after all, one of the things computers are good at.
