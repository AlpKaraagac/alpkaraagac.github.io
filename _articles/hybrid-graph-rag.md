---
title: Combining Graph-Based and Semantic Retrieval in RAG Systems
project: retrieval
order: 1
summary: An exploratory comparison of semantic search, graph restriction, routed retrieval and a simple hybrid on STaRK.
---
A query can describe an entity in familiar language while also imposing a relationship constraint. Text similarity can help find entities with relevant descriptions. A knowledge graph can help establish which ones have the required relationship. I wanted to examine when combining those signals justifies the extra complexity.

Using the STaRK benchmark, I implemented a small-scale comparison of four retrieval approaches.

| Approach | How candidates are selected |
| --- | --- |
| Text-only search | Rank by vector similarity. |
| Graph restriction and reranking | Restrict the candidates using the graph, then rank them by semantic similarity. |
| HybGRAG-inspired routing | Route the query and use a critique mechanism to examine the retrieval decision. |
| Simple hybrid | Combine graph-based and semantic retrieval directly. |

## Inspecting individual queries

The framework records query traces and evaluates mean reciprocal rank, hit rates and recall. The metrics answer different questions. A system may retrieve a relevant entity somewhere in a long candidate list while ranking it too low to help a downstream model. The trace helps me examine where the candidate entered the list and what happened during ranking.

I treat this as an exploratory implementation inspired by hybrid retrieval research. My interest is in identifying the kinds of query for which graph structure earns its place, and the cases where simpler semantic search already does the job.
