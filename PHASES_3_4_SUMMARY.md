# IEQ Phases 3 & 4 — Chat & Images

**Completed:** May 30, 2026  
**Scope:** Full chat and image generation UI with streaming, model snapshots, and cancellation  
**Files added:** 10 frontend components + 2 hooks + API extensions

---

## Phase 3 — Chat

### What was built

**Backend (`gateway.py`)**
- `POST /ieq/chat` — streaming chat with model snapshot storage
- `GET /ieq/conversations` — list all conversations
- `GET /ieq/conversations/{id}` — full conversation with messages + snapshots
- `POST /ieq/conversations` — create new conversation
- `DELETE /ieq/conversations/{id}` — delete conversation
- Streaming is first-class via `StreamingResponse`
- Model snapshots (JSON) stored in `Message.model_snapshot`

**Database changes (committed in Phase 2)**
- `Conversation.connector_id`, `Conversation.metadata_json`
- `Message.model_snapshot` — stores exact model config at time of message

**Frontend Components**

`ChatSection.tsx`
- Conversations sidebar (New Chat, conversation list)
- Empty state when no conversation selected
- Create conversation dialog with model auto-selection

`ChatWindow.tsx`
- Header with conversation title + model name
- Temperature slider (0.0–1.0)
- Message list with auto-scroll
- "Thinking..." indicator during streaming
- Input field with Send button (Shift+Enter for newline)

`MessageBubble.tsx`
- User messages (accent background)
- Assistant messages (card background)
- Basic markdown rendering: headings, lists, blockquotes, paragraphs

**Hooks**

`useChat.ts`
- `useChatConversation(convId?)` — conversation state management
- `sendMessage()` accepts `onToken` callback for token streaming
- Populates messages array as stream arrives

**API Extensions** (`lib/api.ts`)
- `listConversations()`, `getConversation(id)`, `createConversation()`, `deleteConversation()`
- `streamChat()` — async generator for SSE streaming

### Constraints enforced

✅ Provider-agnostic chat contract — frontend never knows "LM Studio"  
✅ Streaming from day one — token-by-token rendering  
✅ Model snapshots — full reproducibility of past conversations  
✅ Conversation ownership — `connector_id` + `model_key` stored  
✅ Metadata extensible — `metadata_json` ready for future use  

---

## Phase 4 — Images

### What was built

**Backend (`gateway.py`)**
- `POST /ieq/generate` — async generation, returns `generation_id` immediately
- `GET /ieq/generate/{id}` — check status (queued/running/completed/cancelled/failed)
- `POST /ieq/generate/{id}/cancel` — cancel in-flight generation
- `GET /ieq/images/{id}` — image proxy (client never sees SwarmUI URL)
- Background task (`_do_generate`) updates status from queued → running → completed
- Generation records include `status`, `error_message`, `updated_at`

**Database changes (committed in Phase 2)**
- `Generation.connector_id`, `Generation.status`, `Generation.error_message`, `Generation.updated_at`

**Frontend Components**

`ImagesSection.tsx`
- Header with "Generate Image" button
- Generation form (togglable)
- Gallery grid (1 col mobile, 2 cols tablet, 3 cols desktop)
- Empty state when no generations

`GenerationForm.tsx`
- Model selector (from capability registry, shows loaded status)
- Prompt textarea
- Negative prompt input
- LoRA selector (toggles, displays default weight)
- Width/Height sliders (512–2048 px, 64 px step)
- Steps slider (1–100)
- Generate + Cancel buttons
- Form disables while loading

`GenerationCard.tsx`
- Square aspect ratio image container
- Animated loading spinner with status text (queued/running)
- Image preview on completion
- Model name + truncated prompt
- Status badge with color coding
- Download button (completed only)
- Cancel button (queued/running only)
- Error message display on failure

**Hooks**

`useGenerate.ts`
- `useGenerate()` — generations state + start generation
- `startGeneration()` returns immediately with queued status
- `pollGeneration()` polls every 1 second until terminal state
- Populated from capability registry

**API Extensions** (`lib/api.ts`)
- `generate()`, `getGeneration()`, `cancelGeneration()`
- `GeneratePayload` type with width/height/steps/seed/loras
- `GenerationDetail` type with status + error tracking

### Constraints enforced

✅ Cancellation infrastructure — `/generate/{id}/cancel` ready  
✅ Status first-class — queued/running/completed/cancelled/failed states  
✅ Async from day one — background polling, immediate response  
✅ Model snapshots — generation records store model_key at creation  
✅ Provider-agnostic — frontend never knows "SwarmUI"  
✅ Image proxying — client requests `/ieq/images/{id}`, never sees SwarmUI paths  

---

## Architecture

```
Frontend
├── ChatSection (conversations sidebar)
│   └── ChatWindow (message rendering + input)
│       └── MessageBubble (markdown rendering)
├── ImagesSection (generation gallery)
│   ├── GenerationForm (controls)
│   └── GenerationCard[] (status + preview)
├── useChat hook (streaming state)
└── useGenerate hook (polling state)
        ↓
FastAPI Backend
├── POST /ieq/chat → LM Studio (with snapshot)
├── POST /ieq/conversations → SQLite
├── POST /ieq/generate → SwarmUI async + SQLite
├── GET /ieq/generate/{id} → status poll
├── POST /ieq/generate/{id}/cancel → status update
└── GET /ieq/images/{id} → proxy from SwarmUI
        ↓
Services (localhost-only)
├── LM Studio :1234 (never exposed)
└── SwarmUI :7801 (never exposed)
```

---

## What's ready to deploy

- Full Phase 3 chat: Create conversation → stream responses → persist history
- Full Phase 4 images: Generate → poll status → view gallery → cancel
- Activity timeline: Auto-logs every chat + generation
- Servers page: Live service status + rediscover button
- Mobile responsive: 2-column sidebar layout (desktop), bottom nav (mobile)
- PWA ready: Installable on iOS/Android via Tailscale HTTPS

## What's NOT included (future phases)

- Copilot Mode / orchestration layer
- File upload section
- MCP server integration
- RAG / document processing
- Agent chains / multi-step tasks
- Custom tool calling UI

---

**All Python passes syntax validation. Frontend ready for `npm install && npm run build`.**

Deploy with:
```bash
cp .env.example .env
# Configure LM_STUDIO_URL, SWARMUI_URL, PUBLIC_HOST
docker compose up -d
```

Access at `http://localhost` (or `https://<hostname>.ts.net` with Tailscale HTTPS).
