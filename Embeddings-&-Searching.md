ReligionAI uses embeddings to convert text into numerical representations that can be compared mathematically.

## Basic Process

```text
Religious Text
      ↓
Tokenizer
      ↓
Embedding Model
      ↓
Numerical Vector
      ↓
Stored Locally
```

When ReligionAI receives an analytical query, the same embedding process is applied to the query.

The system then compares the query vector against the stored vectors.

## Cosine Similarity

The project uses cosine similarity to compare vectors.

Conceptually:

```text
Similarity =
vector A · vector B
-------------------
|A| × |B|
```

A higher similarity indicates that the vectors point in more similar directions.

## Retrieval

A query might conceptually be:

```text
judgment morality truth obedience fear mercy justice
```

The system embeds the query and searches the local embedding database.

The highest-scoring passages become the source material for the current analysis.

## Local Database

The generated embedding database is stored locally.

Example:

```text
embeddings/embeddings.json
```

The database contains the original text and its vector representation.

## Rebuilding Embeddings

Embeddings should be rebuilt when:

* New religious texts are added
* Existing texts are changed
* The embedding model is changed
* The embedding configuration changes

Old embeddings should not silently be mixed with vectors produced by an incompatible embedding model.

## Important Limitation

Semantic similarity is not the same as factual agreement.

A retrieved passage is selected because it is mathematically similar to the query according to the embedding model.

That does not mean the passage proves the query or agrees with it.