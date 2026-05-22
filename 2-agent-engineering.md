# 🤖 智能体工程 Session 2 — 智能体工程

**“只能说话的模型是 chatbot，能够行动的模型才是 agent。”**

<br><br>

---

<br><br>

## 2.1 什么是 Agent？

### 最简单的定义

> **Agent** = Loop { Model + Tools }

- **Model**：大脑 - 负责推理、规划、决策
- **Loop**：引擎 - 持续运行直到任务完成
- **Tools**：双手 - 在真实世界里执行动作

<br><br>

---

<br><br>

### Chatbot vs. Agent

```mermaid
graph
    subgraph "Chatbot"
        A[用户输入] --> B[模型] --> C[响应]
    end
```

|                      | Chatbot                | Agent                         |
| -------------------- | ---------------------- | ----------------------------- |
| **Interaction**      | 一次输入 → 一次输出 | 目标 → 循环 → 结果 |
| **Memory**           | 默认没有 | 在多步过程中持续累积 |
| **Tools**            | 没有 | 可以调用工具、API、脚本 |
| **Autonomy**         | 为零 | 自己决定下一步 |
| **Failure handling** | 停止 | 可以重试、改道、升级处理 |

<br><br>

---

<br><br>

### 逐步解释

```mermaid
graph
    subgraph "Agent"
        A[目标 / 任务] --> B[Plan<br>需要哪些步骤？]
        B --> C[Act<br>调用工具或生成内容]
        C --> D[Observe<br>工具返回了什么？]
        D --> E[Reflect<br>任务完成了吗？下一步是什么？]
        E -->|未完成| B
        E -->|完成| F[最终输出]
    end

    style A fill:#2c3e50,color:#fff
    style F fill:#27ae60,color:#fff
    style B fill:#2980b9,color:#fff
    style C fill:#8e44ad,color:#fff
    style D fill:#d35400,color:#fff
    style E fill:#16a085,color:#fff
```

| Step | 发生了什么 | 类比 |
| ----------- | ---------------------------------------- | --------------------------------- |
| **Plan** | 模型把目标拆成步骤 | 高级工程师给 ticket 定义范围 |
| **Act** | 模型调用工具或写出输出 | 工程师执行一条命令 |
| **Observe** | 模型读取工具返回结果 | 工程师查看终端输出 |
| **Reflect** | 模型决定：完成、重试或继续下一步 | 工程师判断下一步该做什么 |

<br><br>

---

<br><br>

## 2.2 Tools — 智能体的双手

### 三类工具

```mermaid
graph TD
    A[Agent] --> B[本地工具]
    A --> C[MCP - 远程工具]
    A --> D[Human-in-the-Loop]

    B --> B1[运行脚本]
    B --> B2[读 / 写文件]
    B --> B3[执行代码]

    C --> C1[调用 REST API]
    C --> C2[查询数据库]
    C --> C3[获取实时数据]

    D --> D1[向用户提问获取输入]
    D --> D2[请求审批]
    D --> D3[失败时升级处理]

    style A fill:#1a1a2e,color:#fff
    style B fill:#2980b9,color:#fff
    style C fill:#8e44ad,color:#fff
    style D fill:#d35400,color:#fff
```

<br><br>

---

<br><br>

### 工具设计原则

> **编写只做一件事、并把这件事做好的程序。**

1. **只做好一件事** - 每个工具只解决一个清晰问题
2. **接口要小** - 输入和输出都应明确且最小化
3. **输出可组合** - 结果要结构化，便于其他工具或 agent 稳定复用

> 如果你觉得这很熟悉，那是因为这本质上就是把 **Unix 哲学** 应用到 agent 工具上。

```text
✅ 好工具名:  get_pod_restart_count(namespace, pod_name) → int
❌ 坏工具名:  do_kubernetes_stuff(query) → "here is some info..."
```

<!--
"human-in-the-loop" is an interesting one.

From human perspective, it means "human" can play a decision-making role in the agent's process.

But, from agent's perspective, the "human" is just another tool it can call when it needs information or output from human.

In the future, "agent" will become a generic role for any autonomous system. Every "agent" can interact with others,
no one cares if it's a human or an AI.

> https://rentahuman.ai/
-->

<br><br>

---

<br><br>

### 通用工具架构

> 在实践里，循环通常是：**加载工具 -> 决策 -> 调用工具 -> 观察结果 -> 再次询问模型**。

- Agent 加载工具列表，以及 `name`、`description`、`use-when` 等元数据
- Agent 把任务和可用工具一起发送给 LLM
- LLM 决定是调用工具，还是直接回答
- 如果调用了工具，工具会和外部服务交互，并把结果返回给 agent
- Agent 再把这个结果送回 LLM，拿到最终回复

```mermaid
sequenceDiagram
    participant A as Agent
    participant L as LLM
    participant T as Tool
    participant S as 外部服务

    A->>A: 加载工具：name, description, use-when
    A->>L: 任务 + 可用工具
    L-->>A: 工具调用决策
    A->>T: call_tool(...)
    T->>S: API / CLI / DB 调用
    S-->>T: 结果
    T-->>A: 工具输出
    A->>L: 工具结果 + 更新后的上下文
    L-->>A: 最终回复
```

<br><br>

---

<br><br>

### MCP 还是 CLI

> MCP 很重要，因为它给了 agents 一种标准化发现和调用工具的方式。

- 它最初的动机之一，是让已有的 HTTP 服务更容易进入 agent 工作流
- 这很有用，因为大多数企业能力本来就封装在 API 后面
- 但 HTTP 是为服务和手写客户端设计的协议，并不是为 LLM 按步骤推理而设计的

### 为什么 CLI 往往更适合 Agent

- 在实践中，很多 agent 更适合使用**CLI 形态的工具**
- CLI 是窄的、明确的、终端原生的：输入进去，文本出来
- 文本输出很适合模型检查、引用、总结，并传给下一步
- CLI 底层依然可以调用同一个远程 API

> 例子：对 agent 来说，`kubectl` 往往比直接调用原始 Kubernetes API 更合适。

<br><br>

---

<br><br>

### Tool 本质上是接口

<!--
We mentioned a lot of components in session 1, e.g. memory, skill, system persona, etc.All of those can be implemented as tools that the agent can interact with, because "context" is everything.

The way to improve your agent, is to improve the tools and shape the context better. The way to control your agent, is to control the tools and the context better.
-->

:thought_balloon: 我们也可以把 Memory 看作一种特殊的工具，agent 可以通过它跨历史步骤读写信息。

```mermaid
sequenceDiagram
    participant G as 目标
    participant A as Agent
    participant M as 记忆
    participant T as 工具

    G->>A: 开始任务
    A->>M: 读取相关历史上下文
    M-->>A: 之前的决策、结果
    A->>T: 行动（工具调用）
    T-->>A: 观察结果
    A->>M: 将新结果写入记忆
    A->>A: 反思 - 完成还是继续下一步？
```

<br><br>

---

<br><br>

## 2.3 多智能体系统

### 当一个 Agent 不够时

> 有些任务对于单个 agent 来说太长、太复杂，或者风险太高。

- **太长**：超过上下文窗口
- **太复杂**：需要并行分工
- **太高风险**：需要第二个 agent 来校验第一个的结果

<br><br>

---

<br><br>

### Orchestrator + Worker 模式

```mermaid
graph TD
    U[用户目标] --> O[编排者 Agent]

    O --> W1[Worker Agent 1<br>数据检索]
    O --> W2[Worker Agent 2<br>分析]
    O --> W3[Worker Agent 3<br>报告生成]

    W1 --> R[聚合结果]
    W2 --> R
    W3 --> R
    R --> O
    O --> F[返回给用户的最终输出]

    style O fill:#2980b9,color:#fff
    style W1 fill:#8e44ad,color:#fff
    style W2 fill:#8e44ad,color:#fff
    style W3 fill:#8e44ad,color:#fff
    style F fill:#27ae60,color:#fff
```

> [Agent2Agent (A2A) Protocol](https://a2a-protocol.org/latest/)


<br><br>

---

<br><br>

### 通信模式

| Pattern | 何时使用 | 示例 |
| ---------------- | ------------------------- | --------------------------------- |
| **Sequential** | A 的输出是 B 的输入 | 获取数据 → 分析 → 报告 |
| **Parallel** | 子任务彼此独立 | 同时分析 3 个服务 |
| **Verification** | 高风险输出 | Agent 1 生成，Agent 2 校验 |

<br><br>

---

<br><br>

## 2.4 🔬 案例分析 — nano-agent

### 它是什么

> 一个轻量级 agent 实现，专注于核心循环和工具编排。

你可以把它理解成：**一个最小但有用的 agent 参考架构。**

```mermaid
graph TD
    A[用户目标] --> B[规划器]
    B --> C[工具路由]
    C --> D[工具执行]
    D --> E[观察]
    E --> F{完成了吗？}
    F -->|否| B
    F -->|是| G[最终响应]

    style A fill:#2c3e50,color:#fff
    style B fill:#2980b9,color:#fff
    style C fill:#8e44ad,color:#fff
    style D fill:#d35400,color:#fff
    style E fill:#16a085,color:#fff
    style G fill:#27ae60,color:#fff
```

### 为什么它适合作为教学案例

| 课程概念 | nano-agent 对应体现 |
| ------------------ | ---------------------------------- |
| **Agent Loop** | 清晰地循环直到完成 |
| **Tool-use** | 结构化工具选择 + 调用 |
| **State/Memory** | 在步骤之间传递观察结果 |
| **Stop Condition** | 每轮都有显式完成判断 |

<br><br>

---

<br><br>

## 2.5 🔬 案例分析 — Oh My OpenAgent (OMO)

> [Oh My OpenAgent](https://github.com/code-yeongyu/oh-my-openagent) 是一个开放的多智能体软件工程系统，围绕具备明确纪律分工的专职 agents 构建。

在多智能体配置里，每个 persona 在共享循环中承担不同责任：

| Persona | 主要多智能体角色 | 在系统中的优势 |
| -------------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Sisyphus** | **主编排者** | 负责全局规划、向专职 agents 分派任务、激进并行执行，并推动任务端到端完成。 |
| **Hephaestus** | **自主深度执行者** | 接收目标级任务，进行深度实现与研究，在无需逐步手把手指导的情况下完成交付。 |
| **Prometheus** | **战略规划者** | 在最前面执行访谈/范围澄清模式，明确约束，并在实现前产出详细执行计划。 |

**它们如何协同工作（多智能体视角）：**

1. **Prometheus** 定义范围和计划。
2. **Sisyphus** 负责编排并并行化工作。
3. **Hephaestus** 自主执行深度任务。
4. **Sisyphus** 汇总结果、验证完成情况，并返回最终输出。

这种角色分离降低了协调开销，提升了并行吞吐，也增强了复杂工程任务的完成可靠性。

<br><br>

---

<br><br>

## 2.6 章节总结（Session 1 + 2）

### 记住三件事

```mermaid
graph LR
    A["1️⃣ Context 就是一切"] --> X[更好的 Agent]
    B["2️⃣ Agent = Loop { Model + Tools }"] --> X
    C["3️⃣ Tools 是 Agent 的双手"] --> X
```

<br><br>

---

<br><br>

### 下一节 — Session 3：护栏工程

> 我们已经学会如何构建一个会行动的 agent。  
> 下一步：如何构建控制它的系统。

```
Session 1: Context Engineering   ✅  — 塑造输入
Session 2: Agent Engineering     ✅  — 构建循环
Session 3: Harness Engineering   →   控制系统
```

<br><br>

---

<br><br>

_🔗 资源_

- _[nano-agent](https://github.com/sanbuphy/nanoAgent) — 精简的 agent loop 参考实现_
- _[Model Context Protocol](https://modelcontextprotocol.io) — MCP 规范_
- _[SKILL](https://agentskills.io/home) — 可移植智能体技能的开放标准_
- _[Discipline Agents in OMO](https://github.com/code-yeongyu/oh-my-openagent) — 面向软件工程任务的多智能体系统_
