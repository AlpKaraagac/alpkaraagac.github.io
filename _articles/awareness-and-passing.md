---
title: Can Player Awareness Help Explain Passing Success?
project: xsa
order: 2
summary: Comparing modeled receiver awareness with the outcomes of 4,096 passes across five Bundesliga matches.
---
A pass can be physically possible and still be difficult for the ball carrier to recognize. After developing Expected Situational Awareness at the TUM/DFL hackathon, we investigated whether the model's estimates were associated with actual passing outcomes.

## Ranking possible receivers

Our validation study examined **4,096 passes across five Bundesliga matches**. We linked skeletal and positional tracking to match events. At the moment of each pass, we ranked potential receivers by the passer's estimated awareness of them, then looked up the rank of the actual receiver.

Passing accuracy was **14.8 percentage points higher** when the actual receiver was among the passer's three highest-ranked awareness targets. We also developed workflows to compare perception estimates with existing passing metrics and examine defensive ball-claiming events.

## Interpreting the association

The model estimates awareness indirectly from observable behaviour. It cannot tell us what a player consciously perceived. An easily visible receiver might also be nearby, unmarked, or accessible through an easier passing lane. The observed association alone cannot tell us how much awareness caused the difference in completion rates.

For me, the wider interest is decision-making under partial observability. Two players can occupy the same pitch while having access to quite different information. Reconstructing those differences gives us another way to investigate the decisions recorded in event data.
