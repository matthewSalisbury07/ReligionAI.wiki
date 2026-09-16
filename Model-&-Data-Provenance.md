Reproducibility requires knowing exactly what information and models produced a result.

## Religious Text Provenance

The project should document each corpus file.

Recommended metadata includes:

```text
filename
religious tradition
text title
edition/version
language
translation
source
date obtained
modifications
```

## Text Integrity

The project should avoid silently modifying source texts.

If a text requires preprocessing, the preprocessing method should be documented.

## Embedding Model

Record:

```text
model name
model version
source
vector dimensions
tokenizer
date installed
```

## Ollama Model

Record:

```text
model name
model version/tag
date installed
configuration
```

## Neural Network

Record:

```text
architecture
input dimensions
output dimensions
training dataset
label-generation method
training parameters
model version
```

## Why This Matters

Two computers can run the same Python code and produce different results if they use different:

* Models
* Model versions
* Text editions
* Training data
* Configuration
* Random seeds

Therefore model and data provenance should be considered part of the experiment.