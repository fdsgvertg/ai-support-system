# Advanced AI Customer Support System

End-to-end AI-powered customer support that **ingests** queries (chat / email), **classifies** intent & urgency, **retrieves** answers via RAG from a knowledge base, **drafts** replies, and either **auto-resolves** simple tickets or **escalates** complex ones to humans with full context + suggested replies.

Includes a React agent dashboard (queue, confidence scores, analytics) and WebSocket endpoints for live chat.

## Architecture

```
Customer (Chat / Email)
        │
        ▼
┌───────────────────┐
│  FastAPI Backend  │
│  - Classification │
│  - RAG (Chroma)   │
│  - Draft reply    │
│  - Auto / Escalate│
└─────────┬─────────┘
          │
    ┌─────┴─────┐
    ▼           ▼
 Auto-resolve   Escalate → Agent Dashboard
 (AI reply)     (suggested reply + context)
```

**Tech stack**

| Layer            | Choice                                      |
|------------------|---------------------------------------------|
| API              | Python · FastAPI · WebSockets               |
| AI / RAG         | LangChain · Chroma (local vector DB)        |
| LLM (optional)   | OpenAI GPT-4o-mini (falls back to rules)    |
| Database         | SQLite via SQLAlchemy (swap for PostgreSQL) |
| Frontend         | React · Vite · modern dark UI               |
| Real-time        | WebSockets (`/ws/chat/{id}`, `/ws/agents`)  |

> **Note:** The system runs fully offline with deterministic rule-based classification + FakeEmbeddings. Set `OPENAI_API_KEY` to unlock real LLM classification and reply drafting.

## Quick Start

### 1. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Optional – real LLM
export OPENAI_API_KEY=sk-...

python run.py
# → http://localhost:8000
# → Interactive docs: http://localhost:8000/docs
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
# → http://localhost:5173
```

### 3. Demo flow

1. Open **Customer Chat** in the dashboard.
2. Send a message (or click an example):
   - “How do I reset my password?” → usually **auto-resolved**
   - “I need a refund… this is urgent!” → **escalated**
3. Switch to **Ticket Queue** – see status, intent, urgency, AI confidence.
4. Open a ticket → full conversation history, AI summary, suggested reply, one-click “Use this reply”.
5. **Analytics** shows auto-resolve rate, intent/urgency breakdowns.

## API Highlights

| Method | Path                         | Description                          |
|--------|------------------------------|--------------------------------------|
| POST   | `/api/tickets`               | Ingest new query (chat/email)        |
| POST   | `/api/tickets/{id}/messages` | Multi-turn customer message          |
| GET    | `/api/tickets`               | Queue (filter by status)             |
| GET    | `/api/tickets/{id}`          | Full context package for agent       |
| POST   | `/api/tickets/{id}/agent-reply` | Agent reply (+ optional resolve)  |
| GET    | `/api/analytics`             | Resolution metrics                   |
| GET    | `/api/knowledge/search?q=`   | Direct RAG search                    |
| WS     | `/ws/chat/{ticket_id}`       | Live customer chat                   |
| WS     | `/ws/agents`                 | Agent real-time notifications        |

## Knowledge Base

Place `.md` / `.txt` files under `backend/knowledge/`. On first start they are chunked and indexed into Chroma (`backend/chroma_db/`).

Sample content is already included (`faqs.md`, `policies.md`).

## Multi-turn Memory

All messages are stored per ticket and per customer. When a new message arrives the full conversation history is passed to the drafter so replies stay context-aware.

## Production Notes

- Swap SQLite → PostgreSQL by changing the SQLAlchemy URL.
- Replace Chroma with Pinecone / Weaviate by updating `rag.py`.
- Add authentication (JWT) for agent endpoints.
- Run behind a reverse proxy; enable HTTPS for WebSockets.
- Set stricter CORS origins.
- Add rate limiting and input sanitization.

## Project Layout

```
ai-support-system/
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI + WebSockets
│   │   ├── models.py        # SQLAlchemy models
│   │   ├── database.py
│   │   ├── rag.py           # Chroma RAG
│   │   ├── ai_service.py    # Classify + draft
│   │   └── ticket_service.py
│   ├── knowledge/           # Source docs for RAG
│   ├── run.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/           # Dashboard, Queue, Detail, Chat, Analytics
│   │   ├── api.js
│   │   └── App.jsx
│   └── package.json
└── README.md
```

Built as a complete, runnable prototype of an Advanced AI Customer Support System.
