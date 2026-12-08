---
title: "Natural-Language OracleDB Search"
excerpt: "A local LLM application that maps natural-language requests to OracleDB search fields and structured filters."
collection: portfolio
priority: 3
---

I built a natural-language-to-OracleDB search application that lets users describe what they need in plain language, then maps the request to structured database fields and search filters.

The application was designed for internal enterprise data where users often know the business question but not the exact database schema, field names, or query shape.

## Highlights

- Extracted structured search intent from natural-language prompts.
- Mapped user requests to OracleDB fields and filters.
- Worked on schema-aware extraction and structured prompting to reduce manual field selection.
- Fine-tuned [Qwen3 0.6B and 4B models]({{ '/portfolio/qwen3-fine-tuning/' | relative_url }}) for Persian query extraction and packaged them for local inference.

## Technologies

Python, OracleDB, Qwen3, PEFT, Ollama, information extraction, and structured search.
