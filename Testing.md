ReligionAI contains several independent systems, so testing should occur at multiple levels.

## Unit Tests

Individual components should be tested independently.

Examples:

* Cosine similarity
* Text loading
* Score normalization
* JSON loading/saving
* Summary replacement
* Journal append behavior
* Graph updates

## Integration Tests

Integration tests should verify that components work together.

Example:

```text
Corpus
 ↓
Embedding
 ↓
Retrieval
 ↓
LLM
 ↓
Scoring
 ↓
Memory
 ↓
Journal
```

## Critical Journal Test

The system should verify that running the program twice does not overwrite the previous journal entry.

Expected:

```text
Run 1 → Entry 1

Run 2 → Entry 1
         Entry 2
```

Not:

```text
Run 2 → Entry 2 only
```

## Summary Test

The summary should behave differently.

Expected:

```text
Day 1 → Summary 1

Day 2:
read Summary 1
generate Summary 2
replace Summary 1
```

## Feedback Test

Verify that:

```text
myJournal.txt
```

is not being used as the previous-day summary.

## Score Test

Verify that every score remains within:

```text
-100 <= score <= 100
```

## Offline Test

Disconnect from the internet and verify that core processing continues.

## Regression Testing

Whenever a feature is changed, existing behavior should be tested again. This is particularly important because the project contains interconnected memory, scoring, journal, and model components.