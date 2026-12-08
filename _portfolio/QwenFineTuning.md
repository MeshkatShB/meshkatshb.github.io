---
title: "Fine-Tuning Qwen3 for Persian Enterprise Search"
excerpt: "Adapted Qwen3 0.6B and 4B to extract structured search intent from Persian requests and packaged the models for local Ollama inference."
collection: portfolio
priority: 2
permalink: /portfolio/qwen3-fine-tuning/
---

I built a fine-tuning and deployment workflow for enterprise search. Users can describe what they need in Persian, and the model extracts structured fields and filters that the application can use to query business records.

## My Work

- Prepared schema-aware examples that pair natural-language requests with structured targets and explored natural-language-to-SQL training formats.
- Adapted Qwen3 0.6B and 4B using PEFT LoRA and 4-bit QLoRA, enabling training with a smaller GPU memory footprint than full-model fine-tuning.
- Merged trained adapters into the base models, converted them to GGUF with llama.cpp tooling, and packaged them for local Ollama inference.

This project covered the path from preparing task-specific data to running the resulting model locally. The model handles intent extraction, while the search application owns the database query and applies its own access rules.
