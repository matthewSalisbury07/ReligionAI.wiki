This page contains common problems and diagnostic approaches.

## `ModuleNotFoundError: No module named 'transformers'`

This means the Python environment running ReligionAI does not have the Transformers package installed.

First verify that the intended virtual environment is active.

Example:

```text
.venv
```

Then install the project's dependencies.

## Ollama Model Not Found

If the configured Ollama model is unavailable, the application cannot generate its LLM output.

Verify that the configured model exists locally.

The model name in the Python configuration must match the installed Ollama model.

## Local Embedding Model Not Found

If:

```text
./local_model
```

does not contain the required model files, Transformers cannot load the embedding model.

Verify that the complete model has been copied to the expected directory.

## CUDA / GPU Problems

PyTorch may fail to use the GPU because of:

* Incorrect PyTorch installation
* Driver problems
* CUDA compatibility
* Insufficient VRAM
* Incorrect device configuration

The system should have a CPU fallback where practical.

## Embedding Database Problems

If the embedding model changes, an existing embedding database may no longer be compatible.

In that situation, rebuild:

```text
embeddings/embeddings.json
```

## Corrupted Memory Files

Generated JSON files can become invalid if a process terminates while writing.

The implementation should use safe/atomic writes where possible.

Backups should be maintained for important historical data.

## Journal Problems

The permanent journal should always be opened in append mode.

The program should never replace:

```text
journals/myJournal.txt
```

when creating the daily summary.

## Daily Summary Problems

The daily summary is intentionally replaceable.

If the summary becomes corrupted, it can be restored from a backup if one exists.

The permanent journal should remain unaffected.

## Unexpected Score Changes

Large score changes can occur when:

* The embedding model changes
* The neural-network model changes
* Training data changes
* The retrieved passages change
* The Ollama model changes
* The scoring configuration changes

For this reason, model and dataset versions should be recorded with score history.