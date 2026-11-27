---
title: Separating What an AI Should Say from Why It Should Say It
project: motivatai
order: 1
summary: An experimental chatbot architecture separates dialogue strategy, language generation and revisable memory.
---
What would it take to inspect why a chatbot asked a question, changed the subject or offered reassurance? With MotivatAI, I am experimenting with making that choice of conversational strategy explicit.

## Choosing and expressing an action

A computational model maintains internal state variables, evaluates possible dialogue actions, and selects a strategy from a structured library. The language model then expresses the selected strategy in natural language. I can inspect the selected action alongside the state that produced it, even when the wording varies.

The prototype includes psychological dimensions related to arousal, power and attachment. These are design variables in a computational experiment. Treating them as an accurate account of a user's psychological state would require separate evidence.

## Memory that can be revised

The prototype stores information about users as structured statements. A statement can be retrieved during a later exchange, confirmed by the user, contested, or updated. This makes a user's correction meaningful at the level of stored information as well as the current response.

I built MotivatAI to investigate interpretability and control in conversation. Whether this architecture improves interaction quality over a simpler LLM baseline remains an open evaluation question. In particular, any evaluation of interpersonal or attachment-related strategies needs constraints on the actions available to the system and careful attention to how those actions affect users.
