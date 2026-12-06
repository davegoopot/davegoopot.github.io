---
layout: post
title: "Simple Code Rules from Glenn Vanderburg's Real Software Engineering Talk"
categories: development
tags: software-engineering, Glenn Vanderburg, agile, talks
---

I watched [Glenn Vanderburg's "Real Software Engineering" talk](https://www.youtube.com/watch?v=IxkEOrOV4iU) recently — it's a talk he originally gave as the opening keynote at Lone Star Ruby Conference 2010. His central message is that the "software engineering" we were taught doesn't work, because its authors misunderstood two things: software and engineering.

What I took away as the practical core of the talk, the part I want to keep in my head as I code, is a small set of simple rules and principles for keeping code understandable and maintainable. I'm writing them down here so I don't forget them.

## Two Rules

**R1: Short Methods.** Keep methods short. A long method is doing too much, hides its intent, and is hard to test or reuse.

**R2: Few Methods per Class.** Keep the number of methods per class small. A class with too many methods is collecting responsibilities that belong elsewhere.

## Three Principles

**P1: Do One Thing.** Each method, and each class, should do one thing. If you have to use "and" to describe what something does, it's a candidate for splitting.

**P2: DRY.** Don't Repeat Yourself. Every piece of knowledge in a system should have a single, unambiguous representation. Duplication is a risk: when the rules change, copies drift apart.

**P3: Uniform Level of Abstraction.** All the code in a method should operate at one level of abstraction. When a method mixes high-level intent with low-level detail, readers have to keep switching gears, and the method is probably doing more than one thing.

## Why These Matter

These rules and principles reinforce each other. A method that does one thing (P1) is usually short (R1), stays at one level of abstraction (P3), and is small enough that duplication becomes obvious and worth removing (P2). Apply them at class level and you get classes with a handful of focused methods (R2).

They also line up with Vanderburg's capsule definition of engineering in the talk: the set of practices and techniques that have been determined to work reliably through experience. These are working-programmer rules — simple, practical, and proven — which is exactly the kind of engineering he argues software needs, especially for those of us early in our careers.

## Links

- [The talk on YouTube](https://www.youtube.com/watch?v=IxkEOrOV4iU)
- [Glenn's expanded essay series on the talk](https://vanderburg.org/blog/series/real-software-engineering/)
