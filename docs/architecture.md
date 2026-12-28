# API-only chatbot architecture

## Purpose

Replace custom infrastructure only when a maintained project demonstrably provides better capability, quality, operability, or total cost. The chatbot remains an API service; no end-user UI is part of this scope.

## Proposed logical boundaries

```text
Clients
  |
  v
Stable API facade
  |-- authentication / tenant and owner identity
  |-- request validation / rate and capacity limits
  |-- v1-compatible JSON and SSE contract
  |
  v
Domain policy and evidence boundary
  |-- domain classification and clarification
  |-- deterministic risk policy
  |-- approved prepared answers
  |-- evidence authorization (supporting vs authoritative)
  |-- citation allow-list and response validation
  |
  v
Replaceable application backend adapter
  |-- Dify Chatflow API (primary POC candidate)
  |-- RAGFlow API (RAG-focused POC candidate)
  |-- existing v1 path (baseline / fallback during evaluation)
  |
  +--> Model provider(s): llama.cpp first; evaluate other OpenAI-compatible or native providers
  +--> Retrieval and document store: retain current pgvector path until a measured alternative wins
  |
  v
Persistence and audit
     conversation ownership, turn history, evidence metadata, policy decisions
```

This is a logical separation, not a mandate to deploy every box as a separate service. Start with a modular monolith or a thin facade plus one selected backend. Split services only when independent scaling, security, or operational ownership requires it.

## Non-negotiable invariants

- Domain/risk policy executes before any answer-generation route, including prepared answers and retrieval shortcuts.
- A high-risk request without sufficient authorized authoritative evidence must not invoke an LLM.
- Supporting information must never be relabeled as authoritative evidence.
- Citations must be drawn from the current request's allow-listed evidence; previous-turn citations are not reusable by default.
- Authenticated server-side identity determines conversation ownership. A caller-provided user or conversation owner field is not trusted.
- Conversation history is context, never evidence.
- Raw image bytes are transient unless an explicit retention policy is approved.
- Provider or framework changes must not change public API semantics or safety outcomes.
- Local/offline inference remains a supported mode.

## Candidate roles

### Dify — primary application-backend candidate

Evaluate its API-first Chatflow/Workflow capabilities, model integrations, knowledge APIs, conversation behavior, file handling, streaming, observability, and self-hosting. Prefer Chatflow over unconstrained Agent mode for the first parity experiment because explicit nodes make policy and evidence boundaries easier to inspect.

Dify must not own or override the forensic policy. Treat it as an orchestration and application runtime behind the domain boundary. Validate license conditions before any multi-tenant or redistributed deployment.

### RAGFlow — specialist RAG candidate

Evaluate document parsing, dataset ingestion, retrieval quality, reference metadata, filtering, and operational footprint. It may replace only the retrieval/document-ingestion subsystem if it beats the current Haystack + pgvector path. It is not presumed to replace authentication, domain policy, or the complete public API.

### Existing v1 — baseline and reusable domain logic

Preserve the tested policy, evidence, citation, prepared-answer, conversation ownership, and deployment behavior unless an explicit test demonstrates a defect or a replacement provides a better verified outcome.

## API contract

Keep the v1 public contract stable during the POC:

- `POST /api/v1/chat`
- `POST /api/v1/chat/stream` using SSE events
- `DELETE /api/v1/conversations/{conversation_id}`
- `GET /live`
- authenticated readiness endpoint

The facade maps the stable contract to a backend-specific API. Backend-native API keys and user identifiers remain server-side. Do not expose Dify or RAGFlow internal endpoints directly to existing clients.

## Replaceability

Define narrow interfaces for:
- `ChatBackend`: non-streaming and streaming completion.
- `ConversationStore`: owner-scoped create/read/append/delete.
- `Retriever`: query to ranked candidate evidence with provenance.
- `ModelProvider`: model invocation and capability declaration.
- `PolicyEngine`: deterministic decision and permitted action.

Use adapters, not a new plugin framework. Keep provider-specific settings in configuration. Avoid introducing LiteLLM unless the POC demonstrates that model routing, fallback, or provider normalization is needed beyond the existing OpenAI-compatible endpoint.

## Deployment

Keep Docker Compose and offline-first deployment as the reference. Assess candidate images, CPU/RAM/GPU use, persistent volumes, startup/health checks, migration and backup, secrets, network exposure, and whether the full runtime can be installed without Internet access.

## Decision rule

Do not select a platform by stars, feature count, or demo quality alone. Select the smallest reusable set that passes the POC acceptance criteria with lower maintenance burden than v1.
