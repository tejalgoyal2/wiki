---
title: Embedding
aliases: [embeddings, embedding vector, embedding model, vector embedding]
type: concept
track: llm-rag
requires: [token]
description: A list of numbers that stands for a piece of text (or an image, or a user) so that similar meaning gives nearby lists.
depth: solid
sources:
  - https://arxiv.org/abs/1301.3781
  - https://arxiv.org/abs/1908.10084
  - https://docs.anthropic.com/en/docs/build-with-claude/embeddings
created: 2026-11-28
updated: 2026-11-28
---

An **embedding** is a fixed-length list of numbers, a vector, produced by a model for one input: a word, a sentence, a
document, an image. The model is trained so that inputs with similar meaning get vectors that are close together.
Meaning becomes geometry, and a computer can search geometry quickly.

## How it works

An **embedding model** is a neural network. Text is first cut into [[token|tokens]]; the network turns the tokens into
one vector, usually 384 to 3,072 numbers long. Every input gets a vector of the same length, whatever its own length.

The model learns from pairs. Early word models ([word2vec](https://arxiv.org/abs/1301.3781)) learned that words
used in similar contexts should have similar vectors. Modern sentence models are trained on pairs of texts known to
match (a question and its answer, two paraphrases) and pushed to place them close, while unrelated texts are pushed
apart. No single number has a meaning you can name. The meaning lives in the whole pattern.

To compare two vectors you use a distance or a similarity: [[cosine-similarity|cosine similarity]], dot product or
Euclidean distance. Most text models are built for cosine similarity.

Embeddings are the engine of semantic search and retrieval-augmented generation: embed every document once, embed the
query at search time, and return the documents whose vectors are nearest.

## Example

```py run
import math

vecs = {"cat": [0.9, 0.8, 0.1], "dog": [0.8, 0.6, 0.2], "car": [0.1, 0.1, 0.9]}

def cos(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))

print(round(cos(vecs["cat"], vecs["dog"]), 2))   # 0.99
print(round(cos(vecs["cat"], vecs["car"]), 2))   # 0.24
```

These three-number vectors are made up to show the idea. Real ones have hundreds of dimensions.

## Traps

- **Mixing models.** Vectors from two different embedding models live in different spaces. Never compare them, and
  re-embed everything if you change the model.
- **Long inputs.** Each model has a token limit, and one vector for a whole book blurs everything. Split long text first.
- **Assuming it understands negation or numbers.** "Not covered by insurance" and "covered by insurance" often get
  similar vectors.
- **No exact match.** Embeddings find similar meaning, not the exact part number. Pair them with keyword search.

## Related

[[cosine-similarity|Cosine similarity]] compares two embeddings. A [[context-window|context window]] limits how much
text one request can hold, which is why documents are embedded and searched in pieces. Lesson:
[[2026-11-28-embeddings|#10 · Embeddings]].

## Check yourself

> [!question]- Why must the query and the documents be embedded with the same model?
> Each model defines its own space. The same coordinates mean different things in another model, so distances between
> vectors from two models are meaningless.

> [!question]- Two sentences get a cosine similarity of 0.9. Does that prove they mean the same thing?
> No. It says the model places them close. The scale depends on the model, and opposites that use similar words can
> still score high. Check on examples from your own data.
