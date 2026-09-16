Welcome to the ReligionAI wiki!

ReligionAI is a locally hosted AI project designed to analyze and explore patterns across major religious texts.

The project combines a local LLM, a custom neural network, text embeddings, scoring systems, memory management, and pattern analysis. Religious texts are provided as local .txt files and serve as the primary knowledge source for the system.

What ReligionAI Does

ReligionAI is designed to:
Analyze religious texts locally
Detect patterns and connections between ideas
Generate philosophical journal entries based on its analysis
Track categories such as fear, confusion, belief in a creator, certainty, mortality, and morality
Represent category scores on a scale from -100% to +100%
Track score changes over time
Detect potential contradictions between its reflections
Maintain an idea/connection graph
Maintain a controlled belief state
Create a daily summarized journal for limited continuity
Archive older journal data while preserving important themes
Controlled Memory

The project intentionally separates its different forms of memory.

The normal journal is a permanent historical record and is never overwritten.

A separate daily summary is created at the end of each day's processing. The following day, the AI may use the previous day's summary as a limited source of continuity. Once the new day's learning is complete, the summary is replaced with the new summary.

The normal journal is not used as the previous day's learning summary.

This design is intended to reduce recursive feedback loops and uncontrolled self-reinforcement.

Local Operation

The goal of ReligionAI is to perform its analysis locally after the required software and models have been installed.

The project is designed around a local Ollama model and locally stored religious-text data. Internet access is intended to be minimized during normal operation.

Important Note

ReligionAI is an experimental AI project. Its scores, detected patterns, connections, beliefs, and journal entries are outputs of computational models and should not be interpreted as objective measurements of religion, truth, morality, or human beliefs.

The purpose of the project is to explore how a local AI system can analyze a defined collection of religious texts and develop structured representations of patterns within that material.