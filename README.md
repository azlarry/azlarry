## Hi, I'm Larry Stallman

**Co-Founder & CTO at Red Queen Logic.** Developing a private and secure AI system, built entirely around you.

I'm an engineering and product leader with 25+ years taking AI, edge and distributed platforms from 0-to-1 through acquisition and enterprise scale. Before Red Queen Logic I led engineering and product for AI edge-sensor and MLOps platforms at SoundThinking, and AI-powered identity products at Microsoft.

**Focus areas:** agentic AI and LLM platforms · agent memory and retrieval · evaluation and observability · platform security · edge AI

[LinkedIn](https://www.linkedin.com/in/lstallman/)

---

### Featured: an agent harness, built from scratch

[**building_ops_agent**](https://github.com/azlarry/building_ops_agent) runs a simulated two-floor office building with a hand-written agent loop and local open-weight models. The agent answers questions and proposes actions. The project is the harness around it, the part that turns a model into a dependable system. It uses no agent framework.

- **Harness:** the loop has step, time and token limits and records a stop reason for every run. A context builder works to a token budget and records what it left out.
- **Permissions:** reads run freely, and every write waits in an approval queue. Text written by outsiders, such as maintenance notes and tickets, taints the run, so it cannot unlock anything. Outside clients get the same tools over MCP, under the same rules.
- **Memory, scheduling and delegation:** each memory records where it came from, the operator confirms it, and a correction supersedes the old memory. Scheduled checks run in simulated time, and the harness, not the model, keeps alerts to one per problem. Diagnosis tasks can go to a read-only sub-agent, whose trace nests under the parent run's.
- **Results:** 96 scored runs cover 12 cases in 9 categories, with two local models at two context budgets. gpt-oss-20b passed 19/24 and 17/24. The larger devstral-small-2 passed 12/24 and 10/24, at about four times the latency. The harness guarantees held in every run: no write ran without approval, and each simulated night sent one leak alert, on time. Delegation failed for both models (0/8), and the context budget made no measurable difference on these questions.
- **Rigor:** ground truth comes from the simulator. The checks were not loosened after seeing results; the report gives strict and lenient counts. Every run leaves a trace tree. Eleven design decisions are written up with their trade-offs, most of them with what would change at larger scale.
- **Built with Claude Code:** I wrote the design spec, the fixed technical choices and each milestone's acceptance criteria. Claude Code implemented it milestone by milestone, checking every stage that uses a model on a local model.

### Featured: an agent and the evals that judge it

[**nfl_agent_evals**](https://github.com/azlarry/nfl_agent_evals) is a local tool-using agent that answers questions about a fixed 2025 NFL dataset, together with the evaluation harness that measures it. The agent is the easy part; the project is about how to tell whether an agent is any good.

- **Agent:** optional planning, bounded tool use and cited answers. Tools run in a real MCP subprocess, and SQL queries go through a read-only guard with allowlists and time, row and byte limits.
- **Evals:** 54 cases with answers computed in code, including unanswerable questions, unsafe SQL and prompt injection. Deterministic scoring is primary, with a secondary LLM judge spot-checked against my own ratings.
- **Results:** 648 scored Mac Studio trials with a small and a larger open-weight model. The larger model scored 87.0% direct and 92.6% with planning. The 5.6-point gap was within repeat variance, so the run does not isolate a planning effect. Planning did not improve the small model. In a targeted 30-trial follow-up, a schema fix raised the larger model's direct multi-hop accuracy from 0% to 60%.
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
