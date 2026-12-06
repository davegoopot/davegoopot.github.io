---
layout: post
title: "Simple Code Rules from Glenn Vanderburg's Real Software Engineering Talk"
categories: development
tags: software-engineering, Glenn Vanderburg, agile, talks
---

From [Glenn Vanderburg's "Real Software Engineering" talk](https://www.youtube.com/watch?v=IxkEOrOV4iU):


## Two Rules

**R1: Short Methods.** Keep methods short. A long method is doing too much, hides its intent, and is hard to test or reuse.

**R2: Few Methods per Class.** Keep the number of methods per class small. A class with too many methods is collecting responsibilities that belong elsewhere.

## Three Principles

**P1: Do One Thing.** Each method, and each class, should do one thing. If you have to use "and" to describe what something does, it's a candidate for splitting.

**P2: DRY.** Don't Repeat Yourself. Every piece of knowledge in a system should have a single, unambiguous representation. Duplication is a risk: when the rules change, copies drift apart.

**P3: Uniform Level of Abstraction.** All the code in a method should operate at one level of abstraction. When a method mixes high-level intent with low-level detail, readers have to keep switching gears, and the method is probably doing more than one thing.

