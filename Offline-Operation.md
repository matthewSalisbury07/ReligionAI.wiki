ReligionAI is designed around a local-first operating model.

## Important Distinction

"Offline operation" does not mean that nothing ever needs the internet.

The internet may be required during initial setup to obtain:

* Python packages
* Ollama
* Ollama models
* Embedding models
* Other required dependencies

After everything required has been installed locally, normal analysis can operate without internet access.

## Offline Architecture

```text
                 INTERNET
                    │
          INITIAL INSTALL ONLY
                    │
                    ▼
          ┌──────────────────┐
          │ Local Computer   │
          │                  │
          │ Ollama           │
          │ LLM              │
          │ Embedding Model  │
          │ Python Packages  │
          │ Religious Texts  │
          │ Neural Network   │
          └──────────────────┘
                    │
                    ▼
              ReligionAI
```

## Runtime Principle

During normal operation, ReligionAI should obtain its information from:

* Local religious-text files
* Local embeddings
* Local neural-network models
* Local Ollama model
* Local project memory

It should not require web searches to perform its core analysis.

## Preparing a Computer for Offline Use

Before disconnecting from the internet, verify:

* Python is installed
* Dependencies are installed
* Ollama is installed
* Required Ollama model is available
* Embedding model is available locally
* Religious text files exist
* Neural-network model exists
* Project directories exist
* Required generated files can be created

## Testing Offline Mode

A useful test is:

1. Disconnect the computer from the internet.
2. Start Ollama.
3. Run ReligionAI.
4. Verify embeddings load.
5. Verify the LLM responds.
6. Verify scoring works.
7. Verify the journal is updated.
8. Verify the daily summary is generated.
9. Verify no network access is required.

## Reproducibility

An offline installation should be reproducible on another compatible computer using the same:

* Project source
* Dependency versions
* Models
* Corpus
* Neural-network weights
* Configuration