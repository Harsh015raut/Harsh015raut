<h1 align="center">Harsh Raut</h1>
<p align="center"><b>AI Engineer · LLM systems · MCP · RAG</b><br/>Pune, India</p>

<p align="center">
  <a href="mailto:harsh015raut@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/harsh-raut-a3a115265/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="https://medium.com/@harsh015raut"><img src="https://img.shields.io/badge/Medium-000000?style=flat-square&logo=medium&logoColor=white" /></a>
</p>

---

### What I build

I build the backend for **production LLM products** at **Publicis Sapient**. My current project is the backend of **Nissan's conversational AI assistant**, which is live in 6 markets across Europe and Australia, with more on the way.

- **Chat orchestration in FastAPI:** locale resolution → intent detection → MCP tool selection → retrieval → grounded generation
- **MCP tools over live product APIs** (models, grades, pricing, offers, dealers), versioned v1–v3
- **RAG guardrails** to keep answers grounded and on-brand
- **SSE token streaming** with interactive UI cards
- **Redis caching + PostgreSQL** for config and chat history
- **New markets added through configuration**, not code changes

Before this, I built an **MCP server (FastMCP)** that connects Claude to a FastAPI research platform, and **fine-tuned LLaMA 3.1-8B with PEFT** for search-intent classification at Bajaj Finserv.

*(That client work is in private repos. The projects below are my own.)*

---

### Projects

| Project | What it is | Stack |
|---|---|---|
| **[TalkLingo](https://github.com/Harsh015raut/TalkLingo-Prod)** | Deployed AI language-learning app | GenAI · NLP · Full-stack |
| **[Gemini Applications](https://github.com/Harsh015raut/Gemini-Applications)** | Apps built on the Gemini API | Gemini · Python · Streamlit |
| **[LangGraph Multi-Agent Workflows](https://github.com/Harsh015raut/Langgraph-Tutorial-Projects)** | Agentic workflows and multi-agent patterns | LangGraph · LangChain |
| **[RAG & Agents with LangChain](https://github.com/Harsh015raut/Langchain-Tutorials-)** | RAG pipelines and agent architectures | LangChain · Vector DBs |
| **[Bank Churn Predictor](https://github.com/Harsh015raut/Bank-Churn-Predictor)** | Churn model on 100k+ records, comparing LR / RF / XGBoost / SVM | scikit-learn · XGBoost |

<sub>More: [IMDB Sentiment (RNN)](https://github.com/Harsh015raut/IMDB-RNN-Sentiment-Analysis) · [Diamond Price Prediction](https://github.com/Harsh015raut/DiamondPricePrediction) · [Credit Score Classifier](https://github.com/Harsh015raut/-Credit-Score-Classifier) · [PyTorch Tutorials](https://github.com/Harsh015raut/Pytorch-Tutorials)</sub>

---

### Stack I use day to day

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP%20%2F%20FastMCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-6366F1?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face%20PEFT-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%2B%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Langfuse](https://img.shields.io/badge/Langfuse-000000?style=flat-square)

---

### Currently working on

- An open-source **MCP server + RAG eval harness**: tools, guardrails and an evaluation suite, built the way I'd build it in production
- Retrieval quality: hybrid search, re-ranking and evaluation
- Sharpening fundamentals: data structures & algorithms, system design

<sub>Always happy to talk about LLM systems in production. Email or LinkedIn above.</sub>
