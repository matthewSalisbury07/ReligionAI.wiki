ReligionAI should be treated as an experimental computational research system.

## Research Question

The project explores how a locally operated AI system can analyze a controlled textual corpus and represent recurring concepts numerically and structurally.

## Separation of Layers

The system should distinguish between:

### Source

The religious texts supplied to the program.

### Retrieval

The passages selected by the embedding system.

### Model Interpretation

The language-model interpretation of those passages.

### Neural-Network Output

Numerical category predictions.

### Generated Reflection

The journal or summary produced by the LLM.

### Human Interpretation

Conclusions drawn by people examining the system's results.

These layers should not be treated as interchangeable.

## Experimental Variables

Results may change when any of the following changes:

* Corpus
* Translation
* Embedding model
* Ollama model
* Neural-network model
* Prompt
* Retrieval count
* Training data
* Random seed
* Scoring configuration

## Experimental Records

A useful experiment record contains:

```text
Experiment ID
Date
Corpus version
Embedding model
LLM model
NN model
Configuration
Query
Retrieved passages
Scores
Generated output
Observations
```

## Goal
The goal is not to make the system appear certain. The goal is to make the system's process understandable, repeatable, inspectable, and improvable.