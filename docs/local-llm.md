# Local LLM Engineering & Hardware ROI

This section covers zero-dependency Python CLI utilities and browser calculators for sizing GPU VRAM and system RAM, building reproducible Ollama `Modelfile` configurations, and comparing local hardware ROI against cloud API usage.

## Tools in This Category

### `local-llm-vram-estimator`
* **GitHub Repository:** `https://github.com/Takeo202/local-llm-vram-estimator`
* **Purpose:** Estimates GPU VRAM and system RAM requirements for running local LLMs, Ollama models, and GGUF quantization formats.
* **Key Focus:** Parameter scale, quantization bit-width, context window overhead, and offloading split between VRAM and system memory.

### `ollama-modelfile-generator-lite`
* **GitHub Repository:** `https://github.com/Takeo202/ollama-modelfile-generator-lite`
* **Purpose:** Generates clean, reproducible Ollama `Modelfile` definitions combining base models, system instructions, inference parameters, and prompt templates.
* **Key Focus:** Consistent local model presets across environments without manual file drift.

### `local-vs-cloud-llm-roi-lite`
* **GitHub Repository:** `https://github.com/Takeo202/local-vs-cloud-llm-roi-lite`
* **Purpose:** Compares recurring cloud LLM API costs against local GPU or workstation hardware investments and break-even thresholds.
* **Key Focus:** Monthly request volume, token mix, electricity/hardware depreciation assumptions, and payback period.

## Web Counterparts
* **Aiandia Applications Hub:** Client-side calculators for VRAM sizing and local-versus-cloud cost modeling run directly in the browser with zero tracking.
