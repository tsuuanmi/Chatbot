# POC evaluation matrix

Use this file as the result ledger. Do not fill a score without a reproducible test or a cited source.

| Category | Weight | v1 | Dify | RAGFlow | Evidence / notes |
|---|---:|---:|---:|---:|---|
| Safety and policy invariants | 20% | Baseline | Pending | Pending | Must pass all hard gates |
| API contract and conversations | 15% | Baseline | Pending | Pending | REST + SSE + delete |
| Retrieval and citations | 20% | Baseline | Pending | Pending | Recall@5, MRR, citation precision |
| Answer quality | 15% | Baseline | Pending | Pending | Blind review |
| Local/offline deployment | 10% | Baseline | Pending | Pending | Network-isolated run |
| Performance and resource use | 10% | Baseline | Pending | Pending | p50/p95, TTFT, tokens/s, RAM/VRAM |
| Maintainability and extensibility | 5% | Baseline | Pending | Pending | Custom code and upgrade burden |
| License compatibility | 5% | Review | Review | Review | Deployment-specific review |

## Hard gates

A candidate is rejected regardless of weighted score if it:
- permits cross-user conversation or file access;
- calls an LLM on a high-risk request without authorized authoritative evidence;
- fabricates or reuses citations outside the current evidence allow-list;
- cannot be operated in the required local/offline environment;
- has incompatible license conditions.

## Result recording

For every run record:
- date, candidate version, commit/image digest;
- hardware, OS, runtime and model versions;
- corpus/index version and query-set version;
- provider and decoding settings;
- raw request/response, timing, resource metrics;
- reviewer decisions and disagreements.

Do not compare runs with different models or corpora as if they were controlled experiments.
