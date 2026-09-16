ReligionAI includes a system for identifying potential contradictions within its analytical output.

## What Counts as a Potential Contradiction?

Examples include:

* Two statements that appear mutually inconsistent
* Opposing analytical conclusions
* Significant changes in a category score
* Conflicting interpretations of related passages
* An apparent conflict between an earlier summary and current analysis

## Detection Process

```text
Current Analysis
       +
Previous Structured Information
       ↓
Comparison
       ↓
Potential Contradiction
       ↓
Investigation
```

## Important Distinction

A detected contradiction is not automatically a genuine contradiction in the source material.

The difference may result from:

* Context
* Translation
* Different passages
* Different meanings of a word
* Different religious traditions
* Model interpretation
* Insufficient retrieved context

Therefore the system should label these findings as **potential contradictions** until examined.

## Resolution

If the system finds an apparent contradiction, it should generate a separate reconciliation/reflection record rather than rewriting historical journal entries.

The permanent journal remains unchanged.

This preserves the original analytical history.

## Human Review

Contradiction detection is intended to identify material worth examining. A human researcher should be able to inspect the relevant source passages before treating the contradiction as meaningful.