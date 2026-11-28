# LLM Agents and RAG Pipelines

LLM agents, RAG pipelines and evaluation harnesses, built during an AI Engineering internship at Alpha Data (Abu Dhabi, Jun–Aug 2026).

Ten projects, each building on the one before it: from a terminal chatbot to a three-tool agent that combines local retrieval with live web search and is measured by a nine-metric evaluation harness.

## Featured project: Multi-Source RAG Agent

[`10_Multi_Source_RAG_Agent/`](10_Multi_Source_RAG_Agent/)

A `gpt-4o` agent on the OpenAI Responses API that decides, per question, which of three sources to query, or none at all. It can also validate its own knowledge base: it checks a claim from its documents against the live web and reports whether that claim still holds.

```mermaid
flowchart LR
    Q["User question"] --> A["agent.py<br/>gpt-4o tool loop<br/>(Responses API)"]
    A -->|search_anthropic_info| D1[("ChromaDB<br/>Anthropic company document")]
    A -->|search_financial| D2[("ChromaDB<br/>financial PDF, one chunk per ledger row")]
    A -->|web_search| W["Live web<br/>(OpenAI hosted tool)"]
    D1 --> A
    D2 --> A
    W --> A
    A --> R["Answer + tools used + sources"]
```

| Tool | Source | Runs |
|---|---|---|
| `search_anthropic_info` | Anthropic company document, chunked and embedded with `text-embedding-3-small` | Locally (ChromaDB) |
| `search_financial` | 2008 Wikimedia Foundation financial PDF, parsed with pdfplumber and regex | Locally (ChromaDB) |
| `web_search` | Live internet, returned with citations | OpenAI, server-side |

**Evaluation** (16-question golden set, 9 metrics, LLM-as-judge):

| Metric | Score |
|---|---|
| Tool-call accuracy | 100% |
| Exact-match accuracy (dollar figures) | 100% |
| Answer relevancy | 0.953 |
| Faithfulness | 0.797 (0.911 excluding two correctly unanswered questions) |
| Context precision | 0.375 |

**Known limitations:** context precision is low because the 150-character chunk overlap leaves fragments of neighbouring sections in retrieved chunks, which the relevance judge marks as irrelevant. The cost metric applies `gpt-4o-mini` pricing to a `gpt-4o` agent, so it is only valid for comparing runs, not for budgeting.

Full write-up: [`PROJECT_SUMMARY.md`](10_Multi_Source_RAG_Agent/PROJECT_SUMMARY.md)

## Other results

- **Financial PDF Agent** (16-question golden set): tool accuracy 87.5%, faithfulness 85.9%, answer relevancy 84.4%, exact-match accuracy 100%.
- **RAG Evaluation** of the Story RAG pipeline (14 of 15 questions scored): faithfulness 0.95, answer relevancy 0.91, context precision 0.89.

## Learning progression

| # | Project | What it does | Key skill |
|---|---|---|---|
| 01 | [AI Assistant](01_AI_Assistant/) | Terminal chatbot with a custom system prompt and conversation memory | Chat Completions API |
| 02 | [JSON Output](02_JSON_Output/) | The same assistant, constrained to reply in JSON | JSON mode |
| 03 | [Prompt Lab](03_Prompt_Lab/) | Experiments with system vs. user messages, temperature, max tokens and few-shot prompting | Prompt engineering |
| 04 | [Travel Planner](04_Travel_Planner/) | Day-by-day itineraries returned against a strict JSON schema | Structured outputs |
| 05 | [Validation & Error Handling](05_Validation_Error_Handling/) | Adds input checks, response schema validation and retry with backoff to the travel planner | Defensive API design |
| 06 | [Weather Agent with Guardrails](06_Weather_Agent_Guardrails/) | Weather chatbot that calls the OpenWeatherMap API, with input and output guardrails that keep it on topic | Tool calling, guardrails |
| 07 | [Story RAG](07_Story_RAG/) | Question answering over a short story, built from scratch: chunking, embeddings, cosine similarity, ChromaDB | RAG fundamentals |
| 08 | [RAG Evaluation](08_RAG_Evaluation/) | 15-question golden set scoring the Story RAG pipeline with Ragas and a custom LLM-as-judge | RAG evaluation |
| 09 | [Financial PDF Agent](09_Financial_PDF_Agent/) | Two-tool agent that routes between the story and a parsed financial PDF | Multi-tool routing, PDF extraction |
| 10 | [Multi-Source RAG Agent](10_Multi_Source_RAG_Agent/) | Three-tool agent with live web search and corpus validation | Responses API, agent evaluation |

## Tech stack

Python 3.11 · OpenAI API (Chat Completions and Responses API) · gpt-4o, gpt-4o-mini · text-embedding-3-small · ChromaDB (replaced an early FAISS prototype) · pdfplumber · Ragas · custom LLM-as-judge scoring · OpenWeatherMap API

## How to run

Each folder has its own `requirements.txt`; use one environment per project, since versions differ (folder 10 needs `openai>=3.3.0`). Example for the featured project:

```bash
git clone https://github.com/Jouni-dev/llm-agents-rag-pipelines.git
cd llm-agents-rag-pipelines
conda create -n multi-source-rag python=3.11
conda activate multi-source-rag
pip install -r 10_Multi_Source_RAG_Agent/requirements.txt
cp .env.example .env        # then add your OPENAI_API_KEY
cd 10_Multi_Source_RAG_Agent
python financial_retrieval.py   # first run only: builds the financial index
python chat.py
```

Run scripts from inside their own folder, because they load data files by relative path. The single `.env` at the repository root is shared by all projects.

## Author

**Jouni Mikhael Ilyas**, Computer Engineering student (AI concentration) at Abu Dhabi University, graduating June 2027. Open to AI engineering and embedded AI internships and graduate roles.

[LinkedIn](https://www.linkedin.com/in/jouniilyas/) · jouniilyas@gmail.com

Built under the mentorship of a Senior AI Engineer at Alpha Data's AI Centre of Excellence. All source documents are public or invented: an overview of Anthropic written from public facts, a fictional short story, and the Wikimedia Foundation's Mid-Year Financial Statement (July–December 2008), published openly by the Foundation. No client or company data is included.
