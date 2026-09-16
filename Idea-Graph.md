ReligionAI maintains an idea graph to represent relationships discovered during analysis.

## Graph Structure

The graph consists of:

* Nodes
* Connections
* Connection strength
* Supporting observations

Example:

```text
             Creator
                │
                ▼
             Creation
                │
                ▼
             Mortality
              /     \
             ▼       ▼
         Judgment   Morality
             │
             ▼
         Obedience
```

## Nodes

A node represents a concept.

Examples:

```text
fear
mortality
creator
certainty
morality
justice
mercy
truth
```

## Connections

A connection represents a relationship identified by the system.

Example:

```text
mortality → judgment
```

The connection does not automatically mean that one concept causes another.

It represents an analytical relationship requiring interpretation.

## Storage

The graph can be stored locally, for example:

```text
ideas/idea_graph.json
```

## Future Development

The idea graph can eventually support:

* Graph visualization
* Connection strength
* Source passage references
* Time-based changes
* New concept discovery
* Clustering
* Cross-religious-text comparisons