ReligionAI is designed to keep its primary data and processing on the local computer.

## Local Data

Potentially sensitive information may exist in:

```text
journals/
memory/
history/
ideas/
embeddings/
```

These directories should be treated as local application data.

## Backups

Important files should be backed up before:

* Retraining the neural network
* Changing the corpus
* Rebuilding embeddings
* Performing major software updates
* Changing the memory system

## Model Files

Large model files should be backed up separately if they are difficult to reproduce.

## Internet Access

The local-first architecture is intended to minimize runtime internet access. Users should verify their own firewall/network configuration if strict network isolation is required.

## Git

Do not automatically commit:

* Personal journal content
* Private analysis
* Large model files
* Sensitive configuration
* API keys
* Private credentials

A `.gitignore` file should be used to prevent accidental commits.

## Privacy Principle

Local processing reduces the need to transmit the project's corpus and generated journal to external services, but local software security remains the responsibility of the computer and operating system.