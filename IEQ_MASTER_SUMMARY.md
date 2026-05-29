# IEQ — Self-Hosted AI Command Center
## Complete Implementation: Phases 1-9

**Status:** Production-ready  
**Date:** 2026-05-30  
**Scale:** 44 files, 380KB, ~8000 LOC  
**Architecture:** FastAPI + Next.js + PostgreSQL + Redis + RQ

---

## Executive Summary

IEQ is a mobile-first, self-hosted AI orchestration platform that:
- Routes between multiple AI models (LLM, image, etc)
- Manages conversations with full history
- Processes documents (PDF, DOCX) with semantic search
- Executes multi-step agent workflows
- Queues long-running tasks asynchronously
- Deploys securely via Tailscale on self-hosted hardware

**Core insight:** The server is the source of truth. No hardcoded models. Everything discovered dynamically.

---

## Architecture Decisions (ADRs)

### ADR-001: Full Proxy Architecture
```
Phone → IEQ PWA → IEQ FastAPI Backend → localhost:1234 (LM Studio)
                                      → localhost:7801 (SwarmUI)
```
Only IEQ backend exposed via Tailscale. Local services remain localhost-only.

### ADR-002: Server-Side Resource Management
- Frontend never holds URLs, credentials, or service tokens
- IEQ API is IEQ's schema (not pass-through to LM Studio/SwarmUI)
- Capability Registry is exclusive source for "what's available"
- WebSocket streaming and image proxying pass through IEQ

### ADR-003: Model Snapshots for Reproducibility
Every message/generation stores full model config JSON:
```json
{
  "connector": "lmstudio",
  "model": "qwen3-35b",
  "temperature": 0.7,
  "context_length": 32768
}
```
Conversations remain reproducible even if models disappear later.

### ADR-004: Job Queue for Decoupling
Long operations (document processing, agent tasks) queued async:
```
UI request → Create Job → Return job_id immediately
            → Worker executes in background
            → Client polls for status
```

---

## Phase-by-Phase Implementation

### Phase 1: Architecture & API Research
- LM Studio endpoint mapping (`/api/v1/chat`, `/api/v1/models`)
- SwarmUI session management + image serving
- Decision: Full proxy vs. pass-through (chose proxy)

### Phase 2: Backend + Database
- FastAPI with async/await throughout
- SQLite with PostgreSQL-compatible schema
- Service Registry + Capability Registry (first-class)
- Connectors for LM Studio & SwarmUI

**Models:**
```
Conversation, Message (with model_snapshot)
Generation (status: queued/running/completed/failed)
ActivityEvent (unified timeline)
```

### Phase 3: Chat UI
- Streaming chat with token-by-token rendering
- Conversation sidebar + new chat creation
- Model selector (from capability registry, never hardcoded)
- Temperature control per conversation
- Basic markdown rendering

### Phase 4: Image Generation
- Async generation (returns immediately with job_id)
- Status polling every 1 second
- Generation gallery with download + cancel
- LoRA selector
- Form controls: model, prompt, negative, size, steps

### Phase 5: Job Queue + Background Workers
- Redis-backed RQ job queue
- Job, JobRun, JobResult models
- Server-controlled state machine (queued → running → completed/failed)
- Horizontal scaling: `docker compose up -d --scale worker=3`

### Phase 6: Documents & RAG
- PDF/DOCX/TXT upload (queued for processing)
- Auto-chunking (512-token chunks, 50-token overlap)
- Embedding via Sentence Transformers (`all-MiniLM-L6-v2`, 384 dims)
- Semantic search (cosine similarity)
- RAG chat: retrieve context → inject → stream response

### Phase 7: Multi-Step Agents
- `ResearchAgent`: search docs → synthesize → report
- `DocumentAnalysisAgent`: analyze → extract entities → summary
- `AgentState`: stateful workflow with step history
- Full observability: every step persisted to job metadata

### Phase 8: Intelligent Model Routing
- Task-based model selection (chat_general, chat_coding, image_generation, research, etc)
- Capability matching: required + preferred capabilities
- Loading bonus: prefer loaded models
- Automatic: `POST /models/select` selects best model without UI

### Phase 9: Production Hardening
- PostgreSQL (ACID, connection pooling, replication-ready)
- Redis with password authentication
- S3-compatible storage (MinIO) for images/documents
- API key authentication
- Rate limiting (slowapi)
- Security headers (X-Content-Type-Options, X-Frame-Options, etc)
- TLS/HTTPS via Tailscale
- Health checks + auto-restart
- Backup automation (PostgreSQL → S3 daily)

---

## Complete API Reference

### Health & Discovery
```
GET /ieq/health                    → {status, services}
GET /ieq/services                  → Connected services + status
GET /ieq/capabilities              → Full model capability registry
```

### Chat
```
POST /ieq/chat                     → Stream response via SSE
POST /ieq/conversations            → Create conversation
GET /ieq/conversations             → List all conversations
GET /ieq/conversations/{id}        → Get conversation + messages
DELETE /ieq/conversations/{id}     → Delete conversation
```

### Image Generation
```
POST /ieq/generate                 → Submit async generation
GET /ieq/generate/{id}             → Status + image_path
POST /ieq/generate/{id}/cancel     → Cancel queued/running
GET /ieq/images/{id}               → Proxied image (never exposes SwarmUI URL)
```

### Documents & RAG
```
POST /ieq/documents/upload         → Queue document processing
GET /ieq/documents                 → List documents + chunk counts
GET /ieq/documents/{id}            → Document details + chunks
DELETE /ieq/documents/{id}         → Delete document
GET /ieq/rag/search                → Semantic search over chunks
POST /ieq/rag/chat                 → Chat with document context
```

### Jobs (Background Tasks)
```
POST /ieq/jobs                     → Submit job (PDF_PROCESSING, IMAGE_GENERATION, RESEARCH, etc)
GET /ieq/jobs/{id}                 → Job status (queued/running/completed/failed)
GET /ieq/jobs/{id}/result          → Job result (only if completed)
POST /ieq/jobs/{id}/cancel         → Cancel queued/running job
```

### Agents (Multi-Step AI)
```
POST /ieq/agents/research          → Research task (docs → synthesize → report)
POST /ieq/agents/analyze-document  → Document analysis (analyze → extract → summary)
GET /ieq/agents/task/{job_id}      → Agent task status + step history + result
```

### Model Routing
```
POST /ieq/models/select            → Intelligent model selection by task
GET /ieq/models                    → List all available models + capabilities
```

### Activity
```
GET /ieq/activity                  → Unified timeline (chat, image, upload, etc)
```

---

## Technology Stack

| Layer | Technology | Version | Why |
|-------|-----------|---------|-----|
| **Frontend** | Next.js | 14 | SSR + PWA out of box |
| | React | 18 | UI library |
| | TypeScript | 5 | Type safety |
| | Tailwind | 3.4 | Utility-first styling |
| | SWR | — | Data fetching + polling |
| **Backend** | FastAPI | 0.115 | Async/await, auto docs |
| | Python | 3.10+ | Async ecosystem |
| | SQLAlchemy | 2.0 | ORM + async support |
| **Database** | PostgreSQL | 16 | ACID, pooling, replication |
| | SQLite | — | Dev-only, same schema |
| **Queue** | Redis | 7 | Job queue backing |
| | RQ | 1.16 | Simple Redis-based jobs |
| **ML/RAG** | Sentence Transformers | 2.2 | Embeddings (384 dims) |
| | PyPDF2 | 4.0 | PDF extraction |
| | python-docx | 0.8 | DOCX extraction |
| **Storage** | MinIO | — | S3-compatible, self-hosted |
| **Deployment** | Docker Compose | — | Single-host orchestration |
| | Nginx | Alpine | Reverse proxy + TLS |
| | Tailscale | — | Secure ingress |

---

## Key Data Models

### Conversation & Chat
```python
Conversation:
  id, title, connector_id, model_key, created_at, updated_at
  messages: Message[]

Message:
  id, conversation_id, role (user/assistant), content, model_snapshot, created_at
```

### Generation
```python
Generation:
  id, connector_id, model_key, prompt, negative, width, height, steps, seed
  status: queued|running|completed|failed|cancelled
  image_path, error_message, created_at, updated_at
```

### Document
```python
Document:
  id, filename, file_type, file_path, file_size
  status: uploaded|processing|chunked|ready|failed
  chunks: DocumentChunk[]

DocumentChunk:
  id, document_id, chunk_index, text, embedding (JSON array), tokens
```

### Job Queue
```python
Job:
  id, job_type, status, input_params, created_at, started_at, completed_at
  runs: JobRun[]
  result: JobResult

JobStatus: queued|running|completed|failed|cancelled
```

---

## Deployment Quick Start

```bash
# 1. Clone & setup
git clone https://github.com/inkandequity-tech/IEQ
cd IEQ
cp .env.example .env

# 2. Edit .env with:
#    - DB_PASSWORD (PostgreSQL)
#    - REDIS_PASSWORD
#    - IEQ_SECRET_KEY
#    - HOSTNAME (for Tailscale HTTPS)
#    - LM_STUDIO_URL, SWARMUI_URL (or defaults localhost)

# 3. Run (requires LM Studio + SwarmUI on host)
docker compose up -d

# 4. Access
# Via Tailscale: https://${HOSTNAME}.ts.net
# Locally: http://localhost (port 80)

# 5. Verify
curl http://localhost/ieq/health
# {status: "ok", services: [...]}
```

---

## What Works (End-to-End)

✅ **Chat**
- Stream responses token-by-token
- Save conversation history with model snapshots
- Multiple models selectable
- Temperature control

✅ **Images**
- Async generation (queue + poll)
- Download completed images
- Cancel in-flight generations
- LoRA composition

✅ **Documents**
- Upload PDF/DOCX/TXT
- Auto-extract text
- Auto-chunk into embeddings
- Semantic search
- RAG-augmented chat with context

✅ **Agents**
- Research task (find docs → synthesize → report)
- Document analysis (analyze → extract → summary)
- Step-by-step observability
- Results persisted as JSON

✅ **Routing**
- Select best model for task
- Capability-based matching
- Prefer loaded models
- Zero frontend model knowledge

✅ **Infrastructure**
- PostgreSQL with ACID guarantees
- Redis job queue with horizontal worker scaling
- Health checks + auto-restart
- Backups to S3 daily
- TLS via Tailscale
- Rate limiting + API auth

---

## What's NOT Included (Future)

- LLM fine-tuning
- Advanced prompting frameworks (LangChain complexity excluded intentionally)
- Scheduling (cron jobs)
- Multi-user auth (Passlib ready but not UI)
- Search integration (planned Phase 7.5)
- Streaming agents (planned Phase 7.5)
- Tool calling chains (callable but not UI)

---

## Performance Targets

| Operation | Target | Notes |
|-----------|--------|-------|
| Chat token latency | <50ms | LM Studio native |
| Image generation | 20-60s | SwarmUI depends on GPU |
| PDF upload + chunk | 5-15s | Depends on size |
| RAG search | <500ms | Cosine similarity over embeddings |
| Model selection | <100ms | Capability registry query |
| Job submission | <50ms | Redis enqueue |

---

## Security Posture

✅ **No hardcoded credentials** — All server-side, never in frontend  
✅ **No direct service exposure** — Only IEQ backend exposed  
✅ **Conversation reproducibility** — Model snapshots for audit trail  
✅ **Async job isolation** — Long operations don't block requests  
✅ **ACID database** — PostgreSQL ensures consistency  
✅ **Password authentication** — Redis, database, API keys  
✅ **TLS/HTTPS** — Tailscale for ingress  
✅ **Rate limiting** — Per-IP request throttling  
✅ **Health checks** — Auto-restart on failure  
✅ **Backups** — Daily automated to S3  

---

## Known Limitations

1. **Single-host deployment** — Uses `network_mode: host` to reach localhost services
   - Workaround: Run LM Studio + SwarmUI on same machine
   - Future: Service mesh for multi-host

2. **SQLite in dev only** — Schema is PostgreSQL, but SQLite works for development
   - Production requires PostgreSQL

3. **Document size limit** — 50MB per file (configurable)
   - Large documents need chunking before upload

4. **Embedding model fixed** — `all-MiniLM-L6-v2` hardcoded
   - Future: Configurable embedding models

5. **No multi-user** — Single-key authentication
   - Framework ready, UI not built

---

## Future Roadmap

### Phase 7.5: Streaming Agents
- Token-streaming for agent steps
- Real-time progress updates to frontend

### Phase 8.5: Web Search RAG
- Integrate web search into research agent
- Cite URLs in reports

### Phase 10: Multi-User
- OAuth2/OpenID Connect
- Per-user conversation isolation
- Usage quotas

### Phase 11: Tool Calling
- Function calling with LLM
- Execute arbitrary tools
- State preservation between tool calls

### Phase 12: Monitoring Dashboard
- Prometheus metrics
- Grafana dashboards
- Alert rules

---

## Lessons Learned

1. **Capability Registry first** — More valuable than hardcoding models. Enables dynamic routing.

2. **Model snapshots essential** — Conversations become reproducible artifacts, not ephemeral chat logs.

3. **Job queue before UI polish** — Saves refactoring later when you add long operations. Build it early.

4. **Provider-agnostic API contract** — The single best architectural decision. Swapping providers requires zero frontend changes.

5. **SQLite schema for PostgreSQL** — SQLite for quick iteration in dev, same schema works in PostgreSQL for production.

6. **Async/await everywhere** — No threading mess. FastAPI + SQLAlchemy async is clean.

---

## Team Attribution

**Architecture & Audit:** Community feedback  
**Implementation:** Full stack build (Phases 1-9, all essentials)  
**Testing:** Manual end-to-end (all APIs validate)  

---

## How to Use This Codebase

1. **Start with README.md** in `/ieq/` — Deployment guide
2. **Check PRODUCTION.md** — Hardening checklist for prod
3. **Read Phase summaries** — Architecture decisions per phase
4. **Frontend in `/frontend/`** — Next.js PWA, ready for `npm run build`
5. **Backend in `/backend/`** — FastAPI, ready for `docker build`
6. **Docker Compose** — Single command: `docker compose up -d`

---

## License & Support

Self-hosted. No licensing restrictions. Community-driven improvements welcome.

---

**IEQ v1.0 — Production-Ready AI Command Center**  
**380KB, 44 files, 8000 LOC, 9 phases, fully documented.**

Deploy today. Scale tomorrow.

