# Aiandia AI Engineering & CLI Utilities Documentation

Welcome to the official technical documentation for the open-source Python CLI suite and browser-based engineering calculators published by **[Aiandia](https://www.aiandia.com/en/)**, an independent AI observatory and developer utilities platform.

## Design Philosophy

Every tool in the Aiandia suite follows three strict engineering constraints:

1. **Zero-Dependency Local Execution:** All CLI utilities rely exclusively on the Python 3 standard library (`json`, `re`, `math`, `argparse`, `html.parser`), eliminating supply-chain bloat and enabling immediate offline execution.
2. **Client-Side Web Counterparts:** Each mathematical model and parser has a visual, zero-tracking JavaScript counterpart hosted on the **[Aiandia Applications Hub](https://www.aiandia.com/en/applications/)**.
3. **Deterministic Telemetry:** Reproducible formulas for VRAM allocation, token billing, context density, and Generative Engine Optimization (GEO).

## Complete Suite Directory

| Category | CLI Repository (GitHub) | Core Function | Web Application |
| :--- | :--- | :--- | :--- |
| **Local LLM** | [`local-llm-vram-estimator`](https://github.com/Takeo202/local-llm-vram-estimator) | GPU VRAM & GGUF quantization sizing | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **Local LLM** | [`ollama-modelfile-generator-lite`](https://github.com/Takeo202/ollama-modelfile-generator-lite) | Reproducible Ollama `Modelfile` builder | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **Infrastructure** | [`local-vs-cloud-llm-roi-lite`](https://github.com/Takeo202/local-vs-cloud-llm-roi-lite) | Cloud API vs. local GPU break-even analysis | [Cloud vs. Local ROI Calculator](https://www.aiandia.com/en/applications/comparateur-roi-api-cloud-ia-locale/) |
| **Tokens** | [`llm-token-budget-lite`](https://github.com/Takeo202/llm-token-budget-lite) | Token load, context limits & API cost estimator | [AI Token Counter & Cost Analyzer](https://www.aiandia.com/en/applications/compteur-tokens-ia/) |
| **Context** | [`word-count-context-density-lite`](https://github.com/Takeo202/word-count-context-density-lite) | Word count & context window saturation audit | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **RAG** | [`html-to-markdown-rag-lite`](https://github.com/Takeo202/html-to-markdown-rag-lite) | Boilerplate-free HTML to Markdown extractor | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **RAG** | [`rag-text-chunker-lite`](https://github.com/Takeo202/rag-text-chunker-lite) | Overlapping semantic text chunker for embeddings | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **Prompting** | [`structured-prompt-builder-lite`](https://github.com/Takeo202/structured-prompt-builder-lite) | Schema-constrained prompt & guardrail builder | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **Reliability** | [`llm-json-repair-lite`](https://github.com/Takeo202/llm-json-repair-lite) | Malformed LLM JSON extraction & validation | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **Security** | [`llm-output-security-auditor-lite`](https://github.com/Takeo202/llm-output-security-auditor-lite) | Leaked secrets, URL & injection output scanner | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **GEO / SEO** | [`auditeur-citabilite-geo`](https://github.com/Takeo202/auditeur-citabilite-geo) | AI search extractability & entity clarity audit | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **GEO / SEO** | [`llms-robots-txt-generator-lite`](https://github.com/Takeo202/llms-robots-txt-generator-lite) | `llms.txt` & AI crawler `robots.txt` generator | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
| **GEO / SEO** | [`ai-seo-search-query-builder-lite`](https://github.com/Takeo202/ai-seo-search-query-builder-lite) | Advanced search operators & OSINT query builder | [Aiandia Applications](https://www.aiandia.com/en/applications/) |
