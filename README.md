# Chatbot

API-only backend modernization project.

The goal is to evolve the existing chatbot backend by reusing mature open-source components where they provide better outcomes than custom implementation. This repository evaluates and coordinates that work; it does not assume that the current implementation must be rewritten.

## Direction

**Build less. Reuse more. Verify outcomes. Stay replaceable. Do not build the wheel.**

The project is API-first. A separate chatbot UI is explicitly out of scope unless a future requirement changes that decision.

## Baseline

The current implementation lives in [tsuuanmi/chatbot-version-1](https://github.com/tsuuanmi/chatbot-version-1). It already provides:

- Authenticated REST chat and SSE streaming APIs.
- Persistent, owner-scoped conversations.
- A deterministic domain and risk policy.
- Approved prepared answers.
- Hybrid keyword + semantic retrieval using PostgreSQL/pgvector and reciprocal-rank fusion.
- Evidence selection, citation validation, and multimodal request handling.
- Local inference through llama.cpp.

The v1 implementation is the functional and performance baseline for any replacement.

## Initial candidates

| Candidate | Intended evaluation |
|---|---|
| [Dify](https://github.com/langgenius/dify) | Primary candidate for a complete API-first LLM application backend: chat, workflow orchestration, knowledge APIs, model integrations, and operations. |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Specialist candidate for document ingestion, retrieval, and citation/reference quality. |
| v1 | Baseline to preserve proven domain logic and compare quality, latency, resource use, and deployment complexity. |

Dify is the first candidate to investigate, not a pre-approved replacement. Popularity or feature count alone is not sufficient evidence for adoption. See [the platform decision](docs/decisions/0001-backend-platform.md) and [the POC plan](docs/poc/plan.md).

## Architecture principles

1. Keep domain policy, risk decisions, evidence authorization, and citation validation independent from any chatbot framework.
2. Keep one stable public API contract, even if internal providers or platforms change.
3. Put authentication and conversation ownership at a trusted boundary; never trust caller-supplied identity metadata.
4. Avoid duplicate RAG pipelines. Select one retrieval path per experiment and measure it.
5. Prefer a modular monolith until measured load or independent scaling needs justify service separation.
6. Keep local/offline operation as a supported deployment mode.
7. Verify behavior with shared evaluation datasets and acceptance tests before migration.

## Public API compatibility target

The first migration target is the v1 contract:

- `POST /api/v1/chat`
- `POST /api/v1/chat/stream` (SSE)
- `DELETE /api/v1/conversations/{conversation_id}`
- `GET /live` and authenticated readiness

The API facade may translate these requests to Dify, RAGFlow, or another backend. Internal platform APIs must not become the public contract.

## Current status

- [x] Repository initialized.
- [ ] Inspect and freeze the v1 API and safety invariants as baseline tests.
- [ ] Run API-only Dify and RAGFlow feasibility spikes.
- [ ] Compare functional parity, safety, retrieval quality, latency, resource use, offline deployment, and license constraints.
- [ ] Record an evidence-based architecture decision.
- [ ] Implement only the smallest migration slice justified by the results.

See [Architecture and evaluation plan](docs/architecture.md).
