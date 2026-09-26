# LangGraph Learning Projects

A hands-on collection of notebooks and small apps for learning [LangGraph](https://github.com/langchain-ai/langgraph), progressing from basic graph workflows to memory, full agent apps, and advanced RAG patterns.

## Contents

| Folder | What's inside |
| --- | --- |
| `1.Workflows/` | Core LangGraph concepts: sequential workflows (BMI, simple LLM), prompt chaining, parallel and conditional branches, a review-reply workflow, a post generator, a basic chatbot, persistence, fault tolerance, tools, RAG, human-in-the-loop (HITL), and subgraphs. |
| `2.Chatbot/` | **Multi Utility Chatbot**: a Streamlit app backed by a LangGraph agent with a calculator, stock price lookup, web search (DuckDuckGo), and per-thread PDF RAG (FAISS). Conversations are persisted in SQLite. |
| `3.Memory/` | Short-term memory (checkpointing, trimming, deletion, summarization) and long-term memory (store basics, implementation, and Postgres-backed storage). |
| `4.BlogWritingAgent/` | **Blog Writing Agent**: a Streamlit app that routes a topic, optionally researches it (Tavily), plans sections, writes them in parallel with worker nodes, then merges the result and adds generated images (Gemini). Sample output blogs are included. |
| `5. CRAG/` | Corrective RAG: retrieve, grade each document, refine, rewrite the query, and fall back to web search when retrieval is weak. |
| `6. SelfRag/` | Self-RAG: decide whether to retrieve, check relevance, verify the answer is supported and useful, and revise or rewrite as needed. Includes a variant with web search fallback. |

## Tech Stack

- Python 3.12+, managed with [uv](https://github.com/astral-sh/uv)
- LangGraph, LangChain (OpenAI models and embeddings)
- FAISS, PyMuPDF for document retrieval
- SQLite and Postgres checkpointers for persistence
- Streamlit for the app frontends
- Google GenAI (image generation), Tavily and DuckDuckGo (search)

## Setup

```bash
# Install dependencies
uv sync

# Create a .env file with the keys you need
OPENAI_API_KEY=...
TAVILY_API_KEY=...     # Blog Writing Agent research
GOOGLE_API_KEY=...     # Blog Writing Agent images
```

For the Postgres memory notebook, start the database first:

```bash
docker compose -f 3.Memory/docker-compose.yml up -d   # exposed on localhost:5442
```

## Running

- **Notebooks:** open any `.ipynb` file in Jupyter or VS Code and select the project's `.venv` kernel.
- **Multi Utility Chatbot:**
  ```bash
  cd 2.Chatbot && uv run streamlit run streamlit_frontend.py
  ```
- **Blog Writing Agent:**
  ```bash
  cd 4.BlogWritingAgent && uv run streamlit run bwa_frontend.py
  ```
