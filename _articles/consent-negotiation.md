---
title: Understanding Interpersonal Negotiation Through Computational Analysis
project: consent
order: 1
summary: A methodology for segmenting and annotating behavioural sequences in retrospective first-person narratives.
---
Human communication is sequential. The meaning of a stated boundary depends in part on how another person responds to it. In an interdisciplinary project with colleagues in computer science and psychology, I investigate how consent and interpersonal boundaries are negotiated in first-person narratives.

## Preserving the sequence

I developed a multi-stage pipeline for collecting candidate Reddit narratives, filtering for relevant accounts, identifying contextual characteristics and segmenting an interaction into behavioural moves. A structured codebook supports move-level annotation. This representation lets us ask what follows an explicitly communicated boundary and how that sequence relates to the subsequent outcome described by the narrator.

A label for the whole post would discard much of the ordering that matters here. Working at the move level introduces its own methodological demands. Annotators need a consistent rule for where one move ends, what evidence supports a label and where an interpretation exceeds what the narrator explicitly reports.

## Reliability and data handling

We examine annotation reliability and keep the limitations of retrospective self-report in view. Events may be omitted, summarized, or reconstructed after the fact. Our analysis concerns the sequence available in the account.

The public repository contains the analytical code, prompts and methodology. The underlying narratives are sensitive and are excluded from the release. This lets others inspect how the pipeline operates while protecting the accounts on which the research depends.
