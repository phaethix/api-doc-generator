# Agent 平台演进路线（从 LLM 工具到 Agent 平台）

> 日期：2026-06-28
> 阶段：阶段 4 / 共 8 阶段（AI 学习路径）
> 目标：把当前"LLM Workflow（单次调用 + 结构化输出）"演进为一个**可评测、可观测、可降级的 AI Agent 平台**，使项目作为个人作品具备大厂 AI Agent 岗的简历竞争力。

---

## 1. 现状盘点与差距

### 1.1 已具备（继续保留）

- 分层架构（`Parser → Generator → Renderer`）、Provider 抽象、TypeScript strict
- JSON Schema 结构化输出 + `json_object` 本地校验的双策略
- SSE 流式生成管线（`delta` / `done` / `error`）
- 错误分类（`auth / rate_limit / server / network / unknown`）+ HTTP 状态码映射
- Docker 一键部署、GitHub Actions CI（fmt → lint → type-check → test → build）

### 1.2 缺失（本路线要补齐）

| 能力 | 现状 | 目标 |
|------|------|------|
| Agent loop（多步推理） | ❌ 单次 LLM call | ReAct + Plan-and-Execute |
| Tool Use（工具调用） | ❌ 无 | 6 个自研 Tool |
| RAG（检索增强） | ❌ 无 | pgvector + embedding |
| 多 LLM Provider + 路由降级 | ⚠️ 仅 OpenAI 兼容 | 5 个 backend + 自动 fallback |
| Evaluation 体系 | ⚠️ 仅单测 | 自建评测集 + LLM-as-Judge + nightly CI |
| 可观测性 | ⚠️ 仅日志 | OpenTelemetry 端到端 trace |
| MCP Server 协议 | ❌ 无 | 暴露为 MCP tools |
| Prompt 管理 | ❌ Hard-coded | YAML 版本化 |

---

## 2. 目标架构（North Star）

```
┌─────────────────────────────────────────────────────────────────┐
│                    React SPA (frontend)                         │
│  Editor · Output · AI Panel · Agent Trace Panel · Eval Dashboard│
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP / SSE
┌────────────────────────────▼────────────────────────────────────┐
│                Deno BFF (backend, 保持现状)                     │
│   URLPattern Router · Handlers · 静态资源 · CORS · 错误映射     │
└────────────────────────────┬────────────────────────────────────┘
                             │ HTTP (内部 JSON-RPC)
┌────────────────────────────▼────────────────────────────────────┐
│           Python Agent Service (FastAPI + LangGraph)            │
│ ┌────────────┐ ┌─────────────┐ ┌────────────┐ ┌──────────────┐  │
│ │ Agent Loop │ │ Tool Registry│ │ RAG Engine │ │ LLM Router    │  │
│ │ (ReAct)    │ │ (6 tools)   │ │ (pgvector) │ │ (多 Provider) │  │
│ └────────────┘ └─────────────┘ └────────────┘ └──────────────┘  │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │  Prompt Registry (YAML) · Cost & Token Accounting          │  │
│ └────────────────────────────────────────────────────────────┘  │
└─────────────────┬───────────────────────────┬───────────────────┘
                  │                           │
       ┌──────────▼──────────┐     ┌──────────▼──────────┐
       │ Postgres + pgvector │     │  外部 LLM Providers │
       │ (specs, embeddings, │     │ OpenAI / Claude /   │
       │  eval results)      │     │ DeepSeek / Qwen /   │
       └─────────────────────┘     │ Ollama (local)      │
                                   └─────────────────────┘
       ┌──────────────────────────────────────────────┐
       │  Observability: OpenTelemetry → Jaeger/Tempo │
       └──────────────────────────────────────────────┘

         + MCP Server (stdio): 把核心 4 个能力暴露为 MCP tools
           (供 Claude Desktop / Cursor / CodeBuddy 直接调用)
```

**关键设计决策：**

- **Deno BFF 保留不动**，所有 AI 能力下沉到 Python 服务。原因：(1) LangGraph / LlamaIndex 等 Agent 生态在 Python 更成熟；(2) 简历上同时打出 TS 全栈 + Python AI 栈是加分项；(3) BFF 层负责 SSE 转发与前端协议稳定，不被 AI 实现细节污染。
- **Agent Service 是 stateless**，所有状态（对话历史、向量库、eval 结果）落库；多实例可水平扩展。
- **Tool 设计为纯函数**，输入输出严格 JSON Schema，便于单测 + Eval。

---

## 3. 分阶段实施计划

### 阶段 4.1：Agent Loop + Tool Use（核心 · P0）

> 目标：把"单次 LLM call"改造为"多步推理 + 工具调用"的 Agent。
> 预估工作量：4-6 个工作日

**任务清单：**

- [ ] 新建 `agent-service/` 目录（Python 3.12 + uv），FastAPI 暴露 `POST /agent/run` 和 `POST /agent/stream`
- [ ] 引入 LangGraph，定义 `StateGraph`：`plan → tool_call → observe → reflect → finalize`
- [ ] 实现 6 个 Tool（纯函数 + Pydantic schema）：
  1. `validate_openapi(spec)` — 调用现有 Deno `/validate` 端点
  2. `lint_spec(spec)` — Spectral / 自定义规则
  3. `search_similar_apis(query, k)` — pgvector 检索（阶段 4.3 实现，此处先 mock）
  4. `generate_mock_data(schema)` — 基于 JSON Schema 生成示例
  5. `extract_path_from_text(text)` — 复用现有 `extractPathFromDescription` 逻辑
  6. `diff_openapi(old, new)` — 给"迭代修改"场景用
- [ ] Deno BFF 新增 `/ai/agent` handler，将请求代理到 Python 服务，并把 LangGraph 的事件流转 SSE 透传给前端
- [ ] 前端新增 **Agent Trace 面板**：实时展示 `thought / tool_call / observation / final_answer` 步骤

**验收标准：**

- 输入"设计一个订单管理 API，需要下单、查询、取消三个接口"，Agent 自动调用 `lint` + `validate`，最终输出可用 spec
- 整个调用链路在 Trace 面板可视化
- 单测覆盖每个 Tool 的成功 / 失败路径

**风险点：**

- LangGraph 与 OpenAI 兼容协议（Agnes AI 等）的 function calling 兼容性 → 第一周先用 OpenAI 官方 API 跑通，再适配
- SSE 透传两层（Python → Deno → 浏览器）的背压处理

---

### 阶段 4.2：Evaluation 体系（核心 · P0）

> 目标：能用数据说话——任何 Prompt / 模型 / Agent 改动都能量化对比。
> 预估工作量：3-4 个工作日

**任务清单：**

- [ ] 新建 `eval/` 目录，存放评测集（YAML 格式）+ runner（Python）
- [ ] 评测集分三类，每类 15-25 case（先求小而精，不堆数量）：
  - `endpoint/` — 单 endpoint 生成
  - `document/` — 完整 OpenAPI document 生成
  - `iteration/` — 多轮迭代修改（"把 GET 改成 POST"、"加分页参数"等）
- [ ] 三层评估：
  1. **规则层**：JSON 合法 / Schema 通过 / path 非空 / 必填字段齐全
  2. **LLM-as-Judge**：用 Claude 评 OpenAI 的输出，反之亦然（**避免同模型自评偏袒**）
  3. **人工 spot check**：随机抽 10% 人工核对，校准 LLM-as-Judge
- [ ] 7 个核心指标全部落库（Postgres）：
  - 准确率（pass rate）
  - 格式合规率（schema valid rate）
  - 平均 prompt token / completion token
  - 平均延迟（P50 / P99）
  - 单次平均成本（USD）
  - 工具调用次数分布
  - 多轮迭代时的用户改写率
- [ ] CI 接入 nightly：每天凌晨跑全量 eval，结果对比上一晚，差异 > 5% 时发 GitHub Issue
- [ ] 前端 Eval Dashboard：展示历史趋势 + 当次 case 详情

**验收标准：**

- 跑完一次完整 eval 可在 5 分钟内得出报告
- 可以一句话回答："切到 DeepSeek 后准确率掉了多少？省了多少钱？"

**简历价值：**

> 面试官的高频问题"你怎么评测的"在这里有标准答案。这是把项目从"调 API 选手"升级为"做 LLM 系统"的关键。

---

### 阶段 4.3：RAG 检索增强（P1）

> 目标：让 Agent 生成时能参考历史 spec 与 OpenAPI 官方规范，提升一致性。
> 预估工作量：3-4 个工作日

**任务清单：**

- [ ] Postgres 启用 pgvector 扩展，新建 `documents`、`chunks`、`embeddings` 三张表
- [ ] Chunking 策略：**按 OpenAPI endpoint 粒度切**（每个 path + method 一个 chunk），metadata 带上 tag / method / 来源
- [ ] Embedding：默认 `text-embedding-3-small`（性价比），抽象 EmbeddingProvider 便于切换
- [ ] 索引数据源：
  1. OpenAPI 3.0 / 3.1 官方规范（一次性导入）
  2. 用户历史生成的 spec（每次生成后异步入库）
  3. 公共 API 样本（GitHub 上爬取的 50-100 个真实项目 spec，作为种子数据）
- [ ] 实现 `search_similar_apis` Tool，Top-K=5，cosine ≥ 0.75 才注入
- [ ] 检索结果在 Agent prompt 中以 `## Reference APIs` 段落注入

**验收标准：**

- 对相同 query，开启 RAG vs 关闭 RAG，在 eval 集上有可见的"命名一致性"差异
- 检索延迟 P99 < 100ms

**坑预警：**

- Chunk 粒度太粗（按文件切）→ 召回全是噪音
- Chunk 粒度太细（按字段切）→ 丢失 endpoint 语义
- 必须按 endpoint 切，亲测

---

### 阶段 4.4：多 LLM Provider 路由与降级（P1）

> 目标：5 个 backend 接入 + 静态路由 + 自动 fallback，证明工程能力。
> 预估工作量：2-3 个工作日

**任务清单：**

- [ ] Python 侧定义 `Provider` 抽象（与 Deno 侧对齐），实现：
  - `OpenAIProvider`（GPT-4o-mini / GPT-4o）
  - `AnthropicProvider`（Claude 3.5 Sonnet / Haiku）
  - `DeepSeekProvider`（deepseek-chat / deepseek-reasoner）
  - `QwenProvider`（通义千问）
  - `OllamaProvider`（本地 llama / qwen）
- [ ] 路由策略（**先做静态、不做动态**，老老实实）：
  ```yaml
  routes:
    - task: "endpoint_generation"
      primary: deepseek-chat
      fallback: [gpt-4o-mini, claude-3-haiku]
    - task: "document_generation"
      primary: claude-3-5-sonnet
      fallback: [gpt-4o, deepseek-reasoner]
    - task: "evaluation_judge"
      primary: gpt-4o
      fallback: [claude-3-5-sonnet]
  ```
- [ ] Fallback 触发条件：429 / 5xx / 超时 / structured output 失败
- [ ] 每次调用记录 `provider / model / latency / token / cost` 到 Postgres

**验收标准：**

- 主 provider 人为下线（改错 API key），Agent 自动切到 fallback
- 同一 query 在 eval 集上跑 5 个 provider，得出"准确率 vs 成本"对比表

**面试讲稿建议：**

> "目前是静态路由，按任务复杂度走不同模型。动态路由（如 bandit）我有想法但还没实现，**这是下一步方向**。" — 坦诚有边界比夸大可信。

---

### 阶段 4.5：可观测性（P1）

> 目标：端到端 trace，每条请求能完整回放。
> 预估工作量：2 个工作日

**任务清单：**

- [ ] 接入 OpenTelemetry SDK（Python + Deno 两侧）
- [ ] 关键 span：
  - `http.request`（BFF 入口）
  - `agent.run`（LangGraph 整次执行）
  - `agent.step`（每个 thought/observe 步骤）
  - `llm.call`（每次 LLM 调用，attribute 带 model / prompt_tokens / completion_tokens / cost_usd）
  - `tool.invoke`（每次 Tool 调用）
  - `rag.search`（每次向量检索）
- [ ] 本地用 Jaeger 接收（`docker-compose` 加一个 service）
- [ ] 前端 Agent Trace 面板从 OTel exporter 拉数据展示

**验收标准：**

- 任意一次生成请求都能在 Jaeger 看到完整 trace 树
- 一眼看出"这次请求 80% 时间花在哪一步"

---

### 阶段 4.6：MCP Server 封装（亮点 · P2）

> 目标：把项目封装为 MCP Server，让 Claude Desktop / Cursor / CodeBuddy 能直接调用。
> 预估工作量：1-2 个工作日

**任务清单：**

- [ ] 新建 `mcp-server/` 目录，基于 `@modelcontextprotocol/sdk`（TypeScript）或 `mcp` Python 包
- [ ] 暴露 4 个 tools：
  - `generate_openapi(description, scope)` — 自然语言 → OpenAPI
  - `validate_openapi(spec)` — 校验
  - `lint_openapi(spec)` — Lint
  - `mock_openapi(spec)` — 生成 mock 数据
- [ ] 通过 stdio 通信，在 README 加 Claude Desktop 接入示例配置
- [ ] 录一段 30 秒 GIF 放 README：在 Claude Desktop 里说"帮我设计一个外卖 API"，自动调用此 MCP

**简历价值：**

> MCP 是 2025 年 Anthropic 推出、2026 年快速普及的协议。简历上写 "MCP Server 协议封装" 是当下最有差异化的标签之一。

---

### 阶段 4.7：Prompt 管理与缓存（P2）

> 目标：Prompt 工程化，重复 query 不烧钱。
> 预估工作量：2 个工作日

**任务清单：**

- [ ] `prompts/` 目录，YAML 存储所有 prompt，Git 版本化
  ```yaml
  # prompts/agent/endpoint_designer.v2.yaml
  version: 2
  model_hint: "claude-3-5-sonnet"
  system: |
    You are an expert API designer ...
  variables: [description, reference_apis]
  ```
- [ ] PromptRegistry 启动时加载，运行时按 `name + version` 拉取
- [ ] 语义缓存：query embedding cosine ≥ 0.95 时复用历史 response
- [ ] 缓存 hit / miss / saved_cost 全部入库

---

## 4. 目录结构演进（目标态）

```
api-doc-generator/
├── frontend/                  # React (现状)
├── backend/                   # Deno BFF (现状,仅改 handler)
│   └── handlers/
│       └── ai.ts              # 改为代理到 agent-service
├── genai/                     # 现状 TS GenAI 模块(逐步精简,仅留 OpenAPI 适配)
├── agent-service/             # 🆕 Python Agent 核心
│   ├── pyproject.toml
│   ├── app/
│   │   ├── main.py            # FastAPI 入口
│   │   ├── graph.py           # LangGraph StateGraph
│   │   ├── tools/             # 6 个 Tool
│   │   ├── providers/         # 5 个 LLM Provider
│   │   ├── rag/               # pgvector 检索
│   │   ├── prompts/           # YAML prompt registry
│   │   └── telemetry.py       # OTel 配置
│   └── tests/
├── eval/                      # 🆕 评测体系
│   ├── datasets/              # YAML cases
│   ├── runner.py
│   ├── judges/                # LLM-as-Judge prompts
│   └── reports/
├── mcp-server/                # 🆕 MCP 封装
├── infra/                     # 🆕 docker-compose 扩展
│   └── docker-compose.yml     # +postgres+pgvector, +jaeger, +agent-service
└── docs/
    ├── plans/
    │   └── 2026-06-28-agent-platform-evolution.md  # 本文
    └── AGENT_ARCHITECTURE.zh-CN.md                 # 架构总览(配套)
```

---

## 5. 时间盒（参考节奏）

按"业余时间每周 8-12 小时"估算：

| 阶段 | 内容 | 周数 |
|------|------|------|
| 4.1 | Agent Loop + Tool Use | 2 周 |
| 4.2 | Evaluation 体系 | 1.5 周 |
| 4.3 | RAG | 1.5 周 |
| 4.4 | 多 Provider 路由 | 1 周 |
| 4.5 | 可观测性 | 1 周 |
| 4.6 | MCP Server | 0.5 周 |
| 4.7 | Prompt 管理 + 缓存 | 1 周 |
| — | **合计** | **~8.5 周（≈ 2 个月）** |

**最小可投简历版本**：完成 4.1 + 4.2 + 4.6 即可（约 4.5 周），其余可在简历投递期间持续迭代。

---

## 6. 简历对齐（写完哪步可以写哪句）

| 完成阶段 | 简历可解锁的句子 |
|---------|----------------|
| 4.1 | "基于 LangGraph 的 ReAct Agent，自研 6 个 Tool" |
| 4.2 | "自建 eval 集驱动迭代，LLM-as-Judge + 规则三层评估" |
| 4.3 | "RAG（pgvector + embedding）检索历史 OpenAPI 规范辅助生成" |
| 4.4 | "抽象 Provider 层接入多模型并支持自动降级" |
| 4.5 | "OpenTelemetry 端到端 trace" |
| 4.6 | "封装为 MCP Server，Claude Desktop / Cursor 可直接调用" |
| 4.7 | （内化为面试讲稿，**不写进简历**，避免功能堆砌嫌疑） |

---

## 7. 风险与权衡

| 风险 | 应对 |
|------|------|
| 业余时间不够，做不完所有阶段 | 严格按 4.1 → 4.2 → 4.6 → 4.3 → 4.4 → 4.5 → 4.7 优先级推进；前 3 个做完简历就立得住 |
| 多模型 API key 成本 | DeepSeek + Qwen + Ollama 本地 = 几乎零成本；OpenAI/Claude 仅用于 LLM-as-Judge 和关键路径 |
| Python 与 Deno 双语言维护负担 | Deno BFF 收口到"协议转换 + 静态资源"，业务逻辑全部下沉 Python，分工明确不重复 |
| LangGraph 学习曲线 | 第一周只跑通最简 ReAct，不追求完整 Plan-Execute；后续按需扩展 |
| 评测集"作弊"问题 | LLM-as-Judge 用跨厂商互评（Claude 评 GPT 输出），加 10% 人工 spot check 校准 |

---

## 8. 不做的事（划清边界）

为防止个人项目体量失控、面试时显得"功能堆砌不真实"，**明确不做**：

- ❌ **多 Agent 协作**（Designer + Reviewer + Mock 三 Agent 交互）—— 单 Agent + 多 Tool 已足够展示能力，多 Agent 容易被追问而我没时间真正打磨
- ❌ **Fine-tuning / LoRA**—— 远超个人项目合理范围，写在简历上会被怀疑
- ❌ **动态路由（bandit / RL）**—— 静态路由 + fallback 已经能讲透工程思路；动态路由作为"未来方向"在面试时口头提即可
- ❌ **生产级多租户 / 权限系统**—— 个人项目不需要，做了也没人用，反而暴露过度设计

---

## 9. 参考资料

- LangGraph: <https://langchain-ai.github.io/langgraph/>
- Model Context Protocol: <https://modelcontextprotocol.io/>
- OpenAI Structured Outputs: <https://platform.openai.com/docs/guides/structured-outputs>
- pgvector: <https://github.com/pgvector/pgvector>
- OpenTelemetry Python: <https://opentelemetry.io/docs/languages/python/>
- LLM-as-Judge 综述: <https://arxiv.org/abs/2306.05685>（Zheng et al., MT-Bench）

---

*下一步：阅读配套文档 [`AGENT_ARCHITECTURE.zh-CN.md`](../AGENT_ARCHITECTURE.zh-CN.md) 了解目标架构细节。*
