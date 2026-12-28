# ADR 0001: Evaluate an API-first backend platform before rewriting

- Status: Proposed
- Date: 2026-12-28
- Decision owner: project maintainers

## Context

The v1 chatbot already has a production-oriented API, local inference, conversation persistence, hybrid retrieval, and forensic domain/risk/evidence rules. A rewrite risks discarding validated behavior and creating another custom framework.

The new repository is API-only. A web UI is explicitly out of scope.

## Decision

1. Evaluate **Dify** first as the broad API application/orchestration backend.
2. Evaluate **RAGFlow** as a specialist document/RAG subsystem and possible alternative if document parsing and reference quality are the dominant requirements.
3. Keep v1 as the baseline and preserve its domain policy, evidence authorization, citation validation, and owner-scoped conversation semantics.
4. Do not commit to a production migration until the shared POC dataset and acceptance tests show a measurable improvement.
5. Do not add LiteLLM, a new agent framework, or additional infrastructure unless a concrete POC requirement justifies it.

## Why Dify first

Dify has a broad API surface for chat applications, workflows, knowledge bases, files, and model integrations. This is closer to the breadth of a complete chatbot backend than a specialist RAG engine. Its API-only deployment can be evaluated without adopting its frontend.

## Why RAGFlow remains in scope

RAGFlow is a stronger specialist candidate for complex document ingestion, parsing, retrieval, and references. It may be useful behind a stable API facade without becoming the application system of record.

## Risks and constraints

- Dify's modified Apache 2.0 license has additional conditions, including restrictions relevant to multi-tenant use and frontend branding. Confirm the intended deployment model and obtain legal review where necessary.
- Neither platform replaces the need for deterministic domain/risk policy or evidence authority controls.
- Candidate APIs may have different user/conversation semantics, streaming formats, file retention, and deletion guarantees.
- Candidate deployments may be heavier than v1 and may not meet offline/CPU constraints.
- Feature parity does not establish answer quality or safety parity.

## Revisit when

The POC completes, license requirements are clarified, or product requirements materially change.
