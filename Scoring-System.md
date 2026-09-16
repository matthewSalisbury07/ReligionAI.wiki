The intended range is:

**-100% to +100%**

## Interpretation

The center of the scale represents a neutral or balanced output.

```text
-100%          0%          +100%
  │             │              │
negative      neutral       positive
```

The exact meaning of positive and negative depends on the category being measured.

For example, a category can be defined so that positive values represent stronger textual evidence for the concept and negative values represent weaker or opposing evidence.

## Planned Categories

The project includes categories such as:

* Fear
* Mortality
* Confusion
* Creator belief
* Certainty
* Morality

Additional analytical dimensions may include:

* Truth
* Obedience
* Mercy
* Justice

## Score History

Scores are retained so the system can examine changes over time.

Example storage location:

```text
history/scores.json
```

A historical record can contain:

```text
date
category
score
source
model version
```

Recording model/version information is important because changing the model can change the resulting scores.

## Score Trends

Historical scores can be used to create graphs.

For example:

```text
Score
+100 ┤
     │             ╭───
 +50 ┤       ╭─────╯
     │  ╭────╯
   0 ┼──╯
     │
 -50 ┤
     │
-100 ┤
     └────────────────────
          Time
```

## Interpretation Warning
Scores should not be interpreted as scientifically measured quantities unless the scoring system has been independently validated.
They are model-generated representations of patterns found under the project's methodology.