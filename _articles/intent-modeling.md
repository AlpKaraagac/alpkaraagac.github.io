---
title: Modeling User Intent Beyond a Single Prompt
project: intent
order: 1
summary: A DiscoverLLM-style baseline uses intent trees and simulated conversations to study alternative dialogue strategies.
---
People do not always know precisely what they want when they begin interacting with an assistant. Their goals may become clearer through discussion, exploration and feedback. An assistant still needs to decide when to ask a question, offer alternatives, or proceed with a task.

I implemented a DiscoverLLM-style baseline for modeling latent user intent during multi-turn conversations. The framework constructs hierarchical intent trees, simulates conversations, evaluates alternative assistant responses, and updates the represented intent as the interaction progresses.

## Learning from alternative responses

At a particular turn, several responses might be plausible. One asks the user to clarify an unresolved goal. Another acts on the most likely interpretation. The framework produces structured preference data containing selected and rejected responses, allowing these dialogue strategies to be investigated under controlled conditions.

## A possible psychological extension

I developed the baseline to explore whether a future system could also represent aspects of psychological state. Two people with similar objectives may benefit from different interaction strategies depending on their uncertainty, frustration or readiness to act.

The implemented baseline covers intent modeling and conversation simulation. A joint model would need a defensible way to represent these additional states and an evaluation capable of showing that they improve the interaction. Both are directions for further research.
