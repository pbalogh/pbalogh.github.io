---
layout: post
title: "Sessions 13–15: Actions, Evidence, and Time"
date: 2026-12-20 08:24:12 -0500
intro: Repeated actions form algebra, and maps can reveal properties of states.
book: conceptual-mathematics
series: Conceptual Mathematics Part III
permalink: /conceptual-mathematics/monoids-and-dynamics/
---

**Read alongside:** Sessions 13–15, printed pages 166–186, of the second edition of *Conceptual Mathematics*.

A **monoid** consists of a set, **one chosen binary operation** that combines any two elements of the set into another element of the same set, and an identity element. The operation must be **associative**: when combining three elements, it doesn't matter whether we group the first two or the last two. The identity leaves every element unchanged when combined with it on either side. Elements don't have to be operations themselves, and they don't all have to be reversible.

For example, the natural numbers including zero form a monoid under addition: `0` is the identity, and `(2 + 3) + 4` gives the same answer as `2 + (3 + 4)`. The same set also forms a different monoid under multiplication, this time with identity `1`. A set may have several operations, but each monoid specifies which **one** we're using.

## Counting steps

Imagine a light switch. Its state is `"off"` or `"on"`, and one step flips it. Let's write a helper that applies a step any number of times:

```ts
const advance = <T>(step: (state: T) => T, n: number, start: T): T => {
  if (!Number.isInteger(n) || n < 0) throw new RangeError("Use a nonnegative integer");
  let state = start;
  for (let i = 0; i < n; i++) state = step(state);
  return state;
};

type Light = "off" | "on";
const flip = (light: Light): Light => light === "off" ? "on" : "off";

advance(flip, 0, "off"); // "off", no flips
advance(flip, 1, "off"); // "on"
advance(flip, 2, "off"); // "off"
```

Doing zero steps leaves the state alone. Doing two steps, then three more, has the same effect as doing five steps in all. That works whether the light starts on or off.

The step counts are natural numbers, and we combine them by addition. That's the addition monoid we just met. Each count tells us how to change a state: `0` means “don't flip,” `1` means “flip once,” and so on. The counts and their effects fit together: adding counts matches doing their effects one after another.

That's an **action** of this monoid on the set of light states. The monoid supplies the step counts; the action tells us what each count *does* to a state. In this example, different counts can have the same effect: both zero flips and two flips leave **either** state unchanged. The numbers `0` and `2` are still different, even though their effects on this switch happen to agree.

The book writes one step as $$t$$, two steps as $$t^2$$, three as $$t^3$$, and so on. These aren't numbers being multiplied: $$t^2$$ means “do $$t$$, then do $$t$$ again.” It writes the do-nothing map as $$1$$. Here $$1$$ means the **identity map**, not the step count `1`.

The code is a picture of the idea. JavaScript numbers, runtime, side effects, and changing state mean real code needs more care than the mathematical model.

## A property carried along

Now let's connect two little state machines. Imagine a washing machine that can rest or cycle through wash, rinse, and spin. Its simple display says only whether it's idle or busy.

```ts
type MachineState = "rest" | "wash" | "rinse" | "spin";
type DisplayState = "idle" | "busy";

const nextMachine: Record<MachineState, MachineState> = {
  rest: "rest",
  wash: "rinse",
  rinse: "spin",
  spin: "wash",
};

const nextDisplay = (display: DisplayState): DisplayState => display;
const displayFor = (state: MachineState): DisplayState =>
  state === "rest" ? "idle" : "busy";
```

In this deliberately simple model, the machine stays at rest or cycles forever through those three busy states. The display stays as it is: once it's showing `"busy"`, it keeps showing `"busy"`; once it's `"idle"`, it stays `"idle"`.

The function `displayFor` translates a machine state into a display state. Does it keep the two systems in sync? Let's start at `"wash"` and try two routes:

```ts
displayFor(nextMachine["wash"]);       // "busy": step, then translate
nextDisplay(displayFor("wash"));       // "busy": translate, then step
```

Both routes give `"busy"`. The same agreement holds for **every** machine state in this example. That's what it means here for the translation to *preserve the steps*. Having the right TypeScript input and output types alone wouldn't guarantee that agreement.

### What happens to a fixed state?

`"rest"` is a fixed state of the washing machine: a step leaves it at `"rest"`. It translates to `"idle"`, which is also fixed: a display step leaves it at `"idle"`.

That's not an accident. Suppose a translation keeps two systems in sync, and a starting state doesn't change when we step. Translating *after* that step gives the same answer as translating immediately. Because the two routes agree, stepping the translated state must also leave it unchanged. So **a fixed state translates to a fixed state**.

Now the book's notation has something to attach to. In our example:

- $$X$$ is the set of machine states, and $$x$$ is one of those states.
- $$Y$$ is the set of display states.
- $$t(x)$$ takes one **machine** step, like `nextMachine[x]`.
- $$h(x)$$ translates a machine state to a display state, like `displayFor(x)`.
- $$u(y)$$ takes one **display** step, like `nextDisplay(y)`, where $$y$$ is a display state.

The order matters: $$u$$ expects a display state, not a machine state. So we first use $$h$$ to translate $$x$$, then use $$u$$ on the result. For example, if $$x$$ is `"rest"`, then $$h(x)$$ is `"idle"`, and $$u(h(x))$$ means `nextDisplay("idle")`, which returns `"idle"`.

Keeping steps in sync means $$u(h(x))=h(t(x))$$: translate and take a display step, or take a machine step and translate. If $$x$$ is fixed, then $$t(x)=x$$, so $$u(h(x))=h(x)$$. That's the same story as `"rest"` becoming `"idle"`, written for any pair of systems whose translation preserves steps.

### What about three steps?

Our washing machine returns from `"wash"` to `"wash"` after three steps. Its translation, `"busy"`, also returns to `"busy"` after three display steps. More generally, if $$t^3(x)=x$$, keeping the steps in sync tells us that $$u^3(h(x))=h(x)$$.

But notice the twist: the display didn't need three steps to return. It was already fixed after **one**. Translating can erase distinctions: `"wash"`, `"rinse"`, and `"spin"` all become `"busy"`. Returning after three steps is preserved, but having *three as the smallest positive number of steps* need not be.

## Turn a property into a map

Imagine a three-state cycle with one step around the circle. A structure-preserving map from that cycle to $$(X,t)$$ is determined by the image of one state, and that image must satisfy $$t^3(x)=x$$. Conversely, every state satisfying that equation gives such a map. It may have least period one or three.

This is **objectification**: build a small structured object so that maps out of it pick out the things we're interested in. A one-state fixed system detects fixed points. A three-cycle detects states returning after three steps. The shape does some of the asking for us.
