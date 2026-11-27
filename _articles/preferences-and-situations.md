---
title: Separating Personal Preferences from Situational Effects
project: thesis
order: 2
summary: A matched PRISM comparison tests whether situational context helps predict which reply a user prefers.
---
Imagine asking an AI assistant for help writing an email. For a job application you might want a polished, formal response. For a message to a colleague you might want something short and direct. What should the assistant remember about you after either interaction?

In my master's thesis, I examine several sources of variation in human feedback. People can share a preference for particular response characteristics, and individuals can differ in how strongly they value those characteristics. The same characteristic can also matter more in one situation than in another.

## Holding the comparison fixed

Using PRISM, I compared a predictor based on reply length and newline rate with one that also lets those features interact with characteristics of the situation. Situation labels describe the prompt under a coding rubric. The participant's own experience of that situation remains unobserved.

Both models ranked replies on the same 36,708 non-tied pairs using the same five user folds. That design let me change the information available to the predictor while holding the evaluation examples fixed.

| Evidence supplied to the pairwise model | Accuracy |
| --- | ---: |
| Response features | 61.856% |
| Response features and situation interactions | 62.000% |

The gain was approximately **0.14 percentage points**. The paired 97.5% uncertainty interval ranged from −0.071 to +0.350 points. On these data I could not establish a clear predictive benefit.

## What a dataset needs to distinguish

To separate a person's recurring preferences from their circumstances, I need repeated observations of that person across situations. Shared tasks or response pairs help me compare people who encountered similar material. Without those comparisons, a tendency to ask for technical explanations can easily look like a stable preference for long answers.

This is the dataset-design question behind my thesis. Which differences can the observations actually distinguish, and which remain plausible interpretations of the same behaviour?

[Inspect the PRISM situation comparison](https://github.com/AlpKaraagac/personalization-thesis-msc/blob/main/notebooks/02_prism.ipynb)
