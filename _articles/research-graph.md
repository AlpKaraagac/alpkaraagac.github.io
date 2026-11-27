---
title: "Research Graph: Connecting Questions, Experiments and Findings"
project: research-graph
order: 1
summary: A browser-based research workspace that keeps findings attached to the questions and methods that produced them.
---
During a research project, I accumulate experiments, references and methodological decisions faster than I can keep their relationships in my head. I built Research Graph to make those relationships visible and easy to revise.

## Four kinds of information

A project contains research questions, experiments, sources and notes. Questions can be organized hierarchically. An experiment keeps its method and result together, so that following a finding back to the procedure that produced it takes a single step. Additional links connect supporting evidence and methodological decisions to the questions they affect.

A note explaining why I excluded a dataset can sit beside both the relevant source and the experiment that depends on that choice. This makes the decision easier to revisit when the project changes direction.

<figure class="article-figure"><a href="https://alpkaraagac.github.io/ResearchGraphApp/"><img src="{{ '/assets/images/portfolio/research-graph.webp' | relative_url }}" alt="Questions, experiments, sources and notes connected in the application’s example research project" width="1360" height="800"></a><figcaption>The example project in Research Graph. Open the application to inspect a question and its linked evidence.</figcaption></figure>

## A local-first research tool

The application runs entirely in the browser. It supports local persistence, interactive graph visualization, citation imports from BibTeX and CSL-JSON, Zotero integration, and exports compatible with JSON Canvas.

Keeping the application local lets me open a project without setting up a backend or creating an account. The graph and its exports give me a practical way to inspect a research design, communicate it to someone else, and revise it as new findings come in.

[Open Research Graph](https://alpkaraagac.github.io/ResearchGraphApp/)
