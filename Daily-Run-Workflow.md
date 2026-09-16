This page describes the intended complete processing cycle.

## Step 1 — Start

ReligionAI initializes:

* Configuration
* Local models
* Memory systems
* Existing data files

## Step 2 — Load Previous Summary

Before creating today's summary, the existing:

```text
memory/daily_summary.txt
```

is loaded.

This is the previous day's continuity information.

## Step 3 — Limit Continuity

The previous summary has a maximum influence of:

**5%**

The religious-text corpus and current analysis remain the primary information sources.

## Step 4 — Load Text Corpus

ReligionAI reads:

```text
data/texts/*.txt
```

## Step 5 — Load or Build Embeddings

If the embedding database does not exist, it is created.

Otherwise the existing database is loaded.

## Step 6 — Retrieve Ideas

A query is converted into an embedding.

The system retrieves the most semantically relevant passages.

## Step 7 — Analyze Ideas

The local LLM examines the retrieved material.

The system extracts:

* Themes
* Concepts
* Relationships
* Potential patterns

## Step 8 — Update Idea Graph

New concepts and relationships are added to:

```text
ideas/idea_graph.json
```

## Step 9 — Generate Journal

The system generates today's journal entry.

The entry is appended to:

```text
journals/myJournal.txt
```

## Step 10 — Analyze Scores

The custom neural network processes the relevant embeddings.

The system produces category scores.

## Step 11 — Detect Contradictions

Current output is compared with relevant structured historical information.

Potential contradictions are recorded separately.

## Step 12 — Update Belief State

The internal belief-state representation is updated.

## Step 13 — Record Score History

Current scores are stored in the score-history system.

## Step 14 — Generate Daily Summary

After the day's learning is complete, the system creates a new summary.

## Step 15 — Replace Summary

The new summary replaces:

```text
memory/daily_summary.txt
```

The permanent journal remains untouched.

## Step 16 — Archive

If historical data exceeds configured limits, older material can be archived.

## Complete Flow

```text
START
  ↓
Load previous summary
  ↓
Apply ≤5% continuity
  ↓
Load corpus
  ↓
Load/build embeddings
  ↓
Retrieve relevant text
  ↓
Analyze ideas
  ↓
Update idea graph
  ↓
Generate journal
  ↓
Neural-network scoring
  ↓
Contradiction detection
  ↓
Update belief state
  ↓
Save score history
  ↓
Append permanent journal
  ↓
Generate new summary
  ↓
Replace daily summary
  ↓
Archive if required
  ↓
END
```