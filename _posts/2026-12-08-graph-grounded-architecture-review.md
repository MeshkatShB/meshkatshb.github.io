---
title: "Using Graph Evidence to Prioritize Enterprise Architecture Reviews"
date: 2026-12-08
permalink: /posts/2026/12/graph-grounded-architecture-review/
tags:
  - Enterprise Architecture
  - GraphRAG
  - Agentic AI
  - Research
---

Two applications can sit in similar dependency cycles and support very different parts of a business. An architect reviewing both needs to know which capabilities each cycle may affect before deciding what to investigate first.

My co-authors and I explored this problem in a [paper presented at ICAEA 2026]({{ '/publication/icaea-2026/' | relative_url }}). We represented ArchiMate models as a Neo4j knowledge graph so a reviewer could follow the relationships from a potential design issue to the business capabilities it touches.

Structural rules identify candidate issues. Three language-agent roles formulate search queries, analyze the connections to capabilities, and review the suggested priorities. Semantic search helps find candidates, and a programmatic validator checks that the paths cited by the agents actually exist in the graph.

We evaluated the approach on ArchiSurance and controlled scenarios. Where the graph supported a connection, the system could suggest a review priority and show its evidence. When the evidence was insufficient, it withheld a score.

A practical next step is to involve enterprise architects and incorporate organization-specific information about capability criticality. That would help test whether the suggested review order holds up against expert judgment and real business priorities.
