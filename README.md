# Wassim Affar — Applied AI Engineer

I design and ship **production Hybrid RAG pipelines, security-hardened MCP agents, deterministic Python audit engines, and CI-gated LLM evaluation harnesses**.

- **Location & Languages:** Casablanca (UTC+1) · Remote-ready · French (Native), English (Fluent), Arabic
- **Academic Track:** EUR-ACE M.Eng. Double Degree in AI & Big Data (ISGA × Aivancity, expected Jul 2027)
- **Cloud Track:** Preparing Microsoft Certified: Azure AI Apps & Agents (AI-103)

---

### Featured Production Systems

| System | Architecture & Security Scope | Verified CI Metrics |
| :--- | :--- | :--- |
| [**production-hybrid-rag-agent**](https://github.com/Wassimaffar/production-hybrid-rag-agent) | Hybrid RAG (Okapi BM25 + Dense Vector + RRF), deny-by-default pre-filter ACLs, bounded MCP-ready tool loop, PII & direct/indirect XPIA guardrails, strict citation verifier | `21/21` CI Evals · `100%` Recall@4 · `0%` ACL leaks · `100%` XPIA block |
| [**mcp-secure-enterprise-server**](https://github.com/Wassimaffar/mcp-secure-enterprise-server) | Pure Python stdlib (`0` runtime deps) MCP JSON-RPC 2.0 server (`stdio` + HTTP), dual-gate RBAC, per-tool token-bucket rate limits, single-use HITL HMAC tokens, PII scrubber, SHA-256 tamper-evident audit chain | `29/29` Pytest E2E · `0` third-party runtime deps · Non-root Docker |
| [**veriledger-hybrid-audit-engine**](https://github.com/Wassimaffar/veriledger-hybrid-audit-engine) | Hybrid multimodal LLM perception (strict JSON Schema + `< 0.85` HITL routing) paired with a deterministic `decimal.Decimal` reconciliation engine over read-only SQLite (`mode=ro`) across 6 anomaly families | `40`-receipt eval · `100%` Micro/Macro F1 · `0` LLM arithmetic calls |

---

### Engineering Principles

- **Security before generation:** pre-filtering ACLs before scoring, dual-gate RBAC, PII/secret redaction at ingress & egress, and tamper-evident audit trails.
- **Hard deterministic boundaries:** LLMs handle perception and synthesis; Python (`decimal.Decimal`, strict Pydantic v2, read-only SQL) owns arithmetic and state verification.
- **CI-gated evals over demos:** every architecture ships with deterministic local suites and strict quality gates (`pytest` + `--gate`) runnable offline at zero cost, plus cloud adapters (Azure AI Foundry, OpenAI, Gemini).

---

### Contact

- **LinkedIn:** [linkedin.com/in/wassim-affar](https://www.linkedin.com/in/wassim-affar)
- **Email:** [wassimaffar350@gmail.com](mailto:wassimaffar350@gmail.com)
