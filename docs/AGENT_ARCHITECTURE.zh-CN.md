# Agent 平台目标架构（North Star）

> 配套文档：[2026-06-28-agent-platform-evolution.md](./plans/2026-06-28-agent-platform-evolution.md)
> 作用：为后续 8 周开发提供稳定的架构参考。任何阶段性 PR 都应能在本文中找到位置。

---

## 1. 全景图

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#F1F5F9', 'primaryTextColor': '#1E293B', 'primaryBorderColor': '#CBD5E0', 'lineColor': '#94A3B8'}}}%%
flowchart TB
    subgraph Client["客户端"]
        FE["React SPA<br/>(Editor / AI Panel /<br/>Agent Trace / Eval Dashboard)"]
        MCPClient["MCP Client<br/>(Claude Desktop / Cursor)"]
    end

    subgraph BFF["Deno BFF (现状, 仅改 handler)"]
        Router["URLPattern Router"]
        Proxy["/ai/agent → 代理"]
        SSEBridge["SSE 透传桥接"]
    end

    subgraph AgentSvc["Python Agent Service (新建)"]
        API["FastAPI<br/>/agent/run · /agent/stream"]
        Graph["LangGraph<br/>StateGraph"]
        Tools["Tool Registry<br/>(6 tools)"]
        Router2["LLM Router<br/>(静态路由 + fallback)"]
        RAG["RAG Engine<br/>(pgvector)"]
        Prompts["Prompt Registry<br/>(YAML)"]
        Cache["Semantic Cache<br/>(embedding ≥ 0.95)"]
    end

    subgraph MCPSvc["MCP Server"]
        MCP["stdio JSON-RPC<br/>4 tools"]
    end

    subgraph Data["数据与可观测"]
        PG[("Postgres<br/>+ pgvector")]
        OTel["OpenTelemetry<br/>→ Jaeger"]
    end

    subgraph LLMs["外部 LLM"]
        OAI["OpenAI"]
        Claude["Anthropic"]
        DS["DeepSeek"]
        Qwen["Qwen"]
        Ollama["Ollama (本地)"]
    end

    FE -->|HTTP / SSE| Router
    Router --> Proxy --> API
    API --> Graph
    Graph --> Tools
    Graph --> Router2
    Graph --> RAG
    Graph --> Prompts
    Graph --> Cache
    Router2 --> OAI
    Router2 --> Claude
    Router2 --> DS
    Router2 --> Qwen
    Router2 --> Ollama
    RAG --> PG
    Cache --> PG
    Graph -.->|trace| OTel
    Router2 -.->|trace| OTel
    Tools -.->|trace| OTel
    SSEBridge -.->|SSE 事件流| FE
    API -->|事件流| SSEBridge
    MCPClient -->|stdio| MCP
    MCP -->|HTTP 复用| API
```

---

## 2. 关键设计原则

### 2.1 单向数据流

> 客户端 → BFF → Agent Service → (Tool | LLM | RAG) → 数据库

中间不允许任何"反向调用"。Tool 之间不互相调用，统一由 Agent loop 调度，便于追踪和 eval。

### 2.2 Stateless Agent Service

所有会话状态（多轮对话历史、Agent 中间步骤）落 Postgres，进程本身不持有状态。好处：

- 任意一次请求挂了，可以从 DB 恢复
- 水平扩展无障碍
- 评测时可以"重放"任意历史会话

### 2.3 Tool 即纯函数

每个 Tool 必须满足：

- 输入用 Pydantic schema 严格定义
- 输出用 Pydantic schema 严格定义
- **不持有任何隐式状态**（DB 连接除外，且只读）
- 必须有独立单测，覆盖成功 / 失败 / 边界

这保证 Tool 可独立评测、可单独换实现、可在 MCP Server 中复用。

### 2.4 Prompt 是产物，不是代码

Prompt 抽到 YAML 后，**任何 Prompt 修改不需要重新发版**。AgentService 启动时加载 PromptRegistry，运行时按 `name + version` 取用。便于 A/B 与回滚。

### 2.5 一切可观测

每个跨进程调用、每次 LLM call、每次 Tool 调用都必须产生 OTel span。**不留任何"黑盒"步骤**。这是把项目从"能跑"升级为"能调"的关键。

---

## 3. Agent Loop 状态机

LangGraph 状态机定义（伪代码）：

```python
class AgentState(TypedDict):
    user_input: str
    plan: list[str]               # 阶段 4.1 先用扁平 plan
    history: list[Step]           # thought / action / observation
    retrieved_context: list[Doc]  # RAG 结果
    candidate_spec: dict | None
    eval_passed: bool
    final_answer: dict | None
    cost_so_far: float

graph = StateGraph(AgentState)
graph.add_node("plan",       plan_node)        # LLM 拆解任务
graph.add_node("retrieve",   rag_node)         # 调 search_similar_apis
graph.add_node("act",        tool_node)        # 调 Tool
graph.add_node("observe",    observe_node)     # 解析 Tool 输出
graph.add_node("reflect",    reflect_node)     # LLM 自评是否需要再调
graph.add_node("finalize",   finalize_node)    # 输出最终 spec

graph.set_entry_point("plan")
graph.add_edge("plan", "retrieve")
graph.add_edge("retrieve", "act")
graph.add_edge("act", "observe")
graph.add_conditional_edges("observe", route_after_observe, {
    "need_more": "act",
    "done": "reflect",
})
graph.add_conditional_edges("reflect", route_after_reflect, {
    "retry": "act",
    "ok": "finalize",
})
graph.add_edge("finalize", END)
```

**停止条件（防止死循环）：**

- `len(history) >= MAX_STEPS`（默认 8）
- `cost_so_far >= MAX_COST`（默认 0.05 USD）
- `reflect_node` 连续 2 次返回 `ok`

---

## 4. Tool 契约

所有 Tool 实现 `BaseTool` 接口：

```python
class BaseTool(ABC):
    name: str                     # 唯一标识，对应 LLM function name
    description: str              # 给 LLM 看的工具说明
    input_schema: Type[BaseModel] # Pydantic
    output_schema: Type[BaseModel]

    @abstractmethod
    async def invoke(self, args: BaseModel) -> BaseModel: ...
```

**已规划的 6 个 Tool：**

| Tool | 输入 | 输出 | 复杂度 | 依赖 |
|------|------|------|-------|------|
| `validate_openapi` | spec: dict | { valid: bool, errors: list } | 低 | 复用 Deno `/validate` |
| `lint_spec` | spec: dict | { issues: list } | 中 | Spectral / 自定义规则 |
| `search_similar_apis` | query: str, k: int | docs: list[Doc] | 中 | pgvector |
| `generate_mock_data` | json_schema: dict | example: dict | 低 | json-schema-faker |
| `extract_path_from_text` | text: str | path: str \| null | 低 | 复用现有 regex |
| `diff_openapi` | old: dict, new: dict | diff: dict | 低 | deepdiff |

---

## 5. 数据模型（Postgres）

```sql
-- 文档与切片
CREATE TABLE documents (
    id          BIGSERIAL PRIMARY KEY,
    source      TEXT NOT NULL,        -- 'openapi-spec' / 'user-history' / 'public-sample'
    title       TEXT,
    raw         JSONB,
    created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE chunks (
    id          BIGSERIAL PRIMARY KEY,
    document_id BIGINT REFERENCES documents(id) ON DELETE CASCADE,
    chunk_text  TEXT NOT NULL,
    metadata    JSONB,                -- { path, method, tag, ... }
    embedding   vector(1536),
    created_at  TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);

-- 会话与 Agent 步骤
CREATE TABLE sessions (
    id          UUID PRIMARY KEY,
    user_input  TEXT,
    final_spec  JSONB,
    cost_usd    NUMERIC(10, 6),
    started_at  TIMESTAMPTZ DEFAULT now(),
    ended_at    TIMESTAMPTZ
);

CREATE TABLE agent_steps (
    id          BIGSERIAL PRIMARY KEY,
    session_id  UUID REFERENCES sessions(id) ON DELETE CASCADE,
    step_index  INT,
    node        TEXT,                 -- plan / retrieve / act / observe / reflect
    payload     JSONB,
    created_at  TIMESTAMPTZ DEFAULT now()
);

-- LLM 调用账本
CREATE TABLE llm_calls (
    id                 BIGSERIAL PRIMARY KEY,
    session_id         UUID,
    provider           TEXT,
    model              TEXT,
    prompt_tokens      INT,
    completion_tokens  INT,
    latency_ms         INT,
    cost_usd           NUMERIC(10, 6),
    fallback_from      TEXT,          -- 若是 fallback,记录原 provider
    created_at         TIMESTAMPTZ DEFAULT now()
);

-- Eval 结果
CREATE TABLE eval_runs (
    id          BIGSERIAL PRIMARY KEY,
    run_at      TIMESTAMPTZ DEFAULT now(),
    git_sha     TEXT,
    config      JSONB                 -- 用到的 prompt 版本 / 模型 / RAG 开关
);
CREATE TABLE eval_results (
    id          BIGSERIAL PRIMARY KEY,
    run_id      BIGINT REFERENCES eval_runs(id) ON DELETE CASCADE,
    case_id     TEXT,
    category    TEXT,                 -- endpoint / document / iteration
    rule_score  NUMERIC,
    judge_score NUMERIC,
    metrics     JSONB                 -- 7 个核心指标
);

-- 语义缓存
CREATE TABLE semantic_cache (
    id              BIGSERIAL PRIMARY KEY,
    query_text      TEXT,
    query_embedding vector(1536),
    response        JSONB,
    hit_count       INT DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT now()
);
CREATE INDEX ON semantic_cache USING hnsw (query_embedding vector_cosine_ops);
```

---

## 6. 与现有 Deno 代码的关系

**保留并复用：**

- `backend/router.ts` 不动
- `backend/core/{parser,generator,renderer}.ts` 不动（继续负责"已有 spec → Markdown/HTML"）
- `genai/schemas/*.ts` 继续作为 OpenAPI 校验的 Schema 真理源（Python 侧通过 `validate_openapi` Tool 跨进程调用 Deno）

**改造：**

- `backend/handlers/ai.ts` 改造为薄代理：把 `/ai/generate-openapi` 等请求转发到 `http://agent-service:8000/agent/run`，并把 SSE 透传给前端
- `genai/openapi.ts` 中"一次性 LLM 调用 + 双策略"的逻辑保留作为 **Tool 之一**（"快速生成"模式），与 Agent 模式并存

**新增：**

- `agent-service/`（Python，主战场）
- `eval/`、`mcp-server/`、`infra/docker-compose.yml`（扩展）

---

## 7. 部署形态（docker-compose）

```yaml
services:
  frontend:        # 现状(Deno 同源静态托管,可与 backend 合并)
  backend:         # 现状 Deno BFF
  agent-service:   # 🆕 Python FastAPI
  postgres:        # 🆕 含 pgvector 扩展
  jaeger:          # 🆕 仅 dev 用途
  # ollama:        # 可选: 本地推理
```

生产环境 `agent-service` 可独立扩缩容；`postgres` 用云托管（PlanetScale/Supabase/Neon）。

---

## 8. 演进顺序提醒

任何阶段开始前对照本架构，确保：

1. **新增模块的位置在图中已规划**（不要长出图外的东西）
2. **不引入跨层反向依赖**（Tool 不能调 BFF、BFF 不能调 LLM）
3. **每个新行为都产生 OTel span**（即使阶段 4.5 还没正式接入 Jaeger，也先打 span，后期开关一打即用）

---

*回到主路线：[2026-06-28-agent-platform-evolution.md](./plans/2026-06-28-agent-platform-evolution.md)*
