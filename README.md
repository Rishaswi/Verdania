# Verdania 🌿

**An intelligent plant care assistant powered by retrieval-augmented generation (RAG) and large language models.**

Verdania is a full-stack LLM application that provides personalized, knowledge-grounded plant care guidance. 
It combines semantic search over a plant care knowledge base with Claude/Llama's reasoning to deliver 
accurate, contextual recommendations for plant health, watering schedules, pest management, and growth optimization.

## Core Features

- **Retrieval-Augmented Generation (RAG)**: Hybrid approach combining vector embeddings with LLM reasoning
- **ChromaDB Vector Store**: Semantic search over curated plant care knowledge base
- **LangChain Integration**: Chain-based prompting, memory management, and tool orchestration
- **FastAPI Backend**: RESTful API with async support for scalable queries
- **Contextual Intelligence**: Multi-turn conversations with user plant profiles and history

## Tech Stack

- **Backend**: FastAPI, Python 3.10+
- **LLM**: LangChain (OpenAI/Groq/Anthropic Claude support)
- **Vector DB**: ChromaDB (embeddings + semantic search)
- **Storage**: JSON/PostgreSQL for user profiles & plant history
- **Deployment**: Docker, Railway/Render

## Use Cases

- Interactive plant diagnostics & health monitoring
- Personalized watering & fertilization schedules
- Pest & disease identification & treatment
- Seasonal care planning for indoor/outdoor gardens
