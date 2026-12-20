---
title: Cosine similarity
aliases: [cosine distance, cosine score]
type: concept
track: llm-rag
requires: [embedding]
description: A score from -1 to 1 for how closely two vectors point the same way, ignoring their lengths.
depth: solid
sources:
  - https://scikit-learn.org/stable/modules/metrics.html#cosine-similarity
  - https://arxiv.org/abs/1908.10084
created: 2026-11-28
updated: 2026-11-28
---

**Cosine similarity** is the cosine of the angle between two vectors. It is 1 when they point the same way, 0 when
they are at right angles, and -1 when they point opposite ways. It looks only at direction, never at length.

## How it works

The formula is the dot product divided by the product of the two lengths:

```
cos(a, b) = (a . b) / (|a| * |b|)
```

The dot product multiplies the numbers position by position and adds them. Dividing by the lengths removes size, so a
long document and a short one on the same topic can still score near 1. **Cosine distance** is `1 - cosine
similarity`, so small means close.

If every vector is scaled to length 1 (**normalised**), the lengths in the formula are 1 and cosine similarity equals
the plain dot product. Many vector stores normalise on insert for this reason: the dot product is the cheapest of the
three measures.

| Measure | Sees direction | Sees length | Larger means |
|---|---|---|---|
| Cosine similarity | yes | no | more alike |
| Dot product | yes | yes | more alike (and longer) |
| Euclidean distance | yes | yes | less alike |

## Example

```py run
import math

def cos(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))

print(round(cos([1, 2], [10, 20]), 3))   # 1.0   same direction, ten times longer
print(round(cos([1, 2], [2, 1]), 3))     # 0.8
print(round(cos([1, 0], [0, 1]), 3))     # 0.0   right angle
```

## Traps

- **Zero vectors.** The length is 0, so the formula divides by zero. Guard against empty inputs.
- **Reading the number as a percentage.** 0.8 is not "80% similar". Scores depend on the model; compare scores only
  against other scores from the same model.
- **Using it where length matters.** If a larger vector should count for more, as in some recommendation scores, use
  the dot product.

## Related

[[embedding|Embeddings]] are the vectors this compares. Lesson: [[2026-11-28-embeddings|#10 · Embeddings]].

## Check yourself

> [!question]- When do cosine similarity and dot product give the same ranking?
> When all vectors have the same length, for example after normalising them to length 1. Then the lengths in the
> cosine formula are constants and drop out of the ranking.

> [!question]- Why is cosine similarity of `[1, 2]` and `[10, 20]` equal to 1 while their Euclidean distance is large?
> They point the same way, and cosine ignores length. Euclidean distance measures the gap between the two end points,
> which is large because one vector is ten times longer.
