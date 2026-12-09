## Hi, I'm Larry Stallman

**Co-Founder & CTO at Red Queen Logic.** Developing a private and secure AI system, built entirely around you.

I'm an engineering and product leader with 25+ years taking AI, edge and distributed platforms from 0-to-1 through acquisition and enterprise scale. Before Red Queen Logic I led engineering and product for AI edge-sensor and MLOps platforms at SoundThinking, and AI-powered identity products at Microsoft.

**Focus areas:** agentic AI and LLM platforms · agent memory and retrieval · evaluation and observability · platform security · edge AI

[LinkedIn](https://www.linkedin.com/in/lstallman/)

---

### Featured: an agent and the evals that judge it

[**nfl_agent_evals**](https://github.com/azlarry/nfl_agent_evals) is a local tool-using agent that answers questions about a fixed 2025 NFL dataset, together with the evaluation harness that measures it. The agent is the easy part; the project is about how to tell whether an agent is any good.

- **Agent:** optional planning, bounded tool use and cited answers. Tools run in a real MCP subprocess, and SQL queries go through a read-only guard with allowlists and time, row and byte limits.
- **Evals:** 54 cases with answers computed in code, including unanswerable questions, unsafe SQL and prompt injection. Deterministic scoring is primary. A separate LLM judge matched my ratings on 8/10 samples, all of which I gave the same rating.
- **Results:** 648 scored Mac Studio trials with a small and a larger open-weight model. The larger model scored 87.0% direct and 92.6% with planning. The 5.6-point gap was within repeat variance, so the run does not isolate a planning effect. Planning did not improve the small model. In a targeted 30-trial follow-up, a schema fix raised the larger model's direct multi-hop accuracy from 0% to 60%. In a separate acceptance gate, the larger model passed 8/8 design examples in direct mode.
- **Rigor:** oracle and null baselines check the scorer. Reports record the configuration, model digest, and data and code provenance. Failed runs and original reports are kept.
- **Built with OpenAI Codex:** I wrote the design spec and acceptance criteria, directed Codex's implementation, and reviewed every change through PRs. Measured failures, fixes and validation stayed in Git history.

### Hands-on prototypes

My production work is private, so these public repos are small, self-contained experiments. Each one sets a baseline, measures whether the technique actually improves the answer, and closes with what I'd change before putting it in production.

| Project | What it explores |
|---|---|
| [**mcp_csv_query**](https://github.com/azlarry/mcp_csv_query) | A Model Context Protocol (MCP) server that gives a local LLM SQL access to tabular data, with a before-and-after comparison of answer quality. |
| [**model_fine_tuning_mlx_lm**](https://github.com/azlarry/model_fine_tuning_mlx_lm) | LoRA fine-tuning of a small open-weight model on Apple Silicon with MLX LM, including what failed and why. |
| [**langchain_pdf_rag**](https://github.com/azlarry/langchain_pdf_rag) | Retrieval-augmented generation over a federal safety standard, with source citations for every answer. |
| [**langchain_rag_vectordb**](https://github.com/azlarry/langchain_rag_vectordb) | RAG over a vector database of structured season statistics. |
| [**langchain_csv_rag**](https://github.com/azlarry/langchain_csv_rag) | A LangChain dataframe agent answering aggregate questions over CSV data, and the security trade-offs of letting it run code. |

All of these projects run locally on open-weight models, with no hosted APIs required.
