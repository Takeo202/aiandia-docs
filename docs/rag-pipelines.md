# RAG Pipelines: Extraction & Chunking

This section covers tools that prepare source documents for Retrieval-Augmented Generation (RAG) and LLM pipelines by stripping HTML noise and splitting text into overlapping chunks.

## Tools in This Category

### `html-to-markdown-rag-lite`
* **GitHub Repository:** `https://github.com/Takeo202/html-to-markdown-rag-lite`
* **Purpose:** Strips boilerplate HTML tags and converts raw HTML into clean Markdown tailored for RAG ingestion.
* **Key Focus:** Preserving meaningful structure while removing navigation, scripts, styles, and layout clutter.

### `rag-text-chunker-lite`
* **GitHub Repository:** `https://github.com/Takeo202/rag-text-chunker-lite`
* **Purpose:** Cleans text and creates overlapping chunks for RAG retrieval and LLM prompt assembly.
* **Key Focus:** Maintaining boundary continuity across adjacent chunks so context is not severed mid-thought.

## Web Counterparts
* **Aiandia Applications Hub:** Interactive client-side counterparts for testing HTML-to-Markdown cleanup and chunking parameters.
