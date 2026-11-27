---
title: Making Computational Models of Human Motivation Observable
project: motivation
order: 1
summary: Connecting a Python model, a Unity environment and a React interface so decisions can be inspected alongside internal state.
---
A mathematical model can describe how a variable changes over time. To understand the consequences, I want to see what an agent does when that variable changes. Does it keep returning to a familiar reward, or does a novel part of the environment draw it away?

I have been developing an experimental platform for connecting computational decision-making models to controlled virtual environments.

## Following an experiment

<figure class="flow-figure"><ol><li><strong>React interface</strong><span>Configure and inspect</span></li><li><strong>Python / FastAPI</strong><span>Run the decision model</span></li><li><strong>Unity scene</strong><span>Execute actions</span></li></ol><figcaption>Actions alter the environment. New observations feed the next model decision, while the interface exposes the experiment state.</figcaption></figure>

Models enter through a standardized interface and can be evaluated across scenarios such as mazes and operant conditioning environments. During a run I can inspect an agent's observable behaviour and the evolution of the variables used to choose its actions.

One application is a computational model of motivation involving arousal, novelty, habituation, learned value and internal needs. An action sequence on its own can conceal several plausible explanations. Observing the state alongside it lets me trace which part of the model changed before a different action was chosen.

My longer-term aim is to compare psychological models in controlled experiments. The same environment and observation interface can make differences in their decision rules easier to examine and communicate.
