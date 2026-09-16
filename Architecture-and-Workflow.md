# ReligionAI Architecture

ReligionAI is composed of several cooperating systems rather than a single model.

## High-Level Architecture

                  Local Religious Texts
                         │
                         ▼
                ┌──────────────────┐
                │   Text Corpus    │
                │  data/texts/*.txt│
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │    Embeddings    │
                │  Local Embedding │
                │      Model       │
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │ Semantic Search  │
                │ / Idea Retrieval │
                └────────┬─────────┘
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
    ┌──────────────────┐    ┌──────────────────┐
    │   Custom Neural  │    │   Ollama Local   │
    │      Network     │    │       LLM        │
    └────────┬─────────┘    └────────┬─────────┘
             │                       │
             ▼                       ▼
       Category Scores        Journal / Ideas
             │                       │
             └───────────┬───────────┘
                         ▼
                ┌──────────────────┐
                │ Pattern Analysis │
                │ Contradictions   │
                │ Idea Connections  │
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │ Memory / Beliefs │
                └────────┬─────────┘
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
       Permanent Journal       Daily Summary
       myJournal.txt           daily_summary.txt

# Main Components

## 1. Religious Text Corpus

Location:


data/texts/


The project reads `.txt` files from this directory.

These files are the primary textual knowledge source.

The system can process multiple files, allowing the corpus to contain texts from different religious traditions.

The corpus is intentionally kept separate from the Python source code.

## 2. Embedding System

The embedding system converts text into numerical vectors.

Conceptually:

Text
 ↓
Tokenizer
 ↓
Local Embedding Model
 ↓
Vector


These vectors allow ReligionAI to compare the semantic similarity between a query and passages in the corpus.

The embedding database is stored locally.

Example location:


embeddings/embeddings.json


## 3. Semantic Retrieval

When ReligionAI needs material to analyze, it creates an embedding for its query.

It then compares that vector against stored text embeddings.

The highest-similarity passages are selected as relevant ideas.

This provides the local system with a mechanism for retrieving material from the religious-text corpus without requiring internet searches.

## 4. Ollama

Ollama provides the local language-model interface.

The LLM is responsible for tasks such as:

* Interpreting retrieved material
* Connecting ideas
* Producing structured reflections
* Generating journal text
* Creating summaries
* Describing possible contradictions

Example model configuration may use:

llama3:8b


The exact Ollama model can be changed through configuration.

## 5. Custom Neural Network

ReligionAI also contains a separate custom neural network.

The neural network is intended to transform text representations into structured analytical scores.

Conceptually:

Embedding
   ↓
Neural Network
   ↓
Category Outputs
   ↓
-100% to +100%


The custom network is separate from the Ollama language model.

Ollama generates and interprets language.

The custom neural network provides the project's numerical analytical layer.

## 6. Score History

Scores can be stored over time.

This allows ReligionAI to observe changes between runs.

Example:

Date        Fear     Certainty    Morality
------------------------------------------------
Day 1       12%       18%          31%
Day 2       19%       14%          35%
Day 3       8%        27%          41%


The values are analytical outputs, not objective measurements.

## 7. Pattern Detection

ReligionAI attempts to identify recurring concepts and relationships.

Examples include relationships involving:

fear → mortality
mortality → judgment
judgment → morality
morality → obedience
obedience → certainty
certainty → belief


The actual relationships are determined from the system's analysis rather than being treated as predetermined truths.

## 8. Idea Graph

The idea graph represents relationships between concepts.

A simplified example:


        Fear
         │
         ▼
     Mortality
       /   \
      ▼     ▼
 Judgment   Creator
    │          │
    ▼          ▼
 Morality   Certainty


As the project develops, the graph can record:

* Nodes
* Connections
* Connection strength
* Frequency
* Supporting passages
* Related concepts

## 9. Contradiction Detection

ReligionAI can compare current analytical output with previous structured information.

Potential contradictions may include:

* Different conclusions about the same concept
* Opposing score changes
* Conflicting ideas
* Statements that appear inconsistent
* Changes in the internal belief-state representation

A contradiction is treated as something to investigate, not automatically as proof that either statement is wrong.

## 10. Belief-State Representation

ReligionAI maintains an internal structured representation of its changing analytical state.

This is referred to as a belief state for convenience.

It does **not** mean the program has consciousness or personal beliefs.

The state can contain values such as:

fear
mortality
confusion
creator_belief
certainty
morality


These values can be updated after each analysis cycle.

# Daily Processing Workflow

A normal run follows this general sequence:


1. Start program
        ↓
2. Load previous daily summary
        ↓
3. Apply maximum 5% continuity influence
        ↓
4. Load/build religious-text embeddings
        ↓
5. Retrieve relevant ideas
        ↓
6. Analyze patterns
        ↓
7. Update idea connections
        ↓
8. Generate journal draft
        ↓
9. Detect contradictions
        ↓
10. Calculate neural-network scores
        ↓
11. Update belief-state representation
        ↓
12. Append journal entry permanently
        ↓
13. Generate new daily summary
        ↓
14. Replace daily_summary.txt
        ↓
15. Archive older material when required


## Important Memory Rule

The previous day's summary is loaded **before** the current day's summary is replaced.

The current day's new summary is not used as input to its own generation.

This prevents same-day recursive feedback.

# Memory Flow


             Previous Day
                  │
                  ▼
       daily_summary.txt
                  │
             ≤ 5% influence
                  │
                  ▼
          Current Analysis
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   Journal Entry       Current Results
        │                   │
        └─────────┬─────────┘
                  ▼
          New Daily Summary
                  │
                  ▼
       daily_summary.txt
             REPLACED


The permanent journal remains separate:


journals/myJournal.txt


and is never overwritten by this process.
# ReligionAI Architecture

ReligionAI is composed of several cooperating systems rather than a single model.

## High-Level Architecture


                  Local Religious Texts
                         │
                         ▼
                ┌──────────────────┐
                │   Text Corpus    │
                │  data/texts/*.txt│
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │    Embeddings    │
                │  Local Embedding │
                │      Model       │
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │ Semantic Search  │
                │ / Idea Retrieval │
                └────────┬─────────┘
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
    ┌──────────────────┐    ┌──────────────────┐
    │   Custom Neural  │    │   Ollama Local   │
    │      Network     │    │       LLM        │
    └────────┬─────────┘    └────────┬─────────┘
             │                       │
             ▼                       ▼
       Category Scores        Journal / Ideas
             │                       │
             └───────────┬───────────┘
                         ▼
                ┌──────────────────┐
                │ Pattern Analysis │
                │ Contradictions   │
                │ Idea Connections  │
                └────────┬─────────┘
                         │
                         ▼
                ┌──────────────────┐
                │ Memory / Beliefs │
                └────────┬─────────┘
                         │
             ┌───────────┴───────────┐
             ▼                       ▼
       Permanent Journal       Daily Summary
       myJournal.txt           daily_summary.txt

# Main Components

## 1. Religious Text Corpus

Location:


data/texts/


The project reads `.txt` files from this directory.

These files are the primary textual knowledge source.

The system can process multiple files, allowing the corpus to contain texts from different religious traditions.

The corpus is intentionally kept separate from the Python source code.

## 2. Embedding System

The embedding system converts text into numerical vectors.

Conceptually:

Text
 ↓
Tokenizer
 ↓
Local Embedding Model
 ↓
Vector


These vectors allow ReligionAI to compare the semantic similarity between a query and passages in the corpus.

The embedding database is stored locally.

Example location:


embeddings/embeddings.json


## 3. Semantic Retrieval

When ReligionAI needs material to analyze, it creates an embedding for its query.

It then compares that vector against stored text embeddings.

The highest-similarity passages are selected as relevant ideas.

This provides the local system with a mechanism for retrieving material from the religious-text corpus without requiring internet searches.

## 4. Ollama

Ollama provides the local language-model interface.

The LLM is responsible for tasks such as:

* Interpreting retrieved material
* Connecting ideas
* Producing structured reflections
* Generating journal text
* Creating summaries
* Describing possible contradictions

Example model configuration may use:

llama3:8b


The exact Ollama model can be changed through configuration.

## 5. Custom Neural Network

ReligionAI also contains a separate custom neural network.

The neural network is intended to transform text representations into structured analytical scores.

Conceptually:

Embedding
   ↓
Neural Network
   ↓
Category Outputs
   ↓
-100% to +100%


The custom network is separate from the Ollama language model.

Ollama generates and interprets language.

The custom neural network provides the project's numerical analytical layer.

## 6. Score History

Scores can be stored over time.

This allows ReligionAI to observe changes between runs.

Example:
Date        Fear     Certainty    Morality
------------------------------------------------
Day 1       12%       18%          31%
Day 2       19%       14%          35%
Day 3       8%        27%          41%


The values are analytical outputs, not objective measurements.

## 7. Pattern Detection

ReligionAI attempts to identify recurring concepts and relationships.

Examples include relationships involving:

fear → mortality
mortality → judgment
judgment → morality
morality → obedience
obedience → certainty
certainty → belief


The actual relationships are determined from the system's analysis rather than being treated as predetermined truths.

## 8. Idea Graph

The idea graph represents relationships between concepts.

A simplified example:

        Fear
         │
         ▼
     Mortality
       /   \
      ▼     ▼
 Judgment   Creator
    │          │
    ▼          ▼
 Morality   Certainty


As the project develops, the graph can record:

* Nodes
* Connections
* Connection strength
* Frequency
* Supporting passages
* Related concepts

## 9. Contradiction Detection

ReligionAI can compare current analytical output with previous structured information.

Potential contradictions may include:

* Different conclusions about the same concept
* Opposing score changes
* Conflicting ideas
* Statements that appear inconsistent
* Changes in the internal belief-state representation

A contradiction is treated as something to investigate, not automatically as proof that either statement is wrong.

## 10. Belief-State Representation

ReligionAI maintains an internal structured representation of its changing analytical state.

This is referred to as a belief state for convenience.

It does **not** mean the program has consciousness or personal beliefs.

The state can contain values such as:

fear
mortality
confusion
creator_belief
certainty
morality


These values can be updated after each analysis cycle.

# Daily Processing Workflow

A normal run follows this general sequence:


1. Start program
        ↓
2. Load previous daily summary
        ↓
3. Apply maximum 5% continuity influence
        ↓
4. Load/build religious-text embeddings
        ↓
5. Retrieve relevant ideas
        ↓
6. Analyze patterns
        ↓
7. Update idea connections
        ↓
8. Generate journal draft
        ↓
9. Detect contradictions
        ↓
10. Calculate neural-network scores
        ↓
11. Update belief-state representation
        ↓
12. Append journal entry permanently
        ↓
13. Generate new daily summary
        ↓
14. Replace daily_summary.txt
        ↓
15. Archive older material when required


## Important Memory Rule

The previous day's summary is loaded **before** the current day's summary is replaced.

The current day's new summary is not used as input to its own generation.

This prevents same-day recursive feedback.

# Memory Flow

             Previous Day
                  │
                  ▼
       daily_summary.txt
                  │
             ≤ 5% influence
                  │
                  ▼
          Current Analysis
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
   Journal Entry       Current Results
        │                   │
        └─────────┬─────────┘
                  ▼
          New Daily Summary
                  │
                  ▼
       daily_summary.txt
             REPLACED


The permanent journal remains separate:


journals/myJournal.txt


and is never overwritten by this process.
