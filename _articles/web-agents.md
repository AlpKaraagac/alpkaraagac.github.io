---
title: Building Web Agents That Plan, Act and Verify
project: web-agents
order: 1
summary: A planner, an executor and a validator coordinate browser interactions and recover from unexpected page state.
---
A model can click the filter it was asked to apply and still leave the page in the wrong state. A pop-up might intercept the click, the list might refresh, or the chosen filter might never become active. For a web agent, the next decision depends on finding out what actually happened.

As part of a practical project at TUM, we built a hierarchical agent on top of Browser-Use and integrated it with Online-Mind2Web, a benchmark for tasks on real websites.

## Three jobs inside the loop

<figure class="flow-figure" aria-label="Web agent control loop"><ol><li><strong>Planner</strong><span>Choose a subtask</span></li><li><strong>Executor</strong><span>Act in Playwright</span></li><li><strong>Validator</strong><span>Inspect page state</span></li></ol><figcaption>↳ If validation fails, return the observed state to the planner and revise the subtask.</figcaption></figure>

The planner breaks the user's request into manageable subtasks. The executor acts on a fresh browser snapshot through Playwright. A dynamic page can change the element associated with an index between two actions, so taking one action per snapshot reduces the chance of using a stale reference.

The validator inspects the resulting state. If the goal was to narrow a list of results, the relevant evidence might be the active filter on the page. The fact that an earlier click returned successfully tells us less. When the expected state is missing, the planner can choose a different next step.

This project made me interested in the decisions around an LLM. The representation of state, the granularity of a subtask and the evidence required to call it complete all shape how reliably the agent can act.
