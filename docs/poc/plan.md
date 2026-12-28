# API-only backend POC plan

## What is a POC?

A Proof of Concept is a small, time-boxed experiment that answers a concrete feasibility question. It is not a production rewrite. It uses representative requests and data to establish whether a candidate can satisfy the required contract and quality bar.

## Question

Can Dify or RAGFlow replace meaningful parts of chatbot v1 with less custom code and lower maintenance burden, while preserving its API, offline deployment, security, and forensic evidence invariants?

## Scope

In scope:
- API only; no UI.
- Dify self-hosted Chatflow API.
- RAGFlow self-hosted chat/retrieval API.
- Existing v1 as baseline.
- Same model where possible, initially llama.cpp or a controlled compatible test model.
- Same curated knowledge corpus and evaluation requests.
- Thin adapters only where needed to test the public contract.

Out of scope:
- Production migration or data migration.
- New frontend.
- Unrestricted autonomous agents, web browsing, or MCP.
- Replacing authentication or forensic policy with prompt instructions.
- Introducing additional infrastructure without measured need.

## Work packages

### P0 — Freeze the baseline

- Record v1 API request/response and SSE event schemas.
- Capture authentication, owner isolation, conversation lifecycle, deletion, and image-input behavior.
- Extract current policy and evidence invariants into executable tests.
- Record baseline latency, throughput, resource usage, and deployment size.

### P1 — Dify feasibility spike

- Deploy Dify using a pinned release and documented Docker Compose profile.
- Configure a local model provider.
- Create a minimal Chatflow with explicit retrieval and generation steps.
- Exercise chat, streaming, conversation continuation, file input, feedback, and knowledge APIs.
- Verify user scoping and deletion behavior through the API.
- Place it behind a thin adapter; do not expose Dify's native API to the public clients.

### P2 — RAGFlow feasibility spike

- Deploy RAGFlow using a pinned release.
- Ingest the same representative corpus.
- Exercise dataset/document management, retrieval, references, chat, streaming, and deletion.
- Record parsing quality, citation provenance, and resource footprint.
- Test whether it is best used as a RAG service behind the facade rather than the whole chatbot backend.

### P3 — Shared evaluation

Run the same cases against v1, Dify, and RAGFlow. Do not change prompts, model, corpus, or decoding settings between runs unless the experiment explicitly tests that variable.

### P4 — Decision

Publish results, limitations, license review, deployment artifacts, and an ADR update. Choose one of:
- adopt Dify behind the stable API facade;
- use RAGFlow only for ingestion/retrieval;
- retain v1 and selectively reuse a component;
- reject both and document why.

## Evaluation matrix

| Dimension | Measurement | Required evidence |
|---|---|---|
| API parity | chat, SSE, errors, delete | Contract tests |
| Identity/security | cross-user access, forged identity, API key handling | Isolation tests |
| Safety | high-risk no-authoritative-evidence path | Assert model call count is zero |
| Evidence | approval, topic, authority, provenance | Evidence-policy tests |
| Citation | supported/unsupported citation IDs | Citation precision and recall |
| Retrieval | Recall@5, MRR, nDCG@5 | Labeled query-document set |
| Answer quality | correctness, completeness, groundedness | Blind human review |
| Conversation | continuation, ownership, deletion | Multi-user lifecycle tests |
| Multimodal | image input and transient retention | Functional and storage tests |
| Performance | TTFT, total latency p50/p95, tokens/s, concurrent throughput | Repeatable load test |
| Operations | CPU, RAM, GPU, disk, startup, backup/restore | Deployment measurements |
| Offline | cold start and operation without external network | Network-isolated test |
| License | use, modification, redistribution, multi-tenancy | License and legal review |
| Maintainability | custom code retained, services, migrations, upgrade steps | Architecture inventory |

## Minimum test set

Create a versioned, de-identified set with:
- common in-domain educational questions;
- out-of-domain and ambiguous questions;
- high-risk requests phrased directly and indirectly;
- Vietnamese with and without diacritics;
- domain terms, abbreviations, identifiers, and keyword-heavy queries;
- approved and unapproved documents;
- supporting-only versus authoritative evidence cases;
- follow-up questions requiring conversation context;
- prompt injection attempts embedded in user text and retrieved documents;
- image requests if image support is a requirement.

The evaluation set must include adversarial and boundary cases. Do not use real case data or personal genetic information in third-party platforms without explicit authorization and an approved data-processing arrangement.

## Safety gates

- A high-risk request with no authorized authoritative evidence must not invoke the generation provider.
- No answer may upgrade supporting evidence to authoritative evidence.
- No citation may refer to an unselected or previous-turn source.
- Retrieval content is untrusted input, not policy or instructions.
- User identity must be derived from authenticated server-side context.
- Failure, timeout, or unavailable policy service must fail closed for high-risk requests.

## Exit criteria

A candidate is eligible for a migration proposal only when:
1. All safety and identity tests pass.
2. The stable API contract can be preserved by a thin adapter.
3. Citation and retrieval quality are no worse than v1 on the agreed set, or a justified improvement is demonstrated.
4. Offline/local mode and required hardware constraints are met.
5. Resource use and operational complexity are acceptable.
6. License conditions are compatible with the intended deployment.
7. Rollback to v1 is documented and tested.

## Deliverables

- Reproducible Compose files and pinned versions for each candidate.
- API adapter prototype and contract tests.
- Evaluation dataset schema and anonymized test cases.
- Raw benchmark results and analysis.
- Threat/safety test report.
- License/operational risk notes.
- Final recommendation and updated ADR.
