---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am **Meshkat Shariat Bagheri**, a **Senior AI Engineer** in Tehran. I build enterprise AI systems that help teams find answers in internal records, reduce reporting time, and automate workflows with human approval where decisions or changes carry consequences.

[Download my resume]({{ '/cv/' | relative_url }}) | [Explore my projects]({{ '/portfolio/' | relative_url }}) | [Read my research]({{ '/publications/' | relative_url }})

I work on the **Almas Team at Gam Electronics**, where I joined as an AI Engineer in June 2025 and became a Senior AI Engineer in October 2026. I partner with Sales, Support, HR, and Production leads and the CEO to translate business requirements into AI applications and lead their architecture and deployment. My work spans internal tools serving 1–15 users each and AI features in customer-facing products with up to 10,000 users.

My approach puts access control, source evidence, evaluation, and human approval alongside model quality. Earlier software engineering roles at Gam Electronics and Najva gave me a foundation in .NET applications, Python/Django services, and database optimization.

## Selected Work

- **[Enterprise AI platform]({{ '/portfolio/Gamelectronics/' | relative_url }}):** Built a hub that dispatches tasks to specialist agents, routes requests to local or cloud models, and records execution traces. I lead AI enablement for the Production team and develop MCP connectors for Dynamics CRM, Jira, TFS, and Exchange, including an authenticated central-server pilot.
- **Enterprise letter search:** Architected a Milvus/Neo4j RAG pipeline that returns cited answers in **under 15 seconds**, with **approximately 99% accuracy on 100 evaluation questions**. Oracle permissions are enforced before retrieval and answer generation. OCR, incremental indexing, hybrid retrieval, and Persian ranking made scanned correspondence searchable in an archive of **250k+ records**.
- **[CRM intelligence and routing]({{ '/portfolio/CRMAnalyticsAgents/' | relative_url }}):** Built a Dynamics 365 copilot that reduced reporting time from approximately **5 minutes to 1 minute (80%)**. Automated case recommendations using structured LLM analysis and deterministic skill and capacity matching, with support for expert acceptance, feedback, and reassignment.
- **[Persian model fine-tuning]({{ '/portfolio/qwen3-fine-tuning/' | relative_url }}):** Fine-tuned Qwen3 0.6B and 4B with LoRA and 4-bit QLoRA to extract structured filters from Persian search requests. Merged the adapters and exported GGUF models for local inference with Ollama.
- **Persian writing and voice applications:** Developed local LLM APIs for correspondence drafts, revisions, and summaries. Built voice-based support with grounded answers and consent-based CRM case creation, alongside meeting transcription workflows that produce minutes and proposed Jira actions.
- **Workflow automation:** Converted monitoring emails and logs into CRM incidents and draft correspondence with LangGraph approval checkpoints. Built a Jira agent for worklog analysis, capacity forecasts, and Epic progress reports, with authenticated previews and approval for write actions.
- **Smart inbox and document review:** Designed an inbox that summarizes authorized letters, highlights deadlines and decisions, and recommends recipients using a LinUCB ranker trained on feedback. Built claim-level retrieval and contradiction checks across **seven document formats**, with source evidence for review.

## Engineering Skills

I work with Python, FastAPI, LangGraph, LangChain, MCP, and React across model integration, evaluation, and deployment. My retrieval and inference stack includes Milvus, Neo4j, OracleDB, SQL Server, PyTorch, Transformers, vLLM, Ollama, llama.cpp, and Langfuse.

## Education and Research

- **PhD in Information Technology Engineering, Shahid Beheshti University (2024 to present).** I study how AI agents can help enterprise architects trace technical risks to business capabilities. I co-authored a [paper at ICAEA 2026]({{ '/publication/icaea-2026/' | relative_url }}) that uses graph-grounded retrieval to recommend which potential architecture issues to review first.
- **MSc in Information Technology Engineering, University of Tehran (2020 to 2024).** My thesis explored long-document summarization using community detection and Graph Attention Networks. I also co-authored [DCOR]({{ '/publication/DCOR' | relative_url }}), a graph anomaly detection paper published by Springer.
- **BSc in Computer Engineering, University of Tehran (2015 to 2020).** I built an OpenStack-based Internet of Things platform for my undergraduate project.

I supported [six courses as a teaching assistant]({{ '/teaching/' | relative_url }}) at the University of Tehran. In Iran's national entrance examinations, I ranked **4th in PhD Information Technology** (2024), in the **top 1% in master's Information Technology** (2020), and in the **top 0.1% in bachelor's Computer Engineering** (2015).

## Open Source

- **[`remote-embedding`](https://github.com/MeshkatShB/remote-embedding):** I created this [PyPI package](https://pypi.org/project/remote-embedding/) to share one embedding model across applications through a FastAPI service and LangChain client, reducing GPU memory use from approximately **9 GB to 3 GB (67%)**. It supports CPU/GPU batching, request timeouts, dimension validation, and connection cleanup.
- **[Google LangExtract](https://github.com/google/langextract):** Added Llama.cpp support for local information extraction on CPUs and improved extraction visualization for Persian, Chinese, and Japanese.
- **[browser-use WebUI](https://github.com/browser-use/web-ui):** Improved default LLM configurations, settings, configuration warnings, runtime stability, and CLI documentation.

## Tutorials and Videos

I publish educational videos on YouTube. My two tutorial repositories cover LangChain and LLM development through hands-on examples.

[Watch on YouTube](https://www.youtube.com/@{{ site.author.youtube }}) | [LangChain Zero to Mastery](https://github.com/MeshkatShB/langchain-zero-to-mastery) | [LLM Zero to Mastery](https://github.com/MeshkatShB/llm-zero-to-mastery)
