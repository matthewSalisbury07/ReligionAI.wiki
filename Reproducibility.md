ReligionAI should be capable of being rebuilt and tested on another compatible computer.

## Reproduction Package

A reproducible installation should contain:

```text
Source Code
    +
requirements
    +
configuration
    +
model information
    +
neural-network weights
    +
religious-text corpus
    +
documented versions
```

The repository does not necessarily need to contain copyrighted religious texts or large model files.

Instead, their provenance and installation procedure should be documented.

## Reproduction Procedure

```text
1. Install Python
2. Create virtual environment
3. Install dependencies
4. Install Ollama
5. Install required Ollama model
6. Install/copy local embedding model
7. Add authorized text corpus
8. Train or copy NN model
9. Build embeddings
10. Run ReligionAI
```

## Experimental Reproduction

To reproduce a specific experiment, record:

* Corpus version
* Embedding model
* Ollama model
* Neural-network version
* Configuration
* Random seed
* Date
* Software versions

## Determinism

LLM-generated text may not be perfectly reproducible even when the same inputs are supplied.

Therefore exact journal wording should not necessarily be expected to remain identical.

Numerical experiments should be made as reproducible as practical through fixed configurations and recorded model versions.