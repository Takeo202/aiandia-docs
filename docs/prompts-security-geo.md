# Prompts, Reliability, Security & GEO

This section groups utilities for building structured prompts, repairing malformed LLM JSON outputs, auditing responses for security risks, and optimizing content and crawler directives for Generative Engine Optimization (GEO) and search intelligence.

## Tools in This Category

### `structured-prompt-builder-lite`
* **GitHub Repository:** `https://github.com/Takeo202/structured-prompt-builder-lite`
* **Purpose:** Assembles structured LLM prompts with explicit constraints, target output schemas, and anti-hallucination guardrails.
* **Key Focus:** Repeatable prompt formatting and clear boundary rules.

### `llm-json-repair-lite`
* **GitHub Repository:** `https://github.com/Takeo202/llm-json-repair-lite`
* **Purpose:** Extracts, cleans, and validates malformed or noisy JSON returned by LLMs.
* **Key Focus:** Recovering usable structured payloads without crashing downstream parsers.

### `llm-output-security-auditor-lite`
* **GitHub Repository:** `https://github.com/Takeo202/llm-output-security-auditor-lite`
* **Purpose:** Audits LLM outputs for leaked secrets, suspicious URLs, and prompt-injection patterns.
* **Key Focus:** Post-generation inspection before exposing model output to users or downstream tools.

### `auditeur-citabilite-geo`
* **GitHub Repository:** `https://github.com/Takeo202/auditeur-citabilite-geo`
* **Purpose:** Evaluates content structure, entity clarity, and extractability for generative AI search engines (GEO).
* **Key Focus:** Improving how clearly facts and entities can be cited or summarized by AI answer engines.

### `llms-robots-txt-generator-lite`
* **GitHub Repository:** `https://github.com/Takeo202/llms-robots-txt-generator-lite`
* **Purpose:** Generates `llms.txt` specification files and AI-crawler `robots.txt` directives.
* **Key Focus:** Defining crawler access policies and machine-readable site summaries.

### `ai-seo-search-query-builder-lite`
* **GitHub Repository:** `https://github.com/Takeo202/ai-seo-search-query-builder-lite`
* **Purpose:** Generates advanced search queries and monitoring operators for AI, SEO, and OSINT research.
* **Key Focus:** Building targeted queries rapidly from the command line or browser.

## Web Counterparts
* **Aiandia Applications Hub:** Browser-based utilities corresponding to prompt structuring, JSON repair, output auditing, GEO checks, `llms.txt` / `robots.txt` generation, and search query building.
