## Hi, I'm Larry Stallman

**Co-Founder & CTO at Red Queen Logic.** Developing a private and secure AI system, built entirely around you.

I'm an engineering and product leader with 25+ years taking AI, edge and distributed platforms from 0-to-1 through acquisition and enterprise scale. Before Red Queen Logic I led engineering and product for AI edge-sensor and MLOps platforms at SoundThinking, and AI-powered identity products at Microsoft.

**Focus areas:** agentic AI and LLM platforms · agent memory and retrieval · evaluation and observability · platform security · edge AI

[LinkedIn](https://www.linkedin.com/in/lstallman/)

---

### Hands-on prototypes

My production work is private, so these public repos are small, self-contained experiments. Each one sets a baseline, measures whether the technique actually improves the answer, and closes with what I'd change before putting it in production.

| Project | What it explores |
|---|---|
| [**mcp_csv_query**](https://github.com/azlarry/mcp_csv_query) | A Model Context Protocol (MCP) server that gives a local LLM SQL access to tabular data, with a before-and-after comparison of answer quality. |
| [**model_fine_tuning_mlx_lm**](https://github.com/azlarry/model_fine_tuning_mlx_lm) | LoRA fine-tuning of a small open-weight model on Apple Silicon with MLX LM, including what failed and why. |
| [**langchain_pdf_rag**](https://github.com/azlarry/langchain_pdf_rag) | Retrieval-augmented generation over a federal safety standard, with source citations for every answer. |
| [**langchain_rag_vectordb**](https://github.com/azlarry/langchain_rag_vectordb) | RAG over a vector database of structured season statistics. |
| [**langchain_csv_rag**](https://github.com/azlarry/langchain_csv_rag) | A LangChain dataframe agent answering aggregate questions over CSV data, and the security trade-offs of letting it run code. |

All of them run locally on open-weight models, with no hosted APIs required.
