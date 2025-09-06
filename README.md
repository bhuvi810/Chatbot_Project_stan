# STAN Conversational Chatbot (FastAPI + OpenAI + MongoDB + Redis)

A production-ready template for the **STAN Internship Challenge – Round 1**: a human‑like chatbot with **memory**, **context-aware tone**, **hallucination resistance**, and **scalability**.

## ✨ Features
- **Human-like interaction** with persona + tone adaptor (empathetic, playful, formal).
- **Long‑term memory** in MongoDB (profiles, facts, summaries, semantic memories).
- **Short‑term memory** in Redis (rolling conversation window per user).
- **Semantic recall** using OpenAI embeddings (stored per-user in MongoDB).
- **Hallucination resistance**: guardrails + “don’t fabricate” policy.
- **Identity consistency**: fixed bot persona; stays in character.
- **Cost controls**: message window truncation + periodic auto‑summaries.
- **Modular**: swap vector stores or LLMs easily.

> Built per the assignment PDF with **Python (FastAPI + OpenAI + MongoDB/Redis)** as requested.

## 🧱 Architecture
```
Client → FastAPI (/chat)
        ├── Redis (short‑term session context, last N turns)
        ├── MongoDB (users, memories, summaries, facts, semantic vectors)
        └── OpenAI Chat + Embeddings (prompt = persona + tone + memory + context)
```

- **Short-term memory**: Redis list `session:{user_id}` with capped length.
- **Long-term memory**: MongoDB collections:
  - `users` – profile {user_id, name, style, updated_at}
  - `memories` – {user_id, text, vector, kind, created_at, score}
  - `summaries` – {user_id, text, created_at}
- **Semantic recall**: embed the latest user message; fetch top‑K memories by cosine similarity.
- **Tone adaptation**: light-weight sentiment/mood detection (rule-based) + prompt guidance.
- **Stability**: consistent bot identity via system prompt; refusal to invent facts.

## 🚀 Quick Start

### 1) Prereqs
- Python 3.10+
- Docker (optional but recommended)
- OpenAI API key

### 2) Configure
```bash
cp .env.example .env
# edit .env and set OPENAI_API_KEY and DB connection strings
```

### 3) Run with Docker (Mongo + Redis + API)
```bash
docker compose up --build
# API at http://localhost:8000, docs at /docs
```

### 4) Or run locally
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 5) Try it
```bash
curl -X POST http://localhost:8000/chat   -H "Content-Type: application/json"   -d '{"user_id":"u1","message":"hi, I am Rahul and I love cricket"}'
```

Then test memory:
```bash
curl -X POST http://localhost:8000/chat   -H "Content-Type: application/json"   -d '{"user_id":"u1","message":"suggest something fun for tonight"}'
```

## 🧪 Validation Scenarios (from the PDF)
Use `tests/manual_scenarios.md` for exact prompts covering:
1. Long‑Term Memory Recall
2. Context‑Aware Tone Adaptation
3. Personalization Over Time
4. Response Naturalness & Diversity
5. Identity Consistency Under Pressure
6. Hallucination Resistance
7. Memory Stability Under Repetition

## 🧰 Swap Models / Providers
- Default: `gpt-4o-mini`. Change in `app/services/llm.py`.
- Embeddings: `text-embedding-3-small`.
- To use open-source LLMs later, replace `complete_chat()` in `llm.py`.

## 📂 Repo Layout
```
app/
  main.py
  schemas.py
  config.py
  services/
    llm.py
  store/
    mongo.py
    redis_store.py
  utils/
    memory.py
    mood.py
    prompts.py
tests/
  manual_scenarios.md
.env.example
requirements.txt
docker-compose.yml
```

## 📹 What to Record (2–5 min demo)
- Show `/chat` in Swagger UI (/docs).
- Prove recall across sessions (restart server; Mongo keeps memory).
- Show tone shift (sad → empathetic; roast → witty but safe).
- Show refusal to invent personal facts: “Did you see me yesterday?”

## 📝 Notes
- This template only stores vectors in Mongo and ranks in app memory for simplicity.
- For larger scale, add a vector DB (FAISS, Pinecone) in `store/` and switch in `memory.py`.

---

**Good luck!** Ship it, then attach:
- GitHub repo link
- Deployment link (optional)
- Demo video
- Architecture PDF (export README + diagrams, or adapt `README` content)
