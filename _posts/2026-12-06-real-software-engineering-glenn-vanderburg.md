---
layout: post
title: "Simple Rules from Glenn Vanderburg's Real Software Engineering Talk"
categories: development
tags: software-engineering, Glenn Vanderburg, agile, talks
---

I watched [Glenn Vanderburg's "Real Software Engineering" talk](https://www.youtube.com/watch?v=IxkEOrOV4iU) recently and wanted to write down the key points while they were fresh in my mind. It's a talk he originally gave as the opening keynote at Lone Star Ruby Conference 2010, and his central message is: the "software engineering" we were taught doesn't work, because its authors misunderstood two things — software and engineering.

The talk isn't literally a list of coding rules, but it does land on a handful of simple principles that are worth keeping in your head as a developer, especially early in your career. Here they are as I heard them.

## 1. Engineering is what works

Vanderburg's capsule definition of engineering, independent of any discipline, is:

> The set of practices and techniques that have been determined to work reliably through experience.

In every other field, "engineering" is reserved for methods that work. In software, we spent decades calling things "engineering" that didn't reliably control costs or produce quality software. That's the problem he sets out to fix.

## 2. Test as you design, not after

He digs out the proceedings of the first NATO Software Engineering Conference (Garmisch, 1968), where Alan Perlis summarized the three things everyone agreed on. The first: a software system is best designed if testing is interlaced with the designing, instead of being done after it. Vanderburg points out this is essentially unit testing, mocking, and iterative development — worked out in 1968.

For a junior developer: don't write a pile of code and then think about testing. Write the tests alongside the design.

## 3. Iterate until the model becomes the system

Perlis's third point: through successive repetitions of interlaced testing and design, the model ultimately becomes the software system itself, with the simulation controlling where you go next. Start with something simple that stands in for the real thing, and replace it piece by piece with deeper, more detailed modules until there's nothing left to replace.

## 4. Beware solutions that are simple, neat, and wrong

He quotes H. L. Mencken:

> For every complex problem there is a solution that is simple, neat, and wrong.

His example is waterfall. Winston Royce's 1970 paper never actually recommended waterfall — it described it and called it "risky and invites failure", but a diagram on page two got skimmed, quoted, and turned into an industry standard for decades. People like simple solutions, hear terms, and map them onto things they already think they understand. When a process or pattern seems obviously right and simple, be suspicious.

## 5. Use empirical process control, not defined process control

Later "software engineering" inherited waterfall's attachment to the defined process model — every piece of work completely understood in advance, the process started and run to completion with the same results every time. But software development is complex and incompletely understood, so it needs empirical process control: frequent inspection and adaptation. This is exactly what disciplined Agile methods do, which is why Vanderburg argues that Agile, far from being "anti-engineering", is actually the best of engineering principles applied to software.

## Links

- [The talk on YouTube](https://www.youtube.com/watch?v=IxkEOrOV4iU)
- [Glenn's expanded essay series on the talk](https://vanderburg.org/blog/series/real-software-engineering/)
