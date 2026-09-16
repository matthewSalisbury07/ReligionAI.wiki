ReligionAI produces a normal daily journal as part of its analytical process.

## Permanent Journal

The permanent journal is:

```text
journals/myJournal.txt
```

Each day's entry is appended.

The existing contents are never overwritten.

## Journal Entry

A normal entry can contain:

* Date and time
* Current ideas
* Reflections
* Connections
* Analytical changes
* Relevant score information
* Potential contradictions
* Evolving themes

## Journal Generation

The journal is generated from the current day's analysis.

The religious-text corpus remains the primary source material.

## Historical Journal

The permanent journal is a record of what the system generated at previous points in time.

It should not become an unrestricted source of future learning.

This prevents the system from repeatedly learning from its own generated statements.

# Daily Summary

The daily summary is separate:

```text
memory/daily_summary.txt
```

It contains a condensed representation of important current themes.

## Daily Cycle

At the beginning:

```text
Read previous daily_summary.txt
```

During processing:

```text
Use previous summary with ≤5% influence
```

At the end:

```text
Generate new summary
```

Then:

```text
Replace daily_summary.txt
```

## What Is Not Allowed

The system must not do:

```text
myJournal.txt
      ↓
previous-day summary
```

The permanent journal is not the previous-day learning summary.

## Feedback Protection

The design intentionally prevents:

```text
AI output
 ↓
AI reads output
 ↓
AI strengthens output
 ↓
AI reads strengthened output
 ↓
AI strengthens it again
```

Instead, continuity is restricted to the summarized state.

# Journal Philosophy

The journal is a record of computational reflection. Terms such as "belief," "thought," and "idea" describe the program's internal representations and generated language. They should not be interpreted as proof of subjective consciousness.