---
title: The Missing Infrastructure for AI Personalization
project: audit
order: 1
summary: Three questions about a dataset determine which personalization experiments it can support.
---
A product team might have thousands of chatbot conversations at its disposal. Before choosing a memory system or learning a user embedding, I would ask what experiments those records make possible.

If every person appears once, I can study common requests. To test whether remembering an earlier interaction helps with a later one, I need to recognize the returning person, observe both interactions, and know something about the result.

Building on my master's thesis, I am developing a framework for evaluating personalization datasets along three dimensions.

| Dimension | Question I ask |
| --- | --- |
| User history | Can I link repeated interactions to the same person and order them in time? |
| Human feedback | Which response did the person react to, what alternatives existed, and what did their reaction mean? |
| Outcomes | Can I observe whether the person accomplished the task or benefited in a later interaction? |

## From coverage to research questions

A record of which response someone chose can support a preference-prediction task. It tells me less about whether that response solved their underlying problem. Similarly, a high satisfaction score is hard to interpret if feedback exists only for a small, self-selected group. I want the audit to make those gaps visible before the team decides what to optimize.

My longer-term goal is to extend the framework beyond academic datasets. For an organization with an existing conversational product, a useful assessment should identify an experiment it can run now and explain which extra observation would make a more informative one possible.
