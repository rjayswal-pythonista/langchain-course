# LangChain — Build AI Agents & LLM Applications 🦜🔗

> **A hands-on project-based repository for building real-world AI Agents using LangChain & LangGraph (Python, v1.0+)**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-v1.0+-1C3C3C?style=flat-square)](https://langchain.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Latest-FF6B6B?style=flat-square)](https://langchain-ai.github.io/langgraph)

---

## 🧠 About This Repository

This repository contains a complete, project-based exploration of **LangChain** and **LangGraph** for building production-grade AI agents. Each project lives in its own branch, and every commit represents a meaningful step in the implementation — making it easy to follow the development journey from scratch.

No fluff. No toy examples. Just real projects using real APIs and real-world engineering skills.

---

## 🚀 Projects

| Project | Branch | Description |
|---------|--------|-------------|
| 👋 Hello World Agent | `project/hello-world` | First AI agent — basic LLM integration and chain structure |
| 🔎 Modern Search Agent | `project/search-agent` | Search agents using `create_agent` with Tavily, custom tools & structured outputs |
| 🧠 Agents Under The Hood | `project/agents-under-the-hood` | Deep dive into ReAct reasoning and acting patterns |
| 📄 RAG Gist | `project/rag-gist` | Core retrieval-augmented generation pipeline |
| 💻 Code Interpreter | `project/code-interpreter` | AI-powered code execution and analysis agent |

---

## 📚 What You'll Learn

- Building AI agents from scratch using LangChain v1.0+
- Tool calling and external API integrations (Tavily, OpenAI, Anthropic)
- RAG systems with vector databases (Pinecone, FAISS)
- Multi-step reasoning workflows with LangGraph
- Structured outputs and agent memory management
- Production-ready agent patterns and error handling

---

## ⚡ Quick Start

### Prerequisites

- Python 3.10+
- `uv`, `poetry`, or `pipenv` (not conda)
- Access to an LLM (OpenAI / Anthropic / Gemini / Ollama)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/rjayswal-pythonista/langchain-course
cd langchain-course

# 2. Checkout a project branch
git checkout project/hello-world

# 3. Install dependencies
uv sync

# 4. Set up environment variables
cp .env.example .env
# Add your API keys to .env

# 5. Run
uv run python main.py
```

### Environment Variables

```bash
OPENAI_API_KEY=your_openai_key
TAVILY_API_KEY=your_tavily_key          # for search agent
LANGCHAIN_API_KEY=your_langsmith_key    # optional, for tracing
LANGCHAIN_TRACING_V2=true               # optional
PYTHONPATH=$(pwd)
```

### Follow the Learning Path

Each branch is a self-contained project. Navigate commits chronologically:

```bash
git log --oneline        # see all lessons
git checkout <hash>      # jump to any lesson
```

---

## 🗂️ Tech Stack

| Layer | Tools |
|-------|-------|
| **AI Framework** | LangChain v1.0+, LangGraph |
| **LLMs** | OpenAI GPT-4, Anthropic Claude, Google Gemini, Ollama |
| **Vector DBs** | Pinecone, FAISS |
| **Tools & APIs** | Tavily Search, custom tool definitions |
| **UI** | Streamlit |
| **Language** | Python 3.10+ |

---

## 🏗️ Repository Structure

```
langchain-course/
├── main.py              # Entry point for each project
├── pyproject.toml       # Dependencies
├── .env.example         # Environment variable template
└── static/              # Static assets
```

Each `project/*` branch contains the full implementation of that project.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes with clear messages
4. Open a Pull Request against `main`

---

## 📄 License

Licensed under the [Apache License 2.0](LICENSE).

---

<div align="center">

**Built with ❤️ by [Roshan Jayswal](https://github.com/rjayswal-pythonista)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roshan-jayswal-ab4aa382/)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=flat-square&logo=googlechrome&logoColor=white)](https://roshanjayswal-github-io.vercel.app)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:roshanjayswal15@gmail.com)

</div>
