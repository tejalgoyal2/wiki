---
title: Container With Most Water
aliases: [most water]
type: puzzle
track: llm-rag
description: "Pick two vertical bars from a row of bars so that the water held between them is as large as possible. LeetCode 11."
leetcode: https://leetcode.com/problems/container-with-most-water/
pattern: two-pointers
difficulty: medium
created: 2026-11-28
updated: 2026-11-28
---

## The problem

You get a list of heights. Picture each height as a vertical wall standing on a flat floor, one unit apart from its
neighbours. Choose any two walls. Together with the floor they form an open container, and the water it can hold is
the distance between the walls times the **shorter** of the two heights (water spills over the lower wall). Return the
largest amount of water any pair can hold. The walls have no thickness and you may not tilt the container.

Example: heights `[1, 8, 6, 2, 5, 4, 8, 3, 7]` gives `49`. The walls of height 8 (position 1) and 7 (position 8) are
7 apart, and the shorter is 7, so 7 x 7 = 49.

What matters: the list has between 2 and 100,000 heights. Checking every pair is about five billion pairs, far too
slow. ([on LeetCode](https://leetcode.com/problems/container-with-most-water/))

## Think about

- Start with the two outermost walls. They are as far apart as possible. What is the only way a different pair
  could beat them?
- If you must give up one of the two outer walls, which one, the taller or the shorter? What does the shorter wall
  limit, no matter which partner it gets?
- How many steps can the two ends take before they meet?

> [!tip]- Hint
> Put one index at each end and record the area. The shorter wall caps the area for every partner that is closer, so
> that wall can never do better than now. Move the index of the shorter wall inward and repeat.

## Solution

Arrives on the next lesson day.
