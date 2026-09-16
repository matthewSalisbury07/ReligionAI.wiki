# Configuration

ReligionAI keeps its major configuration values centralized so the system can be moved between computers and adjusted without rewriting the core logic.

## Model Configuration

The local embedding model is configured through:

```python
MODEL_NAME = "./local_model"
```

The Ollama model is configured separately.

Example:

```python
OLLAMA_MODEL = "llama3:8b"
```

The Ollama model must already be installed locally before offline operation.

## File Locations

Important project paths include:

```text
data/texts/
embeddings/embeddings.json
journals/myJournal.txt
memory/daily_summary.txt
history/scores.json
ideas/idea_graph.json
```

## Corpus Configuration

The text corpus is read from:

```text
data/texts/
```

Every `.txt` file in this directory can be considered part of the analysis corpus.

## Journal Configuration

The permanent journal is:

```text
journals/myJournal.txt
```

This file is append-only.

The daily summary is:

```text
memory/daily_summary.txt
```

This file may be replaced at the end of a daily learning cycle.

## Summary Influence

The previous daily summary is intentionally limited to:

```text
5%
```

This value exists specifically to prevent the system from becoming increasingly dominated by its own previous outputs.

## Retrieval Configuration

The number of passages retrieved for analysis can be configured using a `top_k` value.

Example:

```python
top_k = 5
```

Increasing this value provides more source material but may increase processing time and model context usage.

## Score Configuration

Scores are normalized to:

```text
-100% to +100%
```

The implementation should keep this range consistent throughout the project.

## Configuration Philosophy

Configuration should remain separate from generated data.

Generated files should not be treated as configuration.

This makes it easier to:

* Back up the project
* Move it to another computer
* Rebuild embeddings
* Retrain the neural network
* Change the Ollama model
* Change the corpus
* Reset analytical history