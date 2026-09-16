ReligionAI includes a custom neural network designed to provide structured analytical scores.

## Why a Custom Neural Network?

The Ollama LLM and the custom neural network have different responsibilities.

### Ollama

Handles language-oriented tasks such as:

* Interpretation
* Explanation
* Reflection
* Journal generation
* Summarization

### Custom Neural Network

Handles numerical analysis such as:

* Category scoring
* Consistent output dimensions
* Score history
* Numerical pattern detection

## Training Pipeline

```text
Religious Text
      ↓
Embedding
      ↓
Training Label
      ↓
Custom Neural Network
      ↓
Prediction
      ↓
Validation
```

## Training Labels

A neural network requires a training signal.

Possible label sources include:

### Human Labels

A researcher manually assigns scores to selected passages.

Advantages:

* Explicit methodology
* Human-controlled labels

Disadvantages:

* Time-consuming
* Subjective

### Weak Labels

Rules or linguistic signals are used to create approximate labels.

Advantages:

* Easy to generate
* Can produce large datasets

Disadvantages:

* Can encode the assumptions of the rules
* May produce noisy labels

### Local LLM Labels

A local LLM can classify passages using a fixed structured prompt.

Advantages:

* Scalable
* Can provide richer semantic labeling

Disadvantages:

* The labels inherit the LLM's behavior
* They are not independent ground truth

## Recommended Research Practice

The training method should be recorded.

For every trained neural-network version, record:

```text
training dataset
labeling method
embedding model
network architecture
training parameters
date trained
validation results
```

## Model Versions

Trained models should be versioned.

For example:

```text
nn_model_v001
nn_model_v002
nn_model_v003
```

This allows score changes to be traced back to model changes.

## Validation

Training performance alone is insufficient.

A separate validation dataset should be used when possible.

The validation data should not simply duplicate the training examples.

## Reproducibility

Training should record enough information to reproduce the model.

This includes:

* Random seed
* Dataset version
* Model version
* Hyperparameters
* Number of epochs
* Batch size
* Learning rate
* Loss function