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

There are **two sets** here, doing different jobs:

- The **monoid** is the nonnegative integers `0, 1, 2, ...` under ordinary addition, with identity `0`. Its elements are step counts, and its operation combines two counts: `2 + 3` is `5`.
- The **state set** is `"off"` and `"on"`. These are possible results of flipping the switch, not members of the count monoid.

The **action** connects them. Given a count and a starting state, it returns a state: `advance(flip, 2, "off")` returns `"off"`. The count `2` is an element of the monoid and an argument to the action; `"off"` is an argument and result from the separate state set. `flip` tells our `advance` helper what one step does.

Adding counts and applying them are different jobs, but they agree: five flips from `"off"` give the same result as two flips from `"off"`, followed by three flips from the resulting state. Adding the counts doesn't have to happen inside `advance`, it tells us how those two runs relate.

That's an **action** of this monoid on the set of light states. The monoid supplies the step counts; the action tells us what each count *does* to a state. In this example, different counts can have the same effect: both zero flips and two flips leave **either** state unchanged. The numbers `0` and `2` are still different, even though their effects on this switch happen to agree.

<figure>
  <img src="{{ '/images/monoid-light-action.svg' | relative_url }}" alt="An action takes a nonnegative step count and a starting light state, then returns a light state. With one step, off becomes on and on becomes off; with two steps, off becomes off. The step-count monoid combines counts by ordinary addition.">
</figure>

Where does the book's $$t$$ fit in? **`t` is a function, also called a map.** In this example, it’s `flip`: it takes one state and returns the next state.

It isn’t the whole action. The action also takes a **step count**, then applies `t` that many times: two steps means `t(t(state))`.

The book calls the one-step function $$t$$, the two-step function $$t^2$$, the three-step function $$t^3$$, and so on. These aren't numbers being multiplied: $$t^2$$ means “do $$t$$, then do $$t$$ again.” For example, `advance(flip, 2, "off")` applies $$t^2$$ to `"off"` and returns `"off"`. For zero steps, the action uses the do-nothing function, which the book writes as $$1$$. Here $$1$$ means the **identity map**, not the step count `1`.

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

<figure>
  <img src="{{ '/images/washing-machine-maps.svg' | relative_url }}" alt="X contains the machine states rest, wash, rinse, and spin. The map t takes a machine step: rest stays rest, and wash, rinse, and spin cycle. Y contains the display states idle and busy. The map u leaves each display state unchanged. The map h goes from X to Y: rest maps to idle, and wash, rinse, and spin each map to busy.">
</figure>

The loops labeled $$t$$ and $$u$$ are maps from each set **back to itself**. The arrow $$h$$ goes between the sets, translating a machine state into a display state.

The order matters: $$u$$ expects a display state, not a machine state. So we first use $$h$$ to translate $$x$$, then use $$u$$ on the result. For example, if $$x$$ is `"rest"`, then $$h(x)$$ is `"idle"`, and $$u(h(x))$$ means `nextDisplay("idle")`, which returns `"idle"`.

Keeping steps in sync means $$u(h(x))=h(t(x))$$: translate and take a display step, or take a machine step and translate. If $$x$$ is fixed, then $$t(x)=x$$, so $$u(h(x))=h(x)$$. That's the same story as `"rest"` becoming `"idle"`, written for any pair of systems whose translation preserves steps.

### What about three steps?

Our washing machine returns from `"wash"` to `"wash"` after three steps. Its translation, `"busy"`, also returns to `"busy"` after three display steps. More generally, if $$t^3(x)=x$$, keeping the steps in sync tells us that $$u^3(h(x))=h(x)$$.

But notice the twist: the display didn't need three steps to return. It was already fixed after **one**. Translating can erase distinctions: `"wash"`, `"rinse"`, and `"spin"` all become `"busy"`. Returning after three steps is preserved, but having *three as the smallest positive number of steps* need not be.

## Turn a property into a map

Imagine a three-state cycle with one step around the circle. A structure-preserving map from that cycle to $$(X,t)$$ is determined by the image of one state, and that image must satisfy $$t^3(x)=x$$. Conversely, every state satisfying that equation gives such a map. It may have least period one or three.

### Translated for humans

Imagine a clock with just three positions: `1` goes to `2`, `2` goes to `3`, and `3` goes back to `1`. Let's call the clock's one-step map `tick`. We want a function from those positions to our washing-machine states that **keeps steps in sync**. In other words, moving the clock once and then translating must give the same answer as translating first and taking one machine step.

Let's choose `"wash"` as the result for `1`. The map's *image* of `1` is just that result, `"wash"`. We don't get to choose the other results independently: to keep steps in sync, `2` must go to `"rinse"`, and `3` must go to `"spin"`. One more machine step takes `"spin"` back to `"wash"`, just as the clock takes `3` back to `1`. The two loops fit.

<figure>
  <img src="{{ '/images/three-cycle-machine-map.svg' | relative_url }}" alt="An inner triangle shows the clock's tick map cycling through 1, 2, and 3; an outer triangle shows the machine's busy cycle wash, rinse, spin. Corresponding vertices map to each other in both directions. Each clock tick corresponds to a machine step, including the return from 3 to 1 and spin to wash. Another valid clock-to-machine map sends all three positions to rest, since rest stays unchanged.">
</figure>

For these three **busy states**, we can also go the other way: `"wash"` maps to `1`, `"rinse"` to `2`, and `"spin"` to `3`. But we can't extend that step-preserving map to the *whole* machine, because `"rest"` stays put while none of the clock positions does. Whichever clock position we chose for `"rest"`, a clock tick would move away from it.

That last return step is the check behind $$t^3(x)=x$$: starting at your chosen machine state $$x$$, three machine steps must bring you back to it. If they do, you can make a map **from the clock to the machine** by sending `1` to $$x$$, `2` to the state after one step, and `3` to the state after two. If they don't, the clock's return from `3` to `1` can't match a machine step, so that choice of $$x$$ can't give a structure-preserving map.

The three results don't have to be different. In the clock-to-machine direction, we could send `1`, `2`, and `3` *all* to `"rest"`: every step stays at `"rest"`, including the third. It returns after three steps, even though its **least period**, the first positive number of steps that returns it, is one. `"wash"` has least period three.

For a programmer, here's the same check. This uses `MachineState`, `nextMachine`, `Light`, and `flip` from above:

```ts
type ClockPosition = 1 | 2 | 3;

function mapThreeCycle<State extends string>(
  nextState: (state: State) => State,
  startingState: State,
): Record<ClockPosition, State> | null {
  // The chosen starting state determines the next two results.
  const afterOneStep = nextState(startingState);
  const afterTwoSteps = nextState(afterOneStep);
  const afterThreeSteps = nextState(afterTwoSteps);

  // The loop's final arrow must return to the chosen starting state.
  if (afterThreeSteps !== startingState) return null;

  return {
    1: startingState,
    2: afterOneStep,
    3: afterTwoSteps,
  };
}

const machineStep = (state: MachineState): MachineState => nextMachine[state];

mapThreeCycle(machineStep, "wash");
// { 1: "wash", 2: "rinse", 3: "spin" }

mapThreeCycle(machineStep, "rest");
// { 1: "rest", 2: "rest", 3: "rest" }

mapThreeCycle<Light>(flip, "off");
// null: three flips from "off" end at "on", not "off"
```

`null` means that starting state doesn't produce a map that keeps the steps in sync. The light switch's two-state cycle demonstrates why the return check matters: after three flips it hasn't returned to its starting state.

This is **objectification**: build a small structured object so that maps out of it pick out the things we're interested in. A one-state fixed system detects fixed points (its only state stays put, so a step-preserving map can send it only to a state that also stays put, like `"rest"` in our washing machine; every such state gives a map). A three-cycle detects states returning after three steps. The shape does some of the asking for us.
