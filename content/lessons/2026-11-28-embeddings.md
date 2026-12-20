---
title: "#10 · Embeddings"
type: lesson
lesson: 10
track: llm-rag
description: What a vector means, why similar meaning gives nearby vectors, and how cosine similarity, dot product and Euclidean distance differ. You build a small search engine on top.
puzzle: container-with-most-water
market_word: Dart
requires: [token, context-window]
sources:
  - https://arxiv.org/abs/1301.3781
  - https://arxiv.org/abs/1908.10084
  - https://arxiv.org/abs/1603.09320
  - https://docs.anthropic.com/en/docs/build-with-claude/embeddings
  - https://dart.dev/language
created: 2026-11-28
updated: 2026-11-28
---

> [!abstract] Today
> Learn what an [[embedding|embedding]] is, how three ways of comparing vectors differ, and build a tiny search engine
> from scratch. About 25 minutes: warm-up, lesson, puzzle.

## Warm-up

> [!question]- `g = (n for n in range(3))`; `list(g)`; `list(g)`. What are the two results, and why?
> `[0, 1, 2]` and then `[]`. The first call consumed the generator and the second finds it finished. From [[2026-11-21-iterators-and-generators|#8 · Iterators and generators]]. Link to today: a search over a million vectors should stream through them like a generator, not build a million-item list first.

> [!question]- Why does a BPE tokenizer never meet an "unknown word"?
> It can always fall back to smaller pieces, down to single characters or bytes, which are all in the vocabulary. A new word is split into known pieces. From [[2026-11-17-tokens|#4 · Tokens and context windows]]. Link to today: an embedding model reads those same tokens, so a typo still gets a vector.

> [!question]- After a script finishes, which runs first: a `setTimeout(fn, 0)` callback or a `.then` callback? Why?
> The `.then` callback. It is a microtask, and all microtasks run as soon as the current task ends, before the loop takes the next task. From [[2026-11-11-event-loop|#1 · The event loop]]. Link to today: calling an embedding API is an `await`, so embedding a thousand documents one by one is slow, and you batch them.

## The idea

A computer cannot compare meaning. It can compare numbers. An embedding is the bridge: a model reads a piece of
text and returns a list of numbers, a **vector**, such that texts with similar meaning get vectors that sit close
together.

Picture a map. A city has two numbers, latitude and longitude, and cities that are near each other in the world are
near each other on the map. Now imagine a map with 768 axes instead of two, where the "cities" are sentences. Nobody
labels the axes. The model learns a layout in which "reset my password" lands next to "I forgot my login" and far from
"shipping times to Canada".

Two things make this useful:

1. **Fixed length.** A one-word query and a ten-page document both become a vector of the same length. You can compare
   any two.
2. **Distance is cheap.** Comparing two vectors is arithmetic. Asking "which of these million documents is closest in
   meaning to this question?" becomes "which of a million vectors is nearest to this one?"

That is the whole trick behind semantic search, recommendations, duplicate detection and the retrieval half of
retrieval-augmented generation. You do not need to know how the model was trained to use it well. You do need to know
what the numbers can and cannot tell you.

## How it really works

### Where the vector comes from

An embedding model is a neural network. The text is cut into [[token|tokens]], the network processes them, and the
output is pooled into one vector. The common sizes are 384, 768, 1,024 and 1,536 numbers. Every input gets the same
size.

Old word models such as [word2vec](https://arxiv.org/abs/1301.3781) learned that words used in similar contexts
should get similar vectors. Modern sentence models are trained with **contrastive learning**: show the model pairs
that belong together (a question and the passage that answers it, two paraphrases) and pairs that do not, and push
the first kind close and the second kind apart. [Sentence-BERT](https://arxiv.org/abs/1908.10084) made this the
standard recipe.

No single number in the vector has a name. You cannot say "dimension 41 is about cooking". The meaning is in the
pattern across all of them, and the layout is different for every model. This gives the first rule you must never
break: **vectors from different models cannot be compared.** Switch models and you re-embed everything.

### Three ways to compare two vectors

Given a query vector `q` and a document vector `d`:

| Measure | Formula idea | Sees direction | Sees length | Better when |
|---|---|---|---|---|
| Dot product | multiply position by position, add up | yes | yes | length carries meaning (popularity) |
| Cosine similarity | dot product divided by both lengths | yes | no | comparing meaning, which most text models are built for |
| Euclidean distance | straight-line distance between the end points | yes | yes | clustering, k-means |

Run this and predict the numbers before you read the comments:

```py run
import math

def dot(a, b): return sum(x * y for x, y in zip(a, b))
def norm(a): return math.sqrt(dot(a, a))
def cos(a, b): return dot(a, b) / (norm(a) * norm(b))
def euc(a, b): return math.sqrt(sum((x - y) ** 2 for x, y in zip(a, b)))

q = [1.0, 2.0]
d1 = [2.0, 4.0]    # same direction as q, twice as long
d2 = [3.0, 1.0]    # a different direction

print(round(dot(q, d1), 2), round(cos(q, d1), 3), round(euc(q, d1), 3))   # 10.0 1.0 2.236
print(round(dot(q, d2), 2), round(cos(q, d2), 3), round(euc(q, d2), 3))   # 5.0 0.707 2.236
```

Look at the Euclidean column. Both documents are exactly 2.236 away from the query, so Euclidean distance cannot
tell them apart, yet `d1` points the same way as `q` and `d2` does not. Cosine similarity separates them cleanly: 1.0
against 0.707. The dot product also prefers `d1`, but partly because `d1` is longer.

This is why [[cosine-similarity|cosine similarity]] is the usual choice for text. A long document and a short one
about the same thing should both score high. Length mostly reflects how much was written, not what it is about.

### The normalisation shortcut

Scale every vector to length 1 and the three measures stop disagreeing. For unit vectors:

- cosine similarity equals the dot product (the lengths in the formula are 1);
- squared Euclidean distance equals `2 - 2 * cosine`, so ranking by smallest distance is the same as ranking by
  largest cosine.

```py run
import math

def dot(a, b): return sum(x * y for x, y in zip(a, b))
def norm(a): return math.sqrt(dot(a, a))
def cos(a, b): return dot(a, b) / (norm(a) * norm(b))
def euc(a, b): return math.sqrt(sum((x - y) ** 2 for x, y in zip(a, b)))
def unit(a):
    n = norm(a)
    return [x / n for x in a]

u, v = unit([3.0, 4.0]), unit([1.0, 7.0])
print(round(cos(u, v), 4), round(dot(u, v), 4))        # 0.8768 0.8768
print(round(euc(u, v) ** 2, 4), round(2 - 2 * cos(u, v), 4))   # 0.2464 0.2464
```

Many embedding models already return unit-length vectors, and many vector stores normalise on insert. Then the
fastest measure, the plain dot product, gives the answer you wanted from cosine. Check your model's documentation
before you rely on it: if the vectors are not normalised, dot product and cosine will rank differently.

### Searching a million vectors

The simple method is **brute force**: compute the score against every stored vector and keep the best k. For `n`
vectors of `d` dimensions that costs O(n * d). A million 768-dimensional vectors is about 770 million multiplications
per query. A laptop does that in a fraction of a second, so for up to a few hundred thousand vectors, brute force is
a sensible default.

Beyond that you use **approximate nearest neighbour** (ANN) search. An index such as HNSW
([the paper](https://arxiv.org/abs/1603.09320)) builds a layered graph of links between nearby vectors. A query
starts at the top, hops towards the query through the graph, and examines only a few hundred vectors instead of a
million. The price is **recall**: sometimes the true nearest neighbour is missed. You tune the trade-off between
speed and recall, and you measure it on your own data.

```mermaid
flowchart LR
    A["documents"] --> B["split into chunks"]
    B --> C["embedding model"]
    C --> D[("vector index")]
    Q["user question"] --> E["same embedding model"]
    E --> F["nearest k vectors"]
    D --> F
    F --> G["top chunks go to the LLM or the user"]
```

The left half runs once, when you add documents. The right half runs on every query. The question and the documents
must go through the **same** model.

### Chunking

A model has a token limit, and one vector for a whole book is a blur of everything in it. So you split documents into
**chunks**, commonly a few hundred tokens each, often with a little overlap, and embed each chunk. Small chunks are
precise but lose surrounding context. Large chunks keep context but dilute the vector. There is no universal best
size. Try two or three on real questions and look at what comes back. The chunks you retrieve must also fit in the
[[context-window|context window]] of the model that reads them.

## Example

Let's build the pipeline end to end with no libraries. To keep it runnable anywhere, our "embedding model" is a crude
stand-in: it counts three-letter pieces of the text (character trigrams) into 256 buckets and normalises the result.
It is not a trained model, and that is the point of the example.

```py run
import math, zlib

DIM = 256

def embed(text):
    t = " " + text.lower() + " "
    v = [0.0] * DIM
    for i in range(len(t) - 2):
        v[zlib.crc32(t[i:i + 3].encode()) % DIM] += 1
    n = math.sqrt(sum(x * x for x in v))
    return [x / n for x in v]

def dot(a, b): return sum(x * y for x, y in zip(a, b))

docs = [
    "reset your password",
    "how to change a password",
    "password reset email not arriving",
    "shipping times to canada",
    "track my parcel delivery",
    "refund policy for returns",
]
index = [(d, embed(d)) for d in docs]

def search(q, k=3):
    qv = embed(q)
    scored = sorted(((dot(qv, v), d) for d, v in index), reverse=True)[:k]
    for score, d in scored:
        print(f"{score:.2f}  {d}")

search("forgot my password")
# 0.49  reset your password
# 0.44  track my parcel delivery
# 0.38  password reset email not arriving
print()
search("where is my package")
# 0.28  how to change a password
# 0.27  track my parcel delivery
# 0.25  reset your password
```

Read the results with care. The search found "reset your password" for "forgot my password" because the two share
letter patterns, not because it understands anything. The second query is the failure: "package" and "parcel" mean
the same thing, but they share almost no trigrams, so the right answer comes second and a password page comes first.
The hash trick sees spelling, not meaning.

A trained model has seen enough text to know that "package" and "parcel" appear in the same kinds of sentences, so it
places them close. Swapping it in changes one function, `embed`. Everything else, the index, the dot product, the
top-k, stays as it is. That is how real systems are structured: the model is a replaceable part, and the search
around it is plain code.

## Traps

- **Mixing models or versions.** Embed documents with one model and queries with another and every score is
  meaningless. Store the model name next to your vectors and re-embed when you upgrade.
- **Reading scores as probabilities.** A cosine of 0.8 is not "80% sure". Scales differ between models, and a score
  that is excellent for one model is mediocre for another. Compare scores only within one model, and pick a cut-off
  by looking at your own examples.
- **Believing it understands negation or numbers.** "The policy covers flood damage" and "the policy does not cover
  flood damage" are often near neighbours. Neither are "invoice 4417" and "invoice 4471" apart. Exact identifiers need
  keyword search.
- **Pure vector search for everything.** Production systems often combine vector search with keyword scoring such as
  BM25, then merge the two ranked lists. This is called hybrid search, and it covers the exact-match cases that
  embeddings blur.
- **One giant chunk.** Embedding a whole page produces a vector that matches nothing in particular. Split it.
- **Asymmetric models used symmetrically.** Some models expect a prefix such as "query:" or "passage:", or have
  separate query and document modes. Skipping it quietly lowers quality.

## How interviews ask it

> [!question]- "How would you build semantic search over 100,000 support articles?"
> Split each article into chunks of a few hundred tokens with a little overlap. Embed every chunk once with one
> model and store the vectors, the chunk text and the model name. At query time embed the question with the same
> model and return the top k chunks by cosine similarity. At 100,000 articles brute force is fast enough, so I would
> start there and add an ANN index only if latency requires it. Then I would build 30 to 50 real questions with known
> answers and measure recall at k, and try hybrid search if exact terms such as product codes get missed.

> [!question]- "Cosine similarity, dot product or Euclidean distance: which one, and why?"
> For text embeddings, cosine similarity, because meaning lives in the direction and length mostly reflects how much
> text there was. If the vectors are already normalised to length 1, the three rank results identically, so I would use
> the dot product because it is the cheapest. I would pick the plain dot product only when length is meaningful, for
> example a recommender where a larger vector means a more popular item.

> [!question]- "Your search returns results that are on topic but not the answer. What do you try?"
> First look at the chunks: too large dilutes them, too small strips context. Then check the query: short questions
> embed poorly, and rewriting them into a fuller sentence can help. Then add keyword search for exact terms and
> rerank the top 20 with a stronger model. Finally check that queries and documents use the same model and prefixes.
> I would change one thing at a time and measure each on a fixed question set.

## Build it

Take the code above and make three changes. First, add a `chunk(text, size, overlap)` function that splits a long
string into overlapping pieces of `size` words, and embed each piece. Second, change `search` to return the top k
without sorting everything: use `heapq.nlargest(k, ...)`, which keeps only k items in memory (O(n log k) instead of
O(n log n)). Third, write five queries with the answer you expect, and print how many come back in the top 3. That
tiny test set is the habit that matters most: every change to chunk size or model is judged by it.

## Check yourself

> [!question]- Why must the query and the documents be embedded with the same model?
> Each model defines its own space. The same coordinates mean different things in another model, so distances between vectors from two models are meaningless.

> [!question]- Two documents are the same distance from the query by Euclidean distance. Can their cosine scores differ?
> Yes. Euclidean distance mixes direction and length, while cosine looks only at direction. In the example above, `d1` and `d2` are both 2.236 from `q`, but their cosines are 1.0 and 0.707.

> [!question]- Why is approximate nearest neighbour search used instead of brute force, and what does it cost you?
> Brute force scores every vector, O(n * d) per query, which gets slow in the millions. An ANN index such as HNSW examines only a small part of the data. The cost is recall: it can miss the true nearest neighbour, so you measure recall on your own data.

## Puzzle

Today: [[container-with-most-water|Container With Most Water]], another [[two-pointers|two pointer]] puzzle, and a good one to think about while the idea of "distance between two things" is fresh. Yesterday's [[3sum|3Sum]] now has its solution.

## Market word: Dart

In 16 of 1,075 Canadian entry-level job posts in the last gap report (week to 2026-11-23). [[dart-language|Dart]] is a typed, garbage-collected language that you meet almost only through Flutter, a toolkit that builds mobile, web and desktop apps from one code base. Posts that list it usually want a mobile or cross-platform developer. It connects to what you know: Dart runs on the same single-thread, event-loop and `async`/`await` model as JavaScript, so [[2026-11-11-event-loop|lesson 1]] already taught you how it schedules work. It also links to today, because Flutter apps often call embedding and search APIs over HTTP, where the same `await` rule applies: embed in batches, not one text at a time.
