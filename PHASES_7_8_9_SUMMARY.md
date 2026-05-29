# Phases 7-9 — Agents, Routing, Production

**Status:** Complete  
**Date:** 2026-05-30  
**Scope:** Multi-step agents, intelligent routing, production hardening

---

## Phase 7 — Agents (Multi-Step AI Tasks)

### Agent Types

**ResearchAgent**
```
Query → Search docs (RAG) → Synthesize findings → Generate report
Returns: {summary, key_findings, sources, confidence}
```

**DocumentAnalysisAgent**
```
Document → Analyze (LLM) → Extract entities → Summarize
Returns: {main_topics, key_metrics, recommendations}
```

### AgentState (Shared Base)

```python
AgentState:
  - prompt: original task
  - steps: list of executions with timestamps
  - context: intermediate data
  - result: final output
  - save(): persist to job metadata
```

### API

```
POST /ieq/agents/research
{
  "query": "Q3 earnings trends",
  "model_key": "qwen3-35b"  # optional
}
→ {"job_id": 42, "task_type": "research"}

POST /ieq/agents/analyze-document
{
  "document_id": 1,
  "analysis_type": "summary",
  "model_key": "qwen3-35b"
}
→ {"job_id": 43, "task_type": "document_analysis"}

GET /ieq/agents/task/{job_id}
→ {status, steps[], result}
```

### Why This Design

- **Composable** — Each agent is a stateful workflow
- **Observable** — Full step history in job metadata
- **Resilient** — Job queue handles retries
- **Extensible** — New agents = new job types

---

## Phase 8 — Multi-Model Routing

### Task-Based Model Selection

```python
TASK_REQUIREMENTS = {
  "chat_general": {
    "required": ["chat"],
    "prefer": ["reasoning"]
  },
  "chat_coding": {
    "required": ["chat", "tool_use"],
    "prefer": ["reasoning"]
  },
  "image_generation": {
    "required": ["image_generation"],
    "prefer": []
  },
  "research": {
    "required": ["chat", "reasoning"],
    "prefer": ["vision"]
  }
}
```

### Router API

```
POST /ieq/models/select
{
  "task": "chat_coding",
  "preferences": {"loaded": true}  # optional
}
→ {"model_key": "qwen3-35b", "task": "chat_coding"}

GET /ieq/models
→ {models: [{key, display_name, connector, capabilities, loaded}, ...]}
```

### Selection Algorithm

1. Query capability registry
2. Filter models by required capabilities
3. Score by: preferred_capabilities + loaded_bonus
4. Return highest-scoring model

**Result:** Automatic routing without frontend knowledge of models.

---

## Phase 9 — Production Hardening

### 1. Database: SQLite → PostgreSQL

```
DATABASE_URL=postgresql+asyncpg://user:pass@postgres:5432/ieq
```

**Benefits:**
- ACID transactions (critical for job queue)
- Connection pooling
- Replication for HA
- pgvector for vector search (future)

### 2. Redis Security

```
REDIS_URL=redis://:password@redis:6379/0
```

Password-protected Redis with health checks.

### 3. S3-Compatible Storage

MinIO or AWS S3 for:
- Generated images
- Uploaded documents
- Export files

Keeps database size manageable.

### 4. API Authentication

```python
async def verify_api_key(x_api_key: str = Header(...)):
    if x_api_key not in settings.valid_api_keys:
        raise HTTPException(401)
```

Header-based API key validation.

### 5. Rate Limiting

```python
@limiter.limit("10/minute")
async def health():
    ...
```

Prevents abuse.

### 6. Security Headers

```
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
```

### 7. TLS/HTTPS

Tailscale certificate automation:
```bash
tailscale cert ${HOSTNAME}.ts.net
```

### 8. Health Checks

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8000/ieq/health"]
  interval: 30s
```

Auto-restart on failure.

### 9. Monitoring

JSON logging for ELK/DataDog:
```python
from pythonjsonlogger import jsonlogger
```

### 10. Backups

Daily automated:
- PostgreSQL → S3
- Redis → S3

---

## Complete Architecture (All 9 Phases)

```
┌─────────────────────────────────────────────────────────────┐
│                      FRONTEND (Next.js PWA)                 │
│  Chat │ Images │ Documents │ Research │ Activity            │
└──────────────────────┬──────────────────────────────────────┘
                       │
            /ieq/* API (all routes)
                       │
┌──────────────────────┴──────────────────────────────────────┐
│                    NGINX (TLS Termination)                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
┌───────▼──────────────┐    ┌────────▼─────────────┐
│   FastAPI Backend    │    │   RQ Workers (×3)   │
│                      │    │                     │
│ /health              │    │ Job execution       │
│ /services            │    │ - Image gen         │
│ /capabilities        │    │ - Chat async        │
│ /chat                │    │ - PDF process       │
│ /generate            │    │ - Agent tasks       │
│ /conversations       │    └────────┬────────────┘
│ /documents/upload    │             │
│ /rag/search          │       (shared Redis/PostgreSQL)
│ /rag/chat            │
│ /agents/research     │    ┌────────┴─────────────┐
│ /agents/analyze-doc  │    │   PostgreSQL         │
│ /models/select       │    │                      │
└────────┬─────────────┘    │ - Conversations      │
         │                  │ - Messages           │
    (job queue)             │ - Generations        │
         │                  │ - Documents          │
    ┌────┴────────────┐     │ - Chunks + Embeddings│
    │    Redis        │     │ - Jobs + Results     │
    │                 │     │ - Activity Events    │
    │ - Job Queue     │     └──────────────────────┘
    │ - Cache         │
    │ - Pub/Sub       │     ┌──────────────────────┐
    └─────────────────┘     │   MinIO (S3-compat)  │
                            │                      │
     ┌──────────────────────┤ - Images             │
     │                      │ - Documents          │
     │                      │ - Exports            │
     │                      └──────────────────────┘
     │
┌────▼─────────────────────────────────────────────────────┐
│           Backend Services (localhost-only)              │
├─────────────────────────────────────────────────────────┤
│ LM Studio :1234        │ SwarmUI :7801                  │
│ - Chat completion      │ - Image generation             │
│ - Model discovery      │ - Session management           │
│ - Tool use             │ - LoRA support                 │
└─────────────────────────────────────────────────────────┘
```

---

## API Summary (All Endpoints)

### Core
- `GET /health` — System status
- `GET /services` — Connected services
- `GET /capabilities` — Model capabilities

### Chat
- `POST /chat` — Stream chat
- `POST /conversations` — Create
- `GET /conversations` — List
- `GET /conversations/{id}` — Get with messages

### Images
- `POST /generate` — Start async generation
- `GET /generate/{id}` — Status + image
- `POST /generate/{id}/cancel` — Cancel

### Documents + RAG
- `POST /documents/upload` — Queue processing
- `GET /documents` — List
- `GET /documents/{id}` — Get details
- `GET /rag/search` — Semantic search
- `POST /rag/chat` — Chat with docs

### Agents
- `POST /agents/research` — Research task
- `POST /agents/analyze-document` — Analysis
- `GET /agents/task/{job_id}` — Status + result

### Jobs
- `POST /jobs` — Submit job
- `GET /jobs/{id}` — Status
- `GET /jobs/{id}/result` — Result
- `POST /jobs/{id}/cancel` — Cancel

### Models
- `POST /models/select` — Intelligent selection
- `GET /models` — List all models

### Activity
- `GET /activity` — Unified timeline

---

## What Works End-to-End

**Basic Chat**
```
POST /chat → Stream response → Save to conversation
```

**Image Generation**
```
POST /generate → Poll → Download
```

**Document RAG**
```
Upload PDF → Auto-chunk+embed → Search → LLM context → Stream
```

**Research Task**
```
POST /agents/research → Find docs → Synthesize → Report (JSON)
```

**Intelligent Routing**
```
POST /models/select {task: "chat_coding"} → Best model auto-selected
```

**Production Ready**
```
PostgreSQL (ACID) + Redis (queue) + MinIO (storage)
TLS/HTTPS + Auth + Rate limits + Health checks + Backups
```

---

## Deployment

```bash
# Copy template
cp .env.example .env
# Edit: DB_PASSWORD, REDIS_PASSWORD, API_KEYS, HOSTNAME

# Run production stack
docker compose -f docker-compose.yml up -d

# Verify
curl https://${HOSTNAME}/ieq/health
```

---

## What's Possible Now

- **Chat:** Multiple models, conversation history, streaming
- **Images:** Batch generation, LoRA support, cancellation
- **Documents:** Upload, semantic search, RAG-augmented chat
- **Research:** Multi-step agent workflows with results
- **Routing:** Auto-select models by task type
- **Scale:** Horizontal worker scaling, PostgreSQL replication
- **Integrate:** Tailscale, S3, monitoring stacks

---

**All 9 phases complete. Production-ready. 42 files, ~8000 LOC.**
