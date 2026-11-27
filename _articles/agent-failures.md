---
title: Learning from the Failures of LLM Agents
project: web-agents
order: 2
summary: Using benchmark traces to turn recurring browser-agent failures into testable revisions to its instructions.
---
Developing an LLM agent often involves changing its system prompt after watching a task go wrong. A fix for one troublesome website is easy to remember. Keeping track of which fixes help across many different tasks is harder.

During our web-agent project at TUM, we developed an automated prompt-optimization workflow based on traces from Online-Mind2Web. The workflow analyzes unsuccessful trajectories, identifies recurring failure patterns and proposes changes to the agent's instructions.

## What to learn from a trace

Consider an agent that believes it has applied a filter. Its trace can contain both the intended action and the subsequent page state. Across several unsuccessful runs, a repeated mismatch between the two suggests a general instruction to verify that the filter became active. A rule tied to the coordinates of one website's filter button would transfer poorly.

The development loop has four steps. We run benchmark tasks, inspect the failed trajectories, extract a proposed instruction and evaluate the revised agent. Keeping the original trace makes it possible to examine why a revision was suggested.

## Evaluating a revision

A revised prompt can improve the tasks used to develop it simply by encoding their peculiarities. I would reserve separate tasks for evaluating the resulting agent and keep their traces out of the prompt-revision process. That distinction matters if the claim is about generalization to a new task.

What interests me here is the link between engineering and evaluation. The output of the optimizer is a proposed change to the agent. The next benchmark run supplies evidence about whether that change helped.
