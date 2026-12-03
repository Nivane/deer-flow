# DeerFlow 架构与设计说明

> 本文是 DeerFlow 的**单文件综合架构文档**：用一张张 mermaid 图讲清"服务怎么拼、请求怎么走、Agent 怎么转、子系统怎么协作"，再用"设计理念"和"规格说明"两章固化那些**代码里读不出来、但改动时必须守住**的约束。
>
> 英文深度文档仍然有效，本文与它们互补而非替代：
> 服务与分层概览见 [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md)，后端模块级指南见 [`backend/docs/ARCHITECTURE.md`](../../backend/docs/ARCHITECTURE.md) 与各级 `AGENTS.md`。

---

## 阅读路线图

同一份文档服务三类读者，按需跳读：

| 你是 | 建议路线 | 只关心 |
| --- | --- | --- |
| **外部 / 架构评审** 【概览】 | §1 → §2 → §8 | 价值、范式、大局观 |
| **新成员上手** 【上手】 | §1 → §2 → §3 → §4 → §7 | 分层、主链路、目录地图 |
| **改核心代码的人** 【实现】 | §4 → §5/§6 → §9 | 状态契约、执行顺序、`path:line`、不变量 |

目录：

1. 项目定位与一句话架构
2. 服务拓扑与请求主链路
3. 分层与依赖方向（harness / app / extension-api）
4. Agent 循环与中间件链
5. 核心子系统：记忆 · 压缩 · 子代理 · 沙箱 · 技能 · MCP
6. 网关：HTTP 中间件 · 鉴权 · 运行与检查点 · IM 通道 · 流式
7. 全栈视角：前端与部署
8. 重点设计理念与范式（专章）
9. 规格说明：关键不变量与契约
10. 术语表与延伸阅读

---

## 1. 项目定位与一句话架构

DeerFlow 是一个基于 LangGraph 的 **super-agent harness（超级代理装配框架）**：一个"主代理（lead agent）"编排**子代理、持久记忆、沙箱代码执行、可扩展的技能与工具**，所有能力按对话线程（thread）隔离。前端是 Next.js 聊天界面；外部 IM 平台（飞书、Slack、Telegram、Discord、钉钉、QQ、企微等）经由 Gateway 桥接到**同一个** Agent。

一句话架构：

```
Nginx 只做入口 → Gateway 内嵌 Agent 运行时把"一次请求"变成一个受租约管理的 run
→ run 在校验点化的 LangGraph 图里循环"模型 ↔ 工具"，中间件链负责脱敏/记忆/压缩/收据
→ 事件经 StreamBridge 以 SSE 流式回放给客户端，过程中可中止并回滚
```

它有两个"版本谱系"上的事实值得先说清：DeerFlow 2.0 是对早期 Deep Research 框架的**重写**，与 v1 不共享代码；框架本体是可独立发布的 `deerflow-harness` 包，应用层（Gateway + 通道）是**未发布**的 `app` 包。

---

## 2. 服务拓扑与请求主链路

### 2.1 服务拓扑

四个协作服务，**只有 Nginx 是对外入口**（默认仅绑定回环地址；Gateway 的 `8001` 从不对外发布）。

```mermaid
flowchart TB
    subgraph Clients["客户端"]
        B["浏览器<br/>Next.js UI"]
        IM["IM 平台<br/>飞书 / Slack / Telegram / 钉钉 / Discord / QQ / 企微"]
    end

    NG["Nginx :2026<br/>唯一公网入口"]
    FE["Frontend :3000<br/>Next.js App Router"]
    GW["Gateway :8001<br/>FastAPI + 内嵌 Agent 运行时"]
    PROV["Provisioner :8002<br/>可选，仅沙箱供应模式"]

    subgraph State["共享/持久状态"]
        DB[("应用数据库<br/>SQLite / PostgreSQL")]
        CK[("LangGraph 检查点<br/>sqlite / postgres")]
        FS[("线程文件系统<br/>DEER_FLOW_HOME/{thread}")]
    end

    subgraph Deps["运行时依赖"]
        SBX["沙箱 Provider<br/>local / aio / e2b / ..."]
        MCP["MCP 服务器<br/>stdio / SSE / HTTP"]
        LLM["模型供应商"]
    end

    B --> NG
    IM -->|Webhook 或长连接| GW
    NG -->|/api/langgraph/* 重写| GW
    NG -->|/api/*| GW
    NG -->|/*| FE
    FE -->|LangGraph SDK 经 nginx| NG

    GW --> DB
    GW --> CK
    GW --> FS
    GW --> SBX
    GW --> MCP
    GW --> LLM
    GW -.可选.-> PROV
    PROV -.按需.-> SBX
```

**入口路由契约**（`docker/AGENTS.md`、`docs/ARCHITECTURE.md` §2）：

- `/api/langgraph/*` → 重写为 Gateway 原生的 `/api/*`，让标准 LangGraph SDK 客户端无需独立 LangGraph Server 即可对接。
- `/api/*`（其余）→ Gateway REST 路由。
- `/*`（非 API）→ 前端。

### 2.2 一次请求的主链路

从"用户点发送"到"流式回答"，跨越 Nginx → Gateway → RunManager → worker → Agent 图 → StreamBridge → SSE。这条链路是整个系统最重要的一条线。

```mermaid
sequenceDiagram
    autonumber
    participant C as 浏览器 / IM
    participant N as Nginx
    participant G as Gateway (FastAPI)
    participant RM as RunManager
    participant W as run_agent worker
    participant AG as Agent 图
    participant SB as StreamBridge

    C->>N: POST /api/langgraph/threads/{id}/runs
    N->>G: 改写为 /api/threads/{id}/runs
    G->>G: 中间件链 Trace → CORS → CSRF → Auth
    G->>RM: reserve_thread_operation + 准入校验
    RM->>W: 分配 run（租约 + 心跳）
    W->>W: 装配 lead agent（在线程事件循环之外）
    W->>AG: astream(input, config)
    loop 每个图超步
        AG-->>SB: messages / values / task_* 事件
    end
    SB-->>G: 桥接事件（内存或 Redis）
    G-->>N: SSE 分块 + 有界 values 快照
    N-->>C: 流式增量
    W->>RM: 终态提交（仅 run 拥有者可写）
    Note over W,SB: 取消时回滚到运行前检查点；缺口以 gap 事件告知
```

关键落点：
- 运行与流式的编排在 `backend/packages/harness/deerflow/runtime/runs/worker.py:1154`（`run_agent`）与 `runtime/runs/worker.py:1889`（`_stream_once`，内部 `agent.astream(...)`）。
- run 的准入、租约与终态栅栏在 `runtime/runs/manager.py:387`（`RunManager`）。

---

## 3. 分层与依赖方向

后端是**两层严格单向依赖 + 一个独立契约包**：

```mermaid
flowchart LR
    EXT["extension-api<br/>deerflow-extension-api<br/>（零依赖，仅 stdlib）"]
    H["harness<br/>deerflow-harness<br/>import: deerflow.*"]
    A["app<br/>Gateway + IM 通道<br/>import: app.*"]

    A -->|imports deerflow.*| H
    H -->|仅 import 契约| EXT
    A -->|按契约装插件| EXT
    H -. 永不 import app .-> A

    CI["CI: tests/test_harness_boundary.py<br/>强制单向"]
    CI -.守护.-> H
```

- **Harness**（`backend/packages/harness/deerflow/`，前缀 `deerflow.*`）：可发布的 Agent 框架——编排、工具、沙箱、模型、MCP、技能、记忆、配置。
- **App**（`backend/app/`，前缀 `app.*`）：未发布的应用层——FastAPI Gateway 与 IM 通道适配。
- **Extension API**（`backend/packages/extension-api/`）：host 无关的插件契约，插件只实现它。
- **规则**：`app.*` 可 import `deerflow.*`，反之**绝对不行**，由 `backend/tests/test_harness_boundary.py` 在 CI 守卫（见 `backend/AGENTS.md:49`）。

这条"依赖护栏"是后面一切"扩展优先"策略的物理基础：因为 harness 可独立发布，业务逻辑才必须走**扩展**而不是塞进核心里。

---

## 4. Agent 循环与中间件链

这是 DeerFlow 的"心脏"。理解三点即可掌握全貌：**装配（assemble）→ 图（graph）→ 中间件链（middleware）**。

### 4.1 装配与图

`make_lead_agent()` 是 `langgraph.json` 声明的图工厂（ABI），Gateway 走 `assemble_lead_agent()`，最终调用 LangChain 的 `create_agent(...)` 编译出一张 `CompiledStateGraph`：一个 **model 节点 ↔ tools 节点**的循环，外挂检查点。

```mermaid
flowchart LR
    A["make_lead_agent()<br/>langgraph.json ABI<br/>agent.py:882"] --> B["assemble_lead_agent()<br/>agent.py:887<br/>冻结检查点通道模式"]
    B --> C["_assemble_lead_agent()<br/>agent.py:1010<br/>身份/模型/技能/工具/提示/中间件"]
    C --> D["create_agent(model, tools,<br/>middleware, state_schema)<br/>agent.py:1492"]
    D --> E["CompiledStateGraph"]
    E --> F["model 节点"]
    E --> G["tools 节点"]
    F <-->|tool_calls ↔ ToolMessage| G
    E --> H[("Checkpointer<br/>full / delta 通道")]
```

装配产出的 `LeadAgentAssembly(graph, descriptor, effective_model)` 是一个**证据记录**：它把"这一轮用了什么 prompt / 模型 / 工具 / 中间件顺序"哈希进 descriptor，供审计与扩展观察者消费（`agent.py:98` 起）。

### 4.2 状态即契约（ThreadState）

`ThreadState` 扩展了 LangChain 的 `AgentState`，除了 `messages` 还带 `sandbox`、`thread_data`、`title`、`artifacts`、`todos`、`goal`、`uploaded_files`、`viewed_images`、`delegations`、`skill_context`、`tool_artifacts`、`summary_text` 等字段（`agents/thread_state.py:464`）。

真正的设计浓度在**自定义 reducer**——它们把"用普通覆盖就会出错"的规则编码进合并函数：

| reducer | 编码的不变量 | 位置 |
| --- | --- | --- |
| `merge_sandbox` | 只接受幂等写入；冲突的沙箱 id 失败关闭 | `thread_state.py:79` |
| `merge_delegations` | 终态不可降级；按 `(run_id, call id, 派发消息 id)` 去重 | `thread_state.py:291` |
| `merge_skill_context` | LRU 上限 8 条 | `thread_state.py:357` |
| `merge_tool_artifacts` | 滑动窗口 + 绝对上限 1000 | `thread_state.py:418` |
| `merge_message_writes` | 多写一份 `add_messages` 语义，适配 LangGraph 的 delta 通道 | `thread_state.py:518` |

其中 `get_thread_state_schema(mode)`（`thread_state.py:608`）在**进程启动时**于 full / delta 两种检查点通道模式间二选一，之后冻结——客户端无法在运行时重配。

### 4.3 三层中间件编排

LangChain 的 `AgentMiddleware` 在 DeerFlow 里被用到极致：**中间件列表的顺序就是可执行的规格**。钩子分三大族——

- **`wrap_model_call`**：包裹每次模型调用（最外层最先看到、也最后 sanitize）。
- **线程钩子**：`before_agent` / `before_model` / `after_model` / `after_agent`。
- **`wrap_tool_call`**：包裹每次工具调用（收据、工件解析、护栏）。

共享基础链由 `_build_runtime_middlewares`（`agents/middlewares/tool_error_handling_middleware.py:410`）构建，主代理再在其上叠加**lead-only** 中间件（`agent.py:483` 的 `build_middlewares`）。子代理走 `build_subagent_runtime_middlewares`（同文件 `:646`），没有上传、但仍渲染收据台账。

下图展示"一次模型调用请求"穿过外层包装链的方向（**越靠外越先执行，返回时按注册逆序回卷**）：

```mermaid
flowchart LR
    REQ["一次模型调用"] --> IS["InputSanitization<br/>(最外层)"]
    IS --> KS["KnowledgeScope"]
    KS --> OB["ToolOutputBudget<br/>超限外置到磁盘"]
    OB --> RS["ToolResultSanitization"]
    RS --> PI["PII Redaction<br/>(可选,最内层)"]
    PI --> MODEL["底层模型"]
    MODEL --> BACK["返回：逆序回卷<br/>after_model / after_agent"]
```

> 顺序规则（`agents/middlewares/AGENTS.md`）：列表中**第一个是最外层包装**；`after_model` / `after_agent` 钩子按**相反**的注册顺序运行。`ClarificationMiddleware` 永远排在最后（`agents/factory.py` 强制）。

**主代理完整链的顺序（部分要点）**：`DynamicContextMiddleware`（记忆/日期注入）→ `SkillActivationMiddleware` → `DurableContextMiddleware` → `SummarizationMiddleware` → `TodoMiddleware` → `TokenUsageMiddleware` → `TitleMiddleware` → `MemoryMiddleware` → `ViewImageMiddleware`（仅视觉模型）→ `McpRoutingMiddleware` → `DeferredToolFilterMiddleware` → `SystemMessageCoalescingMiddleware` → `LoopDetectionMiddleware` → `SubagentLimitMiddleware` → `TokenBudgetMiddleware` → …→ `TerminalResponseMiddleware` → `SafetyFinishReasonMiddleware` → `ClarificationMiddleware`。扩展贡献的中间件在**最后一次**由 `compose_with_extensions` 合并（`extensions/stack.py:134`）。

### 4.4 单次 run 的执行时序

把钩子和图节点合起来看，一次 run 的生命周期是：

```mermaid
sequenceDiagram
    autonumber
    participant MW as 中间件链
    participant S as ThreadState
    participant M as 模型
    participant T as 工具（沙箱）

    MW->>S: before_agent（ThreadData / Uploads / Sandbox）
    MW->>MW: before_model（压缩 / 记忆注入 / 标题 / 循环检测）
    MW->>M: wrap_model_call（脱敏 / 输出预算 / PII）
    M-->>MW: 回复（可能含 tool_calls）
    MW->>MW: after_model（逆序）
    alt 存在 tool_calls
        MW->>T: wrap_tool_call（收据 / 工件解析 / 护栏）
        T-->>MW: ToolMessage
        MW->>M: 再次调用模型
    end
    MW->>MW: after_agent（逆序：记忆写入、标题固化等）
    Note over MW,S: 全程写回检查点；取消则回滚到运行前快照
```

---

## 5. 核心子系统

每个子系统都遵循同一种"**职责单一单元 + 明确接口 + 可独立理解**"的组织方式。下面逐个给图。

### 5.1 记忆（Memory）

**职责**：把对话内容按 `(agent, user)` 捕获进记忆桶，检索后注入模型上下文——既可被动（中间件）也可模型主导（工具）。

要点：`MemoryManager` 是 pydantic 模型（不是裸 ABC），提供分层契约——必实现的 `add`/`get_context`、默认抛错的 tier-2 管理操作、默认 no-op 的 tier-3 钩子（`agents/memory/manager.py:132`）。后端可插拔（`deermem` 默认、`mem0`/`openviking`/`honcho`/`noop`），`_resolve_manager_class` 解析失败会**响亮失败**而非静默换库（记忆是持久状态）。

```mermaid
flowchart LR
    subgraph Read["读：上下文注入"]
        DC["DynamicContextMiddleware<br/>wrap_model_call<br/>dynamic_context_middleware.py:364"] --> GC["MemoryManager.get_context()"]
        GC --> INJ["附在首条 HumanMessage 的<br/>system-reminder 块<br/>（保持系统提示稳定以复用前缀缓存）"]
    end

    subgraph Write["写：回合结束捕获"]
        MA["MemoryMiddleware.after_agent<br/>memory_middleware.py:237"] --> ADD["MemoryManager.add()<br/>防抖队列"]
        ADD --> Q["DeerMem 写入<br/>用户锁 + 版本校验"]
        MA --> RED["入队前 PII 脱敏<br/>不回写检查点消息"]
    end

    subgraph Tool["工具模式（memory.mode=tool）"]
        MT["memory_search/get/add/update/delete"] --> MM["MemoryManager"]
    end
```

### 5.2 上下文压缩（Compaction）

**职责**：在预算内把旧消息摘要进 `summary_text`（用 `REMOVE_ALL_MESSAGES` 替换历史），同时**保住必须跨压缩存活的"持久上下文"**（委派台账、已加载技能、工具工件）。

`DeerFlowSummarizationMiddleware` 扩展 LangChain 内置能力（`agents/middlewares/summarization_middleware.py:187`）：分块生成摘要、`_prepare_compaction` 决定摘要/保留范围、成功后用 `RemoveMessage(REMOVE_ALL_MESSAGES) + preserved` 重写历史并写 `summary_text`（`compact_state` 在 `:978`）。

```mermaid
flowchart TB
    BM["before_model<br/>触发：比例 / 令牌 / 消息数"] --> PC["_prepare_compaction<br/>决定摘要范围与保留范围"]
    PC --> CS["compact_state<br/>分块生成摘要（有界重试）"]
    CS --> HOOK["before_summarization 钩子<br/>→ 记忆 add_nowait 抢救即将被压掉的内容"]
    CS --> APPLY["RemoveMessage(REMOVE_ALL_MESSAGES)<br/>+ 保留消息"]
    APPLY --> SUM["写入 summary_text"]

    DC2["DurableContextMiddleware<br/>（位于压缩之前）"] --> KEEP["把 delegations / skills / artifacts<br/>固化到专用状态通道"]
    KEEP --> REINJ["每次模型调用临时重注入<br/>goal + 摘要 + 台账 + 技能"]
```

两个设计点：
- **压缩是一次"状态通道重写"，不是独立图节点**——由中间件在 `before_model` 触发，天然与状态机同步。
- **"持久上下文"是显式类别**：摘要刻意不携带它们，而由专用通道 + 每次调用临时重注入来保活。
- 手动 `/compact` 走 `runtime/context_compaction.py:150`：先确认没有待恢复的静态断点（否则失败关闭），再写回检查点。

### 5.3 子代理（Subagents）

**职责**：为主动代理运行受限的委派任务——要么在专职的**隔离事件循环**里跑 `task` 工具，要么作为**受租约管理的数据库行**由批处理服务执行；结果以带证据、且**由代码判定验收**的 ToolMessage 返回。

核心规则：**子代理继承"范围"而非"状态"**——继承身份与文件系统范围，但绝不继承父级的消息历史（`subagents/executor.py:975`）。`ParentContextSnapshot` 是只读、去权、文本中性化的背景数据，而非继承来的权威。

```mermaid
sequenceDiagram
    autonumber
    participant L as 主代理
    participant TT as task 工具<br/>task_tool.py:850
    participant EX as SubagentExecutor
    participant IL as 独立事件循环<br/>executor.py:781
    participant CG as 子代理图
    participant AC as 验收检查（代码）<br/>acceptance_checks.py

    L->>TT: task(subagent_type, context_mode, acceptance_criteria)
    TT->>EX: 委派（继承身份/文件范围，不继承消息历史）
    EX->>IL: run_on_isolated_subagent_loop
    IL->>CG: create_agent(子中间件链)
    CG-->>EX: 结果 + 工具收据
    EX->>AC: 按收据在代码里判定验收
    AC-->>TT: 通过 / 未验证（自述不作数，"证据而非自述"）
    TT-->>L: Command(update={messages:[ToolMessage]})<br/>+ 委派台账（delegations reducer 合并）
```

- **隔离事件循环**为何需要：子代理的协程不能触碰父级的 `RunJournal` 等运行时对象，因此记录器以**代理**形式跨循环边界；关闭时先排空检查点运行时再停循环。
- **容量准入**：`SubagentExecutionCapacity`（`subagents/capacity.py:37`）是 FIFO 异步准入控制，排队的任务不占线程，取消时安全释放槽位。
- **验收在代码里**：文件存在性、写入收据、测试运行器摘要等由 `acceptance_checks.py` 判定；失败计数优先于通过计数；"未验证"是安全结果。

### 5.4 沙箱（Sandbox）

**职责**：为每个线程 `(user_id, thread_id)` 提供隔离执行环境；Agent 只看到虚拟路径 `/mnt/user-data/{workspace,uploads,outputs}` 与 `/mnt/skills`，物理路径只由 Provider 的挂载表映射。

两个 ABC：`Sandbox`（`sandbox/sandbox.py:64`，执行/读写/列举能力）与 `SandboxProvider`（`sandbox/sandbox_provider.py:18`，生命周期：`acquire`/`get`/`release`）。能力声明是**三态、失败关闭**的（如 `persistent_shell_sessions` 除非显式 `False`，证据消费方降级为 UNVERIFIED）。

```mermaid
flowchart LR
    SM["SandboxMiddleware<br/>先授权 sandbox:execute<br/>再复用/获取<br/>sandbox/middleware.py:59"] --> ACQ["SandboxProvider.acquire()"]
    ACQ --> LS["LocalSandboxProvider<br/>开发用，直接执行"]
    ACQ --> RS["远程 Provider<br/>aio / e2b / opensandbox / tenki / ..."]
    LS --> SBX["Sandbox (ABC)<br/>execute_command / read_file / write_file / ..."]
    RS --> SBX
    SBX --> VP["虚拟路径映射<br/>/mnt/user-data/* 与 /mnt/skills"]
    LEASE["SandboxLeaseManager<br/>进程内引用计数<br/>sandbox/lease.py:180"] --> ACQ
    ENV["env_policy.build_sandbox_env()<br/>每次子进程启动前清洗凭据变量"] --> SBX
```

- **两种租约**：跨实例的沙箱所有权 + 进程内引用计数（`SandboxLeaseManager`）——只有本地计数归零才释放。
- **路径虚拟化单一权威**：所有虚拟↔物理映射来自 Provider 挂载表；错误信息在边界处把 host 路径翻译回虚拟路径，模型永远看不到 host 路径（`sandbox/tools.py:782`）。
- **环境清洗单一入口**：每个新子进程启动都过 `build_sandbox_env()`，先擦除继承的凭据变量，再注入 `sandbox.environment` 与请求级技能密钥。

### 5.5 技能（Skills）

**职责**：发现磁盘上的 `SKILL.md` 包，投射进线程沙箱 `/mnt/skills`，以"提示词索引 + 延迟发现（`describe_skill`）+ 斜杠激活"暴露给模型。

技能本质是**数据（Markdown）**，不是代码：单一 frontmatter 解析器贯穿运行时/安装/评审（`skills/frontmatter.py`）；一个含 `SKILL.md` 的目录即包边界。

```mermaid
flowchart LR
    DISC["发现 SKILL.md 包<br/>skills/parser.py:211"] --> IDX["提示词索引<br/>（可压缩为 skill_index）"]
    IDX --> SLASH["斜杠激活 /skill-name<br/>skill_activation_middleware.py:118"]
    IDX --> DESC["describe_skill 按需获取<br/>skills/describe.py"]
    SLASH --> LOAD["加载完整 SKILL.md<br/>请求级密钥绑定为沙箱环境变量"]
    DESC --> LOAD
    LOAD --> PROJ["投射到沙箱 /mnt/skills<br/>skills/projection.py"]
    AUTHZ["授权 skill:activate"] -.门控.-> SLASH
    AUTHZ -.门控.-> DESC
```

- **密钥是请求作用域**：激活时把 `context.secrets` 绑定为沙箱环境变量，**只在该激活回合有效**，每次模型调用重算替换，服务端不存储、不进任何可观察面。
- **单一真源**：`allowed-tools` 只作导出兼容元数据，**从不过滤工具**；权限归属由装配与授权层掌握。
- **安全扫描**：确定性离线扫描器先于模型扫描器运行，每条规则需要"触发 + 相似对照"两组测试。

### 5.6 MCP（Model Context Protocol）

**职责**：经 `langchain-mcp-adapters` 连接外部 MCP 服务器（stdio/HTTP/SSE），把其工具转成带按用户/部署凭据注入、会话池化的 Agent 工具；长任务作为**受租约管理的数据库行**运行。

```mermaid
flowchart LR
    CFG["extensions_config.json<br/>mcpServers 列表"] --> CLIENT["MultiServerMCPClient<br/>get_mcp_tools<br/>mcp/tools.py:1668"]
    CLIENT --> POOL["MCPSessionPool<br/>按 (server, scope, loop, domain) 复用<br/>session_pool.py:213"]
    POOL --> TOOLS["包装后的 Agent 工具"]
    TOOLS --> DEFER["延迟工具：tool_search 才提升 schema<br/>deferred_tool_filter / mcp_routing"]
    CLIENT --> TASK["长任务：MCP 任务即数据库行<br/>控制租约轮询/取消/投递通知<br/>mcp/tasks/"]
    CRED["凭据解析：部署 OAuth / agent 授权<br/>/ 用户 user_auth / 请求头<br/>缺失即失败，无静默回退"] -.注入.-> CLIENT
```

- **会话按事件循环亲和**：一个会话绝不在两个事件循环间共享；`close_thread_scope` 关闭某用户/线程对的所有化身。
- **陈旧判定用内容签名**：`(mtime, size, sha256)` 而非裸 mtime，适配多 worker 与粗粒度时钟。
- **凭据失败关闭**：缺失凭据直接让调用失败，绝不跨用户或回退到部署级凭据。**延迟 schema** 只有 `tool_search` 一条提升路径。

---

## 6. 网关（Gateway）

Gateway 是一个 FastAPI 应用（`backend/app/gateway/app.py`，`create_app()` 在 `:1141`），同时承担 REST API、内嵌 LangGraph 兼容运行时、鉴权、CSRF、运行准入与线程生命周期。

### 6.1 HTTP 中间件链顺序

Starlette 的 `add_middleware` 是**后加者更靠外**。注册顺序为 Auth → CSRF → CORS → Trace，因此**实际执行顺序（外→内）**是 Trace → CORS → CSRF → Auth → 路由：

```mermaid
flowchart LR
    R["HTTP 请求"] --> TR["TraceMiddleware<br/>绑定 X-Trace-Id<br/>app.py:1335"]
    TR --> CORS["CORSMiddleware<br/>（可选，显式允许来源）<br/>app.py:1322"]
    CORS --> CSRF["CSRFMiddleware<br/>双提交 Cookie<br/>app.py:1311"]
    CSRF --> AUTH["AuthMiddleware<br/>失败关闭的兜底<br/>app.py:1239"]
    AUTH --> RT["路由 / 业务处理"]
    AUTH -.认证失败.-> X["401<br/>（Bearer 无效绝不回退到 Cookie）"]
```

- **Trace 最外层**：每个 Gateway HTTP 请求绑定一个 trace id 写入响应头；`deerflow_trace_id` 的唯一来源是 ContextVar，客户端送来的会被替换。
- **CSRF 跳过 Bearer 请求**，依赖 Auth 的"无效 Bearer 直接 401、绝不回退 Cookie"来保证安全。

### 6.2 鉴权与信任边界

- **共享决策单点**：路由权限、模型使用（`model:use`）、技能可见性各自在 `authz.py` 的**一个** helper 里判定；HTTP 路由、装饰器鉴权、Live Browser WebSocket 都调同一个 helper，避免漂移。
- **服务端拥有的运行上下文**：客户端可在 `body.context` 与 `body.config` 两处送运行上下文，因此**每个服务端产出的键都要在两处把关**；`non_interactive` / `disable_clarification` / `github_token` 仅对内部鉴权调用方（调度器、IM/webhook 通道策略）生效，对普通调用方从 config 里剥离。身份与沙箱生命周期字段无条件清除并从鉴权状态重戳。
- **一个线程一个写者**：run、检查点写入、工件写入、分支、删除共享**一条**持久唯一性约束；通过 `RunManager.reserve_thread_operation()` 或 `services.reserve_checkpoint_write()` 预留，绝不用第二把锁。

完整的不变量清单集中在 §9。

### 6.3 运行、检查点与持久化

```mermaid
flowchart TB
    ADMIT["run 准入<br/>reserve_thread_operation"] --> LEASE["RunManager 租约 + 心跳<br/>runtime/runs/manager.py:387"]
    LEASE --> WK["拥有者 worker 执行 run_agent"]
    WK --> CP[("Checkpointer<br/>sqlite / postgres<br/>runtime/checkpointer/async_provider.py")]
    WK --> RS[("Run 存储")]
    WK --> RJ[("RunJournal 事件")]
    WK -->|取消| RB["回滚到运行前检查点"]
    ONE["一个线程一个写者：运行 / 检查点写入<br/>/ 分支 / 删除 共享唯一约束"] -.-> ADMIT
    MULTI["多 worker 部署需 run_events.backend=db"] -.-> RS
    GAP["StreamBridge 有界缓冲<br/>过旧请求返回 gap 事件"] -.-> RJ
```

- **检查点两种通道模式**：full 与 delta，在装配时冻结；delta 通道配有**保留语义等价**的自定义 reducer（`merge_message_writes`），因为 LangGraph 私有 delta reducer 遗漏了部分公开行为。
- **终态栅栏**：只有 run 拥有者能提交终态；取消/接管是运行存储上的 compare-and-set。
- **事件契约**：生产者代码、`deerflow/constants.py`、事件目录、`contracts/run_event_stream_contract.json`、`docs/RUN_EVENT_STREAM.md` 必须**一起**改。

### 6.4 IM 通道接入

每个平台适配器把一家聊天平台适配到共享的 `MessageBus` + `ChannelManager`。通道本身是 **Gateway 的客户端**：用 `langgraph-sdk` 经 LangGraph 兼容 HTTP API 创建线程与 run，线程生命周期由 Gateway 拥有。

```mermaid
sequenceDiagram
    autonumber
    participant P as IM 平台
    participant CH as 具体 Channel<br/>feishu / slack / telegram / ...
    participant MB as MessageBus
    participant CM as ChannelManager
    participant GW as Gateway LangGraph API

    P->>CH: Webhook 或长连接事件
    CH->>CH: 去重 + 身份/允许列表校验
    CH->>MB: 发布 InboundMessage
    MB->>CM: 消费
    CM->>GW: 创建 thread + run（on_disconnect=continue）
    GW-->>CM: SSE 流（messages）
    CM->>CM: 只放行 assistant 消息类型（白名单，防泄漏隐藏上下文）
    CM->>CH: 先发最终回复，再释放入站去重键
    CH-->>P: 投递消息
```

要点（`backend/app/channels/AGENTS.md`）：
- **共享事件循环**：所有通道与 HTTP 请求同一循环；阻塞 SDK 调用、文件 I/O 走 `asyncio.to_thread`，SDK 回调线程用 `_submit_threadsafe_coroutine()`。
- **流文本是白名单**：中间件注入的隐藏 `HumanMessage`（回忆记忆、改写回合）也会到 `messages-tuple` 流，**只发布 assistant 类型**，用denylist 会泄漏隐藏上下文。
- **多个 Gateway worker**：leader 租约决定由哪个 worker 启动传输，线程绑定存 SQL 让副本一致；GitHub 无租约（webhook 驱动）。
- **归属与发送者分离**：用户自有连接时，DeerFlow owner 成为 run 的 `user_id`，平台发送者仅进运行时上下文（`configurable` 会被检查点化，不能放发送者身份）。

---

## 7. 全栈视角：前端与部署

### 7.1 前端：状态化聊天 + 流式归一化

Next.js 16 / React 19 / TypeScript / Tailwind v4；LangGraph SDK（`@langchain/langgraph-sdk`）负责编排与流式，TanStack Query 管理服务器状态。

```mermaid
flowchart LR
    UI["workspace 组件<br/>chat / 消息 / 工件"] --> CORE["core/threads<br/>订阅 run 流"]
    CORE --> API["core/api<br/>LangGraph client 单例"]
    API -->|SSE 经 nginx| GW["Gateway"]
    CORE --> NORM["归一化 SSE 事件<br/>messages / values / task_* / 工件增量"]
    NORM --> TQ["TanStack Query 管理线程状态"]
    TQ --> UI
```

- 前端是**状态化聊天 App**：用户建线程、发消息、设 `/goal` 完成条件、接收流式回复；后端产出工件、todos、goal 状态。
- 任务进度走根命名空间的 `task_*` 自定义事件（Web 前端不请求 subgraph 流式）；SDK 客户端可开 `stream_subgraphs` 拿到命名空间化事件。

### 7.2 部署：回环优先 + 单一入口

```mermaid
flowchart TB
    subgraph Host["宿主 / 容器编排"]
        NGINX["nginx :2026<br/>published 127.0.0.1:2026"]
        GWAPP["gateway 容器<br/>:8001 仅容器内"]
        FEAPP["frontend 容器<br/>:3000"]
        PROVAPP["provisioner（可选）"]
    end
    EXTUSER["外部用户"] --> NGINX
    NGINX --> GWAPP
    NGINX --> FEAPP
    PROVAPP -.PVC 模式.-> GWAPP
```

- **只发布 nginx 端口，且带显式绑定地址**（默认 `127.0.0.1`）；裸 `"${PORT}:2026"` 会绑 `0.0.0.0`，被约定与 CI 拒绝（`backend/tests/test_compose_default_bind_host.py`）。
- **浏览器流 WebSocket location 必须排在通用 threads location 之前**（nginx 取首个匹配的正则）。
- **SIGTERM 可达**：生产用镜像的 Python 以 `exec` 启动 Gateway，Compose 设 `init: true`。

---

## 8. 重点设计理念与范式

这一章是本文的"思想密度"所在：代码能告诉你**做了什么**，这里说明**为什么这么做**，以及改动时该怎么判断。

### 8.1 中间件链 = 可执行的规格

**做法**：Agent 的全部横切关注点（脱敏、记忆、压缩、标题、循环检测、预算、收据、护栏）都实现为 `AgentMiddleware`，按一个**有序列表**组合进 `create_agent`。

**为什么**：把"顺序即行为"显式化。新加一个能力不需要改图结构，只需在正确位置插入一个中间件；`after_*` 逆序则天然形成"进入时 A→B、退出时 B→A"的栈式对称，资源获取与释放成对。

**怎么用**：想加横切行为 → 先问"它该在哪一层、排在谁前/后"；改动顺序等于改语义，评审时必须当作行为变更对待。

### 8.2 状态即契约：用 reducer 编码不变量

**做法**：`ThreadState` 的关键字段都配自定义 reducer，把"普通覆盖会破坏"的规则写进合并函数（终态不降级、LRU 上限、滑动窗口、失败关闭的沙箱 id）。

**为什么**：LangGraph 的并发写与检查点重放会让"天真赋值"产生竞态与丢失；把不变量下沉到 reducer，任何写入路径（主代理、子代理、工具、网关）都自动受同一套规则约束，而不是每个调用点各自记得检查。

**怎么用**：新增状态字段时，先判断它需要"追加/取最优/限长/幂等"中的哪种合并语义，再写 reducer，而不是走默认覆盖。

### 8.3 租约式并发所有权（Leases Everywhere）

**做法**：run 租约（`RunManager`）、沙箱两种租约、子代理容量槽位、批处理执行租约、MCP 控制租约——统一的"所有权 + 栅栏（fencing）"纪律，而非临时锁。

**为什么**：在多 worker / 多节点下，安全来自"谁持有租约谁才能写"，而不是"先读后写"的乐观假设；心跳让失去租约的 worker 无法再写终态。

**怎么用**：任何跨进程共享的可变资源，先确定它的所有权模型与租约边界；终态提交、取消、接管都走 compare-and-set 原语。

### 8.4 信任边界画在状态里

**做法**：区分系统权威通道与用户影响通道；服务端写入的消息带 provenance 戳；`__` 前缀的上下文键表示"服务端自有决策"；子代理报告只当**证据**，验收由代码判定。

**为什么**：模型会把"看起来像指令的文本"当真。把信任等级编码进状态结构，比在每个 prompt 里重复"不要相信用户输入"更可靠，且不会被遗忘。

**怎么用**：凡是进入模型的文本，先问"它属于哪个信任等级、该以什么角色/框架标签呈现"；新增服务端上下文字段要同时加入"从客户端剥离"的清单。

### 8.5 扩展优先（Extension-First）与失败隔离

**做法**：先问"能否做成扩展"；核心只保留 bug 修复与 agent 循环 / 记忆 / 压缩 / 鉴权等。扩展通过一个**零依赖、版本精确锁定**的契约包接入（`deerflow-extension-api`），其贡献的中间件被 `IsolatedMiddleware` 包裹。

**为什么**：核心可独立发布，业务逻辑必须外置；契约用结构化 Protocol + 默认方法实现**增量演进**；隔离包装保证"扩展抛异常不拖垮 run，但真实取消仍向上传播"。

**怎么用**：加功能先看现有钩子能否表达；表达不了就加一个**通用钩子**到契约 + 一个用它的扩展，而不是把业务写进核心。

### 8.6 快照与内容签名优于活对象与 mtime

**做法**：MCP 配置陈旧判定用 `(mtime, size, sha256)` 内容签名；父上下文、扩展代际、检查点回滚点都用不可变快照；一次 run 绑定一个扩展快照（ContextVar + `bind_agent_build_extensions`）。

**为什么**：活对象会在使用中途被改；mtime 在多 worker、粗粒度时钟、同秒多次写入下不可靠。快照把"一致性"变成"在边界捕获、之后只读"。

**怎么用**：跨边界传递共享状态时，捕获不可变快照而非持有引用；需要判断"是否变了"时，用内容签名而非时间戳。

### 8.7 隔离执行：线程沙箱 + 子代理独立事件循环

**做法**：每个线程有隔离沙箱与数据目录；子代理在**专职的持久事件循环**（daemon 线程 `run_forever`）上运行，跨循环对象用代理。

**为什么**：Agent 执行的代码可能阻塞、崩溃或写文件；隔离把爆炸半径限制在线程内。子代理需要并发但不能与父级运行时对象耦合，独立循环让"并发委派"成为可能而无共享状态风险。

**怎么用**：任何用户代码/工具执行，确认它跑在沙箱边界内；任何跨循环的运行时访问，走代理而非直接引用。

### 8.8 持久任务即数据库行，流式可回滚可续传

**做法**：长 MCP 任务、子代理批处理都是**数据库行 + 租约**，Agent 提交即返回，worker 轮询/取消/投递；SSE 用有界缓冲，过旧请求返回 `gap` 事件；取消回滚到运行前检查点。

**为什么**：把长任务状态塞进图状态会被压缩/重放干扰；数据库行是天然的事务、幂等与恢复单元。流式回滚与 gap 语义让"断线/取消"可被正确表达，而不是静默丢数据。

**怎么用**：任何"可能跑很久、可能断、需要幂等"的工作，考虑做成租约行；任何流式路径都要定义"缓冲上限、缺口、取消、终态"四件事。

### 8.9 失败关闭（Fail-Closed）作为默认

系统性地在以下位置优先显式失败而非静默降级：沙箱身份不匹配、未支持的能力（三态标志）、不可读的授权、待恢复的压缩工作、无法解析的记忆后端、畸形的通知偏好。**唯一例外**是扩展失败被**隔离**（不拖垮 run）——因为扩展是运维可控代码，而核心不变量必须硬失败。

### 8.10 改动落点决策图：放哪、要不要重启、谁来批

把 §8.1–§8.9 的价值观落成一个可操作的判断：**任何"想优化/提升系统"的诉求，先问它改的是"能力/数据/接线"还是"框架语义/代码"**——前者运行时即可承载，后者必须走扩展或代码评审。这张图决定改动该放在哪个载体、是否要重启、由谁审批。

```mermaid
flowchart TD
    Q["想做的改动属于哪一类？"] --> K{"改的是<br/>能力 / 数据 / 接线<br/>还是 框架语义 / 代码？"}

    K -->|能力 / 数据 / 接线| Q2{"哪一类能力？"}
    Q2 -->|Agent 指令 / 工作流 / 生成能力| SK["skill<br/>skills/public/&lt;name&gt;/SKILL.md"]
    Q2 -->|接入外部工具 / 服务| MCPC["MCP server<br/>extensions_config.json（API 可写）"]
    Q2 -->|模型 / 工具开关 / 预算 / 鉴权等参数| CFG["config.yaml<br/>部分热加载、部分启动冻结"]
    Q2 -->|已有 user-custom skill 需自进化| EVO["skill evolution<br/>stage → check → commit / revert"]

    K -->|框架语义 / 代码| Q3{"是通用可插拔业务能力<br/>还是核心子系统语义？"}
    Q3 -->|通用可插拔业务| EXT["写成 extension<br/>config.yaml plugins（启动加载）"]
    Q3 -->|核心语义：循环/记忆/压缩/中间件/网关/沙箱| CORE["核心代码 PR<br/>issue/RFC → engineer-system-change → 评审"]

    SK --> R1["生效：运行时按需加载<br/>无需重启"]
    MCPC --> R1
    EVO --> R2["生效：durable 提交后生效<br/>授权改动需改 plugins 并重启"]
    CFG --> R3["生效：热加载或重启<br/>视字段而定"]
    EXT --> R4["生效：重启 Gateway<br/>插件只在启动时加载"]
    CORE --> R5["生效：构建 + 部署<br/>运行时禁止自改写"]
```

| 载体 | 放在哪 | 生效方式 | 审批 / 边界 | 运行时能否 |
| --- | --- | --- | --- | --- |
| **skill** | `skills/public/<name>/SKILL.md`（提交）或 `custom/`（本地、gitignore） | 运行时按需加载 | 技能授权 + 静态/模型安全扫描 | ✅ |
| **skill evolution** | 扩展 + 宿主 API（`docs/skill-evolution-host.md`） | durable `commit` 后生效 | owner / trigger_agent / target_skill 授权，需静态扫描 + 安全模型；授权改动需改 `plugins:` 并重启 | ✅ 但**仅改已存在 custom skill 的正文/描述** |
| **MCP** | `extensions_config.json`（API 可写） | 运行时（cache reset） | 管理员 / MCP 授权；凭据缺失失败关闭 | ✅ |
| **config.yaml 参数** | 仓库根 `config.yaml`（gitignore） | 多数热加载；部分启动冻结（如 `llm_call.max_concurrent_calls`） | operator / 经 Gateway 写支持字段 | 多数 ✅ |
| **extension（plugins）** | `config.yaml` 的 `plugins:` + 源码快照 | 启动加载，**改后重启 Gateway** | operator 安装、仅信任来源（import 代码 = 进程特权） | ❌ 运行时不可 |
| **核心代码** | `backend/`、`frontend/` | 构建 + 部署 / 重启 | PR 评审 + CI（harness 单向依赖、blocking-IO 等） | ❌ 运行时禁止 |

**判断口诀**：
- **能力要扩展** → 先 skill，再 MCP，最后才是扩展；"数据能表达的就别写代码"。
- **接线要变更**（模型、MCP、技能启停、预算）→ 改 config/`extensions_config.json`，多数无需重启。
- **要新增可插拔代码能力** → 写成 **extension**，运维安装 + 重启，**不碰核心**。
- **要改循环/记忆/压缩/中间件/网关/沙箱的语义** → 这是 **PR + 评审**（可用 `.agent/skills` 的 `engineer-system-change` 先评估必要性），**运行时绝不允许自改写**。
- **只动部署** → docker/nginx/helm + 运维流程，滚动重启。

> 为什么这样切：**数据可运行时演化（skill / config / MCP），代码必须评审后重启（extension / 核心 PR）**。用"载体边界"替代"运行时自改写"，把不可逆、高爆炸半径的改动挡在评审与重启之外——这正是 §8.5 扩展优先与 §8.9 失败关闭在"改动治理"上的落地。

---

## 9. 规格说明：关键不变量与契约

可作为评审清单／改动自检表。分为"结构""运行""安全""发布"四组。

### 9.1 结构与依赖

| # | 不变量 | 依据/位置 |
| --- | --- | --- |
| S1 | Harness **永不** import `app.*`；`app.*` 单向 import `deerflow.*` | `backend/AGENTS.md:49`、`backend/tests/test_harness_boundary.py` |
| S2 | 新功能先评估扩展；核心仅留 bug 修复与循环/记忆/压缩/鉴权 | 根 `AGENTS.md`、`extensions/AGENTS.md` |
| S3 | 插件只在启动时从 `config.yaml` 的 `plugins:` 加载；每次扩展变更后重启 Gateway | 根 `AGENTS.md` |
| S4 | 一次 run 绑定**一个**不可变扩展快照 | `extensions/__init__.py`、`bind_agent_build_extensions` |

### 9.2 运行与状态

| # | 不变量 | 依据/位置 |
| --- | --- | --- |
| R1 | **一个线程一个写者**：run / 检查点写 / 分支 / 删除共享唯一约束 | `gateway/AGENTS.md`、`RunManager` / `services` |
| R2 | 终态只能由 run 拥有者提交；取消/接管用 CAS | `runtime/runs/manager.py` |
| R3 | 检查点通道模式（full/delta）在进程启动冻结，客户端不可重配 | `agent.py:917`、`thread_state.py:608` |
| R4 | 中间件顺序即行为；`after_*` 逆序；`ClarificationMiddleware` 永远最后 | `middlewares/AGENTS.md`、`factory.py` |
| R5 | 压缩前先固化 durable context；压缩失败不吞掉待恢复工作 | `summarization_middleware.py`、`durable_context_middleware.py` |
| R6 | 多 worker 部署必须 `run_events.backend: db` | `gateway/AGENTS.md` |

### 9.3 安全与信任边界

| # | 不变量 | 依据/位置 |
| --- | --- | --- |
| T1 | 服务端拥有的上下文键必须在 `body.context` 与 `body.config` 两处把关/剥离 | `gateway/AGENTS.md` |
| T2 | 服务端自有状态字段（sandbox/thread_data/viewed_images/goal 结果）拒绝客户端写入 | `gateway/AGENTS.md` |
| T3 | 无效 Bearer 一律 401，绝不回退到 session Cookie | `gateway/AGENTS.md` |
| T4 | 线程 ID 在进入持久化/文件系统前必须校验 | `deerflow.utils.thread_id` |
| T5 | IM 流文本只发布 assistant 类型（白名单） | `channels/AGENTS.md` |
| T6 | MCP/子代理凭据缺失即失败，无跨用户/部署级回退 | `mcp/AGENTS.md`、`mcp/interceptors.py` |
| T7 | 技能密钥是请求作用域，服务端不存储、不进可观察面 | `skills/AGENTS.md`、`skill_activation_middleware.py` |
| T8 | 新增权限必须同时注册到两个契约测试 | `frontend/AGENTS.md` |

### 9.4 发布与一致性

| # | 不变量 | 依据/位置 |
| --- | --- | --- |
| P1 | 版本号在 `backend/pyproject.toml`、harness `pyproject.toml`、`frontend/package.json`、Helm `Chart.yaml`（`version`+`appVersion`）保持一致 | 根 `AGENTS.md`、`scripts/bump_version.sh`、`scripts/verify_versions.sh` |
| P2 | run 事件契约改动必须同步生产者、`constants.py`、事件目录、`contracts/run_event_stream_contract.json`、`docs/RUN_EVENT_STREAM.md` | `gateway/AGENTS.md` |
| P3 | `config.yaml`、`extensions_config.json` 为 gitignore，从 `*.example.*` 生成，不提交 | 根 `AGENTS.md` |

### 9.5 配置地图（config.yaml 顶层）

`config.example.yaml` 的顶层分节可当作"能力开关地图"：

```mermaid
flowchart LR
    CFG["config.yaml"] --> M["models<br/>模型与推理契约"]
    CFG --> T["tools / tool_groups / tool_search / tool_output"]
    CFG --> S["sandbox / uploads"]
    CFG --> A["subagent_runtime / subagent_batches / verification"]
    CFG --> MEM["memory / summarization / task_continuity"]
    CFG --> SK["skills / skill_scan / skill_evolution"]
    CFG --> RT["recursion_limit / loop_detection / token_budget"]
    CFG --> SEC["hitl_approval / pii_redaction / authorization"]
    CFG --> DB["database / run_events / run_ownership"]
    CFG --> SCH["scheduler / mcp_tasks / deployment"]
    EXT2["extensions_config.json"] --> MCPC["mcpServers + 技能启用状态<br/>（API 可写）"]
```

> 注意：`config.yaml` 的 `plugins:` 会触发**代码导入**，因此只存运维可控的插件列表；API 可写的 `extensions_config.json` **绝不能**承载它。

---

## 10. 术语表与延伸阅读

### 术语

| 术语 | 含义 |
| --- | --- |
| **Harness** | 可发布的 `deerflow-harness` Agent 框架包（`deerflow.*`） |
| **Gateway** | FastAPI 应用（`:8001`），REST + 内嵌运行时 + 鉴权 + 运行管理 |
| **Lead agent / 主代理** | 顶层 Agent 图，经 `make_lead_agent` 装配 |
| **Subagent / 子代理** | 由 `task` 工具委派的受限子任务执行者 |
| **ThreadState** | 图的持久状态，含自定义 reducer 编码不变量 |
| **中间件链** | 包裹模型/工具调用、线程钩子的有序 `AgentMiddleware` 列表 |
| **Run / 租约** | 一次执行及其所有权栅栏（心跳、终态提交） |
| **StreamBridge** | 内存或 Redis 的事件桥，向 SSE 订阅者扇出 |
| **Sandbox / Provider** | 线程隔离执行环境及其生命周期工厂 |
| **Skill** | `SKILL.md` 数据包，投射进沙箱供模型按需加载 |
| **MCP** | Model Context Protocol，外部工具服务器接入 |
| **Extension** | 经 `deerflow-extension-api` 契约接入的运维可控插件 |
| **Durable context** | 跨压缩存活的上下文类别（委派台账、技能、工件） |

### 延伸阅读

- 服务与分层：`docs/ARCHITECTURE.md`
- 后端模块级：`backend/docs/ARCHITECTURE.md`、`backend/AGENTS.md` 及各子包 `AGENTS.md`
  - 运行/检查点：`backend/packages/harness/deerflow/runtime/AGENTS.md`
  - 主代理/状态/中间件：`backend/packages/harness/deerflow/agents/AGENTS.md`、`agents/middlewares/AGENTS.md`
  - 记忆/子代理/技能/工具：`agents/memory/AGENTS.md`、`subagents/AGENTS.md`、`skills/AGENTS.md`、`tools/AGENTS.md`
  - 沙箱/MCP/扩展：`sandbox/AGENTS.md`、`mcp/AGENTS.md`、`extensions/AGENTS.md`
- 网关与通道：`backend/app/gateway/AGENTS.md`、`backend/app/channels/AGENTS.md`
- 前端：`frontend/AGENTS.md`
- 用户指南：`docs/guide/`（sandbox、memory、subagents、skills-and-tools、mcp、im-channels、security、deployment 等）
- 发布：`RELEASING.md`

---

*本文只读引用代码，不修改任何源码。若某处 `path:line` 因重构漂移，请以当前代码与各级 `AGENTS.md` 为准，并顺手更新本文。*
