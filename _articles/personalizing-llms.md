---
title: Do We Actually Know How to Personalize LLMs?
project: thesis
order: 1
summary: What 140,247 held-out pairwise comparisons tell us about learning individual preferences from human feedback.
---
Large language models are increasingly becoming long-term assistants. In my master's thesis at the Technical University of Munich, I investigate whether we can learn individual preferences from human feedback. If I know which replies you chose yesterday, can I better predict the one you'll choose today?

My pre-registered experiments examine individual differences, situational context, response characteristics and psychological representations. I work with several human-feedback datasets, including PRISM, Community Alignment and MultiPref. Each records a different kind of decision.

| Dataset | Feedback available to the analysis |
| --- | --- |
| Community Alignment | A participant selects one of four replies. |
| PRISM | A participant rates replies to their own prompts. |
| MultiPref | Multiple evaluators judge the same pair of supplied replies. |

## Testing a personal adjustment

In Community Alignment, choosing one of four replies gives me three pairwise comparisons. The winning reply outranks each alternative. The order among those three alternatives is unknown. I kept all comparisons from one conversation together when splitting the data so that closely related choices stayed on the same side of the evaluation.

I started with a model that assigns everyone the same weights for six response features, including length and bullet count. Then I allowed the weights to vary with a person's history. For example, previous choices might suggest that one person is more likely than another to prefer a detailed response.

| Model | Held-out pairwise accuracy |
| --- | ---: |
| Shared response-feature weights | 64.61% |
| With personal response-feature adjustments | 65.28% |

Across 140,247 held-out pairs, the estimated gain was **0.67 percentage points**. A user-level bootstrap put the 95% interval between 0.51 and 0.83 points.

## What did the model learn?

A person's earlier choices contain information about the kinds of tasks they brought to the assistant, as well as their tastes. I also compared models that accounted for recorded answer slots and differences in the strength of a person's choices. The additional gain from personal feature weights was smaller in that comparison.

I care about this distinction because it changes what I would build. A memory of someone's preference for short answers is useful only to the extent that it carries over to the next task. Establishing when it carries over is part of the evaluation.

[Inspect the saved comparisons and model definitions](https://github.com/AlpKaraagac/personalization-thesis-msc/blob/main/notebooks/01_community_alignment.ipynb)
