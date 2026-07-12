# Roadmap

> 🌐 [中文版 (Chinese Version)](docs/ROADMAP.zh-CN.md)

| Symbol | Meaning |
|--------|---------|
| ✅ | Done |
| 🏗️ | In Progress |
| 📋 | Planned |

---

## Major Direction: Agent Platform Evolution

Starting June 2026, the project is evolving from a **single-shot LLM workflow** into a **production-grade AI Agent platform**. See the full plan (local design notes): `docs/plans/2026-06-28-agent-platform-evolution.md` and target architecture: `docs/AGENT_ARCHITECTURE.zh-CN.md`.

### Phase 4 — Agent Platform (Jun–Aug 2026)

| Status | Phase | Theme | Key Deliverables |
|--------|-------|-------|------------------|
| 📋 | 4.1 | **Agent Loop + Tool Use** | Python `agent-service` (FastAPI + LangGraph), ReAct loop, 6 self-built tools (validate / lint / search / mock / extract_path / diff), SSE bridging through Deno BFF, Agent Trace panel in UI |
| 📋 | 4.2 | **Evaluation System** | Self-curated eval set (~60 cases across endpoint / document / iteration), 3-layer scoring (rule + LLM-as-Judge + human spot-check), 7 metrics persisted, nightly CI run |
| 📋 | 4.3 | **RAG (Retrieval)** | Postgres + pgvector, endpoint-level chunking, `text-embedding-3-small`, seed corpus (OpenAPI specs + public samples), `search_similar_apis` tool wired into Agent |
| 📋 | 4.4 | **Multi-LLM Routing + Fallback** | Provider abstraction for OpenAI / Anthropic / DeepSeek / Qwen / Ollama, static routing by task type, automatic fallback on 429 / 5xx / timeout / structured-output failure |
| 📋 | 4.5 | **Observability** | OpenTelemetry instrumentation across BFF + Agent + Tools + LLM calls, Jaeger in dev compose, full trace tree per request |
| 📋 | 4.6 | **MCP Server** | Package core capabilities as a Model Context Protocol server, consumable by Claude Desktop / Cursor / CodeBuddy |
| 📋 | 4.7 | **Prompt Registry + Semantic Cache** | YAML-versioned prompts with A/B switch, embedding-based semantic cache (cosine ≥ 0.95) for repeated queries |

### Phase 5 — Hardening & Adoption (Sep 2026+)

| Status | Feature | Description |
|--------|---------|-------------|
| 📋 | **CLI mode** | `npx api-doc-gen spec.json -f markdown` |
| 📋 | **Swagger 2.0 import** | Legacy spec support |
| 📋 | **OpenAPI file upload** | Upload `.json`/`.yaml` files in the UI |
| 📋 | **YAML output** | Output docs as YAML alongside MD/HTML/JSON |
| 📋 | **Custom templates** | User-defined Handlebars templates |
| 📋 | **Postman collection export** | Export to Postman Collection JSON |
| 📋 | **Rate limiting** | Configurable per-endpoint rate limits |
| 📋 | **Frontend unit tests** | Vitest + React Testing Library |

---

## Explicit Non-Goals

To keep the project focused and credible as a personal project, the following are **out of scope**:

- ❌ Multi-Agent collaboration (Designer + Reviewer + Mock as separate agents) — a single Agent with multiple Tools demonstrates the same capabilities without overpromising
- ❌ Fine-tuning / LoRA — out of scope for a personal project
- ❌ Dynamic routing (bandit / RL) — static routing + fallback already conveys the engineering story
- ❌ Multi-tenant / RBAC — unnecessary for a single-user open source tool

---

*Last updated: June 28, 2026*
