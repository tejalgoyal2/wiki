---
title: 3Sum
aliases: [three sum]
type: puzzle
track: ml
description: "Find every group of three numbers in a list that add up to zero, with no group repeated. LeetCode 15."
leetcode: https://leetcode.com/problems/3sum/
pattern: two-pointers
difficulty: medium
created: 2026-11-24
updated: 2026-11-24
---

## The problem

You get a list of whole numbers. Find every group of three numbers, taken from three different positions, that add
up to zero. Return the groups as lists. The same group of values must not appear twice, and the order of the groups
and of the numbers inside a group does not matter.

Example: `[-1, 0, 1, 2, -1, -4]` gives `[[-1, -1, 2], [-1, 0, 1]]`. The value `-1` appears twice in the input, so
`[-1, 0, 1]` could be built two ways, but it is reported once.

What matters: the list has between 3 and 3,000 numbers, and they can be negative, zero or positive. Trying every
triple is far too slow at that size. ([on LeetCode](https://leetcode.com/problems/3sum/))

## Think about

- If you fix the first number, what problem is left for the other two? Have you solved it before this week?
- Sorting costs [[big-o-notation|O(n log n)]]. What does it give you that makes the leftover problem easy?
- How do you stop the same group from appearing twice when the input has repeated values?

> [!tip]- Hint
> Sort the list. For each first number, run [[two-sum-ii|Two Sum II]] on the numbers to its right, with the target
> set to minus the first number. Skip a first number if it equals the one before it, and skip repeated values after
> you record a group.

## Solution

> [!success]- Open only after you have thought about it
> **Key idea:** fixing the first number turns the problem into [[two-sum-ii|Two Sum II]] on the sorted numbers to its
> right, with the target set to minus the first number. Sorting also puts equal values next to each other, so
> duplicates are easy to skip.
>
> **Pattern:** [[two-pointers|two pointers]], inside an outer loop.
>
> **Why brute force is too slow:** trying every triple is O(n³). For 3,000 numbers that is about 4.5 billion triples.
> Sorting plus one two-pointer sweep per first number is O(n²), about 9 million steps.
>
> **Steps:**
>
> 1. Sort the list.
> 2. For each position `i`, skip it if its value equals the previous one. Stop when `nums[i]` is above 0, because
>    three positive numbers cannot sum to zero.
> 3. Set `left = i + 1` and `right = n - 1`. If the sum is below zero, move `left` up. If above, move `right` down.
> 4. On a hit, record the group, move `left` up, and keep moving it while the value repeats.
>
> ```py run
> def three_sum(nums):
>     nums = sorted(nums)
>     out = []
>     for i in range(len(nums) - 2):
>         if i > 0 and nums[i] == nums[i - 1]:
>             continue
>         if nums[i] > 0:
>             break
>         left, right = i + 1, len(nums) - 1
>         while left < right:
>             total = nums[i] + nums[left] + nums[right]
>             if total < 0:
>                 left += 1
>             elif total > 0:
>                 right -= 1
>             else:
>                 out.append([nums[i], nums[left], nums[right]])
>                 left += 1
>                 while left < right and nums[left] == nums[left - 1]:
>                     left += 1
>     return out
>
> print(three_sum([-1, 0, 1, 2, -1, -4]))   # [[-1, -1, 2], [-1, 0, 1]]
> print(three_sum([0, 1, 1]))               # []
> print(three_sum([0, 0, 0]))               # [[0, 0, 0]]
> print(three_sum([-2, 0, 1, 1, 2]))        # [[-2, 0, 2], [-2, 1, 1]]
> ```
>
> **Time:** O(n²): sorting is O(n log n), then n sweeps of O(n). **Space:** O(1) beyond the output (and the sorted copy).
>
> **Where else it shows up:** 4Sum (one more outer loop, O(n³)), 3Sum Closest, and any "find k numbers that add up
> to a target" question. Container With Most Water, today's puzzle, uses the same two ends moving inward.
