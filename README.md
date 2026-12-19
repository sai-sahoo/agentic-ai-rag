# LangGraph Learning Projects

A hands-on collection of Jupyter notebooks and small Streamlit apps for learning [LangGraph](https://github.com/langchain-ai/langgraph). The material goes from a two-node BMI calculator up to agents with tools, human-in-the-loop approval, short- and long-term memory, a multi-agent blog writer, and two advanced RAG architectures (Corrective RAG and Self-RAG).

Each folder is numbered in the order it is meant to be studied. Every notebook is self-contained: it defines its own state, nodes, and edges, compiles the graph, and runs it.

---

## Table of Contents

- [Repository Layout](#repository-layout)
- [Tech Stack](#tech-stack)
- [Setup](#setup)
- [1. Workflows](#1-workflows): core LangGraph concepts
- [2. Multi Utility Chatbot](#2-multi-utility-chatbot): Streamlit app with tools, PDF RAG, and SQLite persistence
- [3. Memory](#3-memory): short-term and long-term memory
- [4. Blog Writing Agent](#4-blog-writing-agent): orchestrator/worker agent with research and image generation
- [5. Corrective RAG (CRAG)](#5-corrective-rag-crag)
- [6. Self-RAG](#6-self-rag)
- [Known Issues and Notes](#known-issues-and-notes)

---

## Repository Layout

```
agentic-ai-rag/
├── 1.Workflows/            # 17 notebooks + 1 script covering LangGraph fundamentals
├── 2.Chatbot/              # Streamlit chatbot (tools + PDF RAG + SQLite checkpointer)
│   ├── langgraph_backend.py
│   ├── streamlit_frontend.py
│   └── chatbot.db          # SQLite checkpoint database (created at runtime)
├── 3.Memory/               # Short-term & long-term memory notebooks
│   └── docker-compose.yml  # Postgres 16 for the persistence notebooks
├── 4.BlogWritingAgent/     # Streamlit blog writer (router → research → plan → workers → reducer)
│   ├── bwa_backend.py
│   ├── bwa_frontend.py
│   └── *.md                # Sample generated blogs
├── 5. CRAG/                # Corrective RAG notebook, architecture diagram, source PDFs
├── 6. SelfRag/             # Self-RAG notebooks (local-only and web-fallback), diagram, PDFs
├── main.py                 # Placeholder entry point
├── pyproject.toml          # Project dependencies (uv)
└── uv.lock
```

---

## Tech Stack

| Area | Libraries / Services |
| --- | --- |
| Orchestration | `langgraph` (StateGraph, `Send`, `interrupt`/`Command`, subgraphs, stores) |
| LLMs & embeddings | `langchain-openai`: `gpt-4o`, `gpt-4o-mini`, `gpt-4.1-mini`, `text-embedding-3-small`, `text-embedding-3-large` |
| Retrieval | `faiss-cpu`, `pymupdf` (PDF loading), `RecursiveCharacterTextSplitter` |
| Persistence | `MemorySaver`, `langgraph-checkpoint-sqlite`, `langgraph-checkpoint-postgres`, `InMemoryStore`, `PostgresStore` |
| Tools / search | DuckDuckGo (`ddgs`), Tavily, Alpha Vantage (stock quotes) |
| Image generation | `google-genai` (`gemini-2.5-flash-image`) |
| UI | `streamlit` |
| Tooling | Python 3.12+, [uv](https://github.com/astral-sh/uv), `ipykernel`, `python-dotenv` |

---

## Setup

### 1. Install dependencies

```bash
git clone <this-repo> agentic-ai-rag && cd agentic-ai-rag
uv sync            # creates .venv and installs everything from uv.lock
```

### 2. Configure environment variables

Create a `.env` file in the project root (it is git-ignored):

```dotenv
OPENAI_API_KEY=sk-...        # required by almost everything
TAVILY_API_KEY=tvly-...      # Blog Writing Agent research, CRAG, Self-RAG (web)
GOOGLE_API_KEY=...           # Blog Writing Agent image generation (optional)
```

| Key | Needed for |
| --- | --- |
| `OPENAI_API_KEY` | All LLM and embedding calls |
| `TAVILY_API_KEY` | `4.BlogWritingAgent` (research step is skipped if missing), `5. CRAG`, `6. SelfRag/self_rag_web.ipynb` |
| `GOOGLE_API_KEY` | `4.BlogWritingAgent` image generation; without it, a placeholder block is inserted instead of the image |

### 3. Start Postgres (only for the Postgres memory notebooks)

```bash
docker compose -f 3.Memory/docker-compose.yml up -d
# Postgres 16 on localhost:5442  (user: postgres / password: postgres / db: postgres)
```

### 4. Run

- **Notebooks:** open any `.ipynb` in Jupyter or VS Code and select the `.venv` kernel.
- **Multi Utility Chatbot:** `cd 2.Chatbot && uv run streamlit run streamlit_frontend.py`
- **Blog Writing Agent:** `cd 4.BlogWritingAgent && uv run streamlit run bwa_frontend.py`
- **CLI HITL chatbot:** `uv run python 1.Workflows/15_chatbot_with_hitl.py`

> Run the notebooks and apps from their own folder. Relative paths like `./documents/*.pdf`, `chatbot.db`, and `images/` are resolved from the working directory.

---

## 1. Workflows

The fundamentals. Each notebook introduces one LangGraph idea.

| # | Notebook | Concept | Graph |
| --- | --- | --- | --- |
| 1 | `1_bmi_workflow.ipynb` | Sequential workflow, typed state, no LLM | `calculate_bmi → label_bmi` |
| 2 | `2_simple_llm_wf.ipynb` | Calling an LLM from a node | `llm_qa` |
| 3 | `3_prompt_chaining.ipynb` | Prompt chaining: one LLM output feeds the next | `create_outline → create_blog` |
| 4 | `4_simple_parallel_wf.ipynb` | Parallel fan-out/fan-in, no LLM (cricket batting stats) | `calculate_sr`, `calculate_balls_per_boundary`, `calculate_bounary_percent` → `calculate_summary` |
| 5 | `5_parallel_workflow.ipynb` | Parallel LLM evaluators with a reducer (`Annotated[list[int], operator.add]`) to grade an essay | `evaluate_language`, `evaluate_analysis`, `evaluate_thought` → `final_evaluation` |
| 6 | `6_simple_conditional_wf.ipynb` | Conditional edges (solving a quadratic equation) | `show_equation → calculate_discriminant →` `real_roots` / `repeated_roots` / `no_real_roots` |
| 7 | `7_review_reply_workflow.ipynb` | Structured output (Pydantic) + routing: reply to customer reviews | `find_sentiment →` `positive_response` or `run_diagnosis → negative_response` |
| 8 | `8_post_generator.ipynb` | Iterative loop: generate, evaluate, optimize a post until `approved` or `max_iteration` (5) | `generate → evaluate ⇄ optimize` |
| 9 | `9_basic_chatbot.ipynb` | Chatbot with `add_messages` and `MemorySaver` | `chat_node` |
| 10 | `10_persistence.ipynb` | Checkpointing, **time travel** (replay from an earlier checkpoint), and **updating state** | `generate_joke → generate_explanation` |
| 11 | `11_fault_tolerance.ipynb` | Resuming a graph after a crash/interrupt (simulated with `time.sleep`) | `step_1 → step_2 → step_3` |
| 12 | `12_tools.ipynb` | Tool calling with `ToolNode` + `tools_condition` (search, calculator, stock price) | `chat_node ⇄ tools` |
| 13 | `13_rag.ipynb` | RAG as a tool: FAISS retriever over a PDF | `chat_node ⇄ tools` |
| 14 | `14_hitl.ipynb` | **Human-in-the-loop** with `interrupt()` and `Command(resume=...)` | `chat` |
| 15 | `15_chatbot_with_hitl.py` | CLI chatbot where `purchase_stock` pauses for human approval before "buying" | `chat_node ⇄ tools` |
| 16a | `16_subgraphs.ipynb` | Subgraph with a **different** state schema, invoked from inside a parent node | `answer → translate` (calls subgraph) |
| 16b | `16_subgraph_shared.ipynb` | Subgraph with a **shared** state schema, added directly as a node | `answer → translate` (is the subgraph) |

`0_test.ipynb` is a scratch notebook.

### Human-in-the-loop flow (`15_chatbot_with_hitl.py`)

```mermaid
sequenceDiagram
    participant U as User (CLI)
    participant G as Graph
    participant T as purchase_stock tool
    U->>G: "Buy 10 AAPL"
    G->>T: tool call
    T-->>G: interrupt("Approve buying 10 shares of AAPL?")
    G-->>U: result["__interrupt__"]
    U->>G: Command(resume="yes")
    G->>T: resumes with decision
    T-->>G: {status: success | cancelled}
    G-->>U: final assistant message
```

---

## 2. Multi Utility Chatbot

**Location:** `2.Chatbot/`

A Streamlit chat app backed by a LangGraph tool-calling agent. Each conversation is a thread: you can switch between past threads in the sidebar and attach a PDF to the current one.

### Features

- **Tools** available to the agent (`gpt-4o-mini`):
  - `calculator`: add / sub / mul / div
  - `get_stock_price`: latest quote from Alpha Vantage
  - `DuckDuckGoSearchRun`: web search
  - `rag_tool`: searches the PDF uploaded to the current thread
- **Per-thread PDF RAG:** the uploaded PDF is loaded with PyMuPDF, split into 1000-character chunks (200 overlap), embedded with `text-embedding-3-small`, and stored in an in-memory FAISS index keyed by `thread_id` (top-k = 4).
- **Persistent conversations:** messages are checkpointed to `chatbot.db` with `SqliteSaver`. Past threads are listed with `checkpointer.list()`.
- **Streaming:** responses stream token by token (`stream_mode="messages"`), and a status box shows which tool is running.

### Graph

```mermaid
flowchart LR
    START --> chat_node
    chat_node -- tool call --> tools
    tools --> chat_node
    chat_node -- no tool call --> END
```

### Files

| File | Purpose |
| --- | --- |
| `langgraph_backend.py` | LLM, tools, PDF ingestion (`ingest_pdf`), graph, SQLite checkpointer, thread helpers |
| `streamlit_frontend.py` | Sidebar (new chat, PDF upload, past threads) and streaming chat UI |

> FAISS indexes are kept in memory, so an uploaded PDF has to be uploaded again after a restart. Chat history in SQLite is kept.

---

## 3. Memory

**Location:** `3.Memory/`

### Short-term memory (within one thread)

| Notebook | Topic |
| --- | --- |
| `1_stm.ipynb` | Thread-scoped memory with `MemorySaver` and `thread_id` |
| `2_stm_persistence.ipynb` | Same idea with a **Postgres checkpointer** (`PostgresSaver`), so memory survives restarts |
| `3_stm_trimming.ipynb` | Keeping the context window small with `trim_messages(strategy="last", token_counter=count_tokens_approximately, ...)` |
| `4_stm_deletion.ipynb` | Deleting old messages from state with `RemoveMessage` in a `cleanup` node |
| `5_stm_summarization.ipynb` | Summarizing older messages into a running summary once the history grows past 6 messages (`chat → summarize`) |

### Long-term memory (across threads)

| Notebook | Topic |
| --- | --- |
| `6_ltm_basics.ipynb` | `InMemoryStore`: namespaces, `put`, `get`, `search`, and semantic search with `text-embedding-3-small` |
| `7_ltm_implementation.ipynb` | A chatbot that **reads** user memories into its prompt and **writes** new ones (with de-duplication) through a `remember` node, ending in a merged `remember → chat` workflow |
| `8_ltm_postgres.ipynb` | The same chatbot backed by `PostgresStore`, with a persistence check |

The Postgres notebooks connect to `postgresql://postgres:postgres@localhost:5442/postgres` (from `docker-compose.yml`).

---

## 4. Blog Writing Agent

**Location:** `4.BlogWritingAgent/`

A Streamlit app that turns a topic into a full Markdown blog post, with web research and generated diagrams when they are useful. It uses the **orchestrator/worker** pattern: LangGraph's `Send` API fans out one worker per section in parallel.

### Architecture

```mermaid
flowchart TD
    START --> router
    router -- needs_research --> research
    router -- closed_book --> orchestrator
    research --> orchestrator
    orchestrator -- "Send() per task" --> worker1[worker]
    orchestrator --> worker2[worker]
    orchestrator --> worker3[worker ...]
    worker1 --> reducer
    worker2 --> reducer
    worker3 --> reducer
    subgraph reducer [reducer subgraph]
        merge_content --> decide_images --> generate_and_place_images
    end
    reducer --> END
```

| Node | What it does |
| --- | --- |
| `router` | Classifies the topic into a research mode and writes 3–10 search queries when research is needed. Modes: `closed_book` (evergreen), `hybrid` (evergreen plus recent examples, 45-day window), or `open_book` (news/latest, 7-day window). |
| `research` | Runs the queries through Tavily, then uses the LLM to turn the raw results into `EvidenceItem`s (deduplicated by URL). In `open_book` mode it drops anything older than the recency window. |
| `orchestrator` | Produces a structured `Plan`: title, audience, tone, blog kind, and 5–9 section `Task`s, each with a goal, bullets, target word count, and research/citation/code flags. |
| `worker` | Writes one section in Markdown, citing only the evidence URLs it was given. In `open_book` mode it may not make claims that have no source. |
| `reducer` subgraph | `merge_content` orders and joins the sections. `decide_images` inserts up to 3 `[[IMAGE_n]]` placeholders with image prompts. `generate_and_place_images` renders them with Gemini into `images/`, falls back to a text block if generation fails, and writes `<slug>.md`. |

### Frontend (`bwa_frontend.py`)

- Sidebar: topic input, as-of date, **Generate Blog** button, and a picker to load previously generated blogs.
- Tabs: **Plan**, **Evidence**, **Preview** (Markdown with local images), **Images**, **Logs** (live node-by-node progress).
- Downloads: the Markdown file, a ZIP of the Markdown plus images, or the images alone.

Sample outputs are included: `understanding_transformers_in_simple_words.md` (closed book) and two AI news roundups (open book).

---

## 5. Corrective RAG (CRAG)

**Location:** `5. CRAG/corrective-rag.ipynb` · diagram: `crag-arch.png`

An implementation of [Corrective Retrieval Augmented Generation](https://arxiv.org/abs/2401.15884) over three PDFs in `documents/` (900-character chunks, `text-embedding-3-large`, FAISS).

```mermaid
flowchart LR
    START --> retrieve --> eval_each_doc
    eval_each_doc -- CORRECT --> refine
    eval_each_doc -- "INCORRECT / AMBIGUOUS" --> rewrite_query --> web_search --> refine
    refine --> generate --> END
```

- **`eval_each_doc`** gives each retrieved chunk a relevance score. If any chunk scores above `UPPER_TH = 0.7` the verdict is **CORRECT**. If every chunk scores below `LOWER_TH = 0.3` it is **INCORRECT**. Anything in between is **AMBIGUOUS**.
- **`rewrite_query` + `web_search`** rewrite the question as a search query and fetch results from Tavily.
- **`refine`** picks its context based on the verdict: good docs for CORRECT, web results for INCORRECT, both for AMBIGUOUS. It then splits the context into sentence strips and keeps only the relevant ones.
- **`generate`** answers from the refined context.

---

## 6. Self-RAG

**Location:** `6. SelfRag/` · diagram: `self-rag-arch.png`

An implementation of [Self-RAG](https://arxiv.org/abs/2310.11511) over sample company documents (policies, profile, product and pricing PDFs). The model critiques its own retrieval and answers at each step.

### `self_rag.ipynb` (local documents only)

```mermaid
flowchart TD
    START --> decide_retrieval
    decide_retrieval -- no --> generate_direct --> END
    decide_retrieval -- yes --> retrieve --> is_relevant
    is_relevant -- relevant docs --> generate_from_context --> is_sup
    is_relevant -- none --> no_answer_found --> END
    is_sup -- fully_supported --> is_use
    is_sup -- "partially / no support" --> revise_answer --> is_sup
    is_use -- useful --> END
    is_use -- not_useful --> rewrite_question --> retrieve
    is_use -- retries exhausted --> no_answer_found
```

| Step | Self-RAG reflection |
| --- | --- |
| `decide_retrieval` | Is retrieval needed at all? |
| `is_relevant` | Which retrieved chunks are relevant? |
| `is_sup` | Is the answer `fully_supported`, `partially_supported`, or `no_support` by the context? Loops through `revise_answer` up to `MAX_RETRIES = 10`. |
| `is_use` | Does the answer actually address the question? If not, rewrites the question (up to `MAX_REWRITE_TRIES = 3`). |

### `self_rag_web.ipynb` (with web fallback)

A shorter variant. When no retrieved chunk is relevant, it **rewrites the query and searches the web with Tavily** instead of giving up:

`decide_retrieval → (generate_direct | retrieve → is_relevant → (generate_from_context | rewrite_query → web_search → generate_from_context))`

---

## Known Issues and Notes

- **Hard-coded API key:** `2.Chatbot/langgraph_backend.py` and `1.Workflows/15_chatbot_with_hitl.py` put an Alpha Vantage key directly in the request URL. Move it to `.env` (for example `ALPHAVANTAGE_API_KEY`) and rotate the exposed key.
- **Password typo:** `3.Memory/8_ltm_postgres.ipynb` connects with password `postgress`, but `docker-compose.yml` sets `postgres`. Fix the connection string if the notebook fails to connect.
- **Committed artifacts:** `2.Chatbot/chatbot.db` is a runtime database and `1.Workflows/offer-letter-muvi.pdf` is the sample PDF used by `13_rag.ipynb`. Consider adding them to `.gitignore`, especially if the PDF holds personal data.
- **Folder names with spaces:** `5. CRAG/` and `6. SelfRag/` need quoting in shell commands.
- `main.py` is the default `uv init` placeholder and is not used.

---

## License

No license file is included. Add one before redistributing.
