---
title: Building an Audit Engine for Personalized AI Systems
project: audit
order: 2
summary: How I map interaction records to coverage checks and an assessment of which evaluations are feasible.
---
How can a company determine whether its chatbot logs are useful for building a personalization system? I am developing a dataset-auditing engine that translates conversation and feedback records into an assessment of the experiments they support.

## Inside the audit

1. **Map the input.** I map the available user, conversation, response and feedback fields to a common schema and validate the relationships.
2. **Measure coverage.** The engine checks which users have repeated interactions and which responses can be linked to feedback or an outcome.
3. **Check evaluation feasibility.** The report distinguishes questions about a population from questions that require evidence about the same person over time.
4. **Explain the gaps.** Each assessment connects a missing observation to the research question it affects and a possible change to data collection.

## An example finding

Imagine a support assistant that records a rating for every session but starts each session with a new identifier. I can compare ratings across sessions. I cannot form an earlier history and a later test interaction for the same returning user. More sessions collected in the same way would leave that problem in place.

For a study of returning users, a report could recommend a stable, consented pseudonymous identifier and an interaction timestamp. A team could then measure how many people have enough history for the intended comparison.

The engine is an alpha under development. Its remit is data readiness. A claim about model effectiveness still requires a model, a comparator and an evaluation. I am particularly interested in assistants, support systems and educational products where the relevant outcome may emerge over several interactions.
