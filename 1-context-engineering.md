## 🤖 智能体工程 Session 1 — 上下文工程

**“几十年来，我们一直在争论哪种编程语言最好。Python、Java、JavaScript，还是 C++？”**

**“自然语言赢了。”**

<br><br>

---

<br><br>

## 1.1 编程死了吗？

### 层级正在迁移

```
1950s–1980s   Assembly / Binary       → 告诉机器精确要做什么
1980s–2010s   C / Java / Python       → 更清晰地告诉机器做什么
2022+         Prompt                  → 告诉机器你想要什么
```

- 每一代抽象都让编程变得**更接近人类**
- Prompt（自然语言）是这条演进路线上的下一步
- Python/Java 正在变成新的 Binary

<br><br>

---

<br><br>

### 但软件工程并没有死

> 模型会商品化，围绕模型构建的工程体系才是护城河。

- Claude 3.5 → Claude 4.6：模型变强了，但真正的跃升来自**更好的工具体系**
- ChatGPT vs. Claude Code：同一时代，生产力结果却很不一样
- 发生了什么变化？是**上下文工程**，也就是有意识地塑造模型输入、从而获得更好输出的能力

<br><br>

---

<br><br>

## 1.2 上下文就是一切

### 一个定义统领全局

<!--
Why don't we say "prompt"? prompt usually refers to the surface-level text we write. But "Context" is a more holistic term that includes not just the text, but also the instructions, environments, tools - which everything the model sees before it responds.
-->

> **Context** = 模型在回复之前能看到的一切。

就这么简单。没有魔法，也没有黑箱。

- 模型是无状态的，它只知道你放在它面前的内容
- 更好的上下文 → 更好的输出。每次都是如此。
- 上下文工程 = **有意识地塑造这份输入**的学科

<!--
Today, all the "agentic" techniques are not just chatbot. They are agents which can read/analyze/think various inputs. "Prompt Engineering" is too narrow a term. "Context Engineering" captures the full scope of what we are doing: shaping the entire input space, not just writing clever prompts.
-->

<br><br>

---

<br><br>

### 映射关系：Traditional → Agentic

| 传统工程 | 上下文工程 | 作用 |
| ----------------------- | ------------------- | ------------------------------------ |
| Function                | Command             | 定义单一、限定范围的行为 |
| Package / Module        | Agent               | 封装能力边界 |
| Local Interface(CLI)    | Tools               | 调用本地能力 |
| Remote Interface(API)   | MCP                 | 调用外部服务 |
| Cache                   | Memory              | 避免重复提供上下文 |
| Database                | Vector DB           | 检索语义相关信息 |

<br><br>

---

<br><br>

### 将 Context Window 可视化

```mermaid
graph TD
    A[上下文窗口] --> B[系统提示 / 角色]
    A --> C[记忆]
    A --> D[工具与 MCP]
    A --> E[用户输入]
    A --> F[Few-shot 示例]

    B --> G[模型响应]
    C --> G
    D --> G
    E --> G
    F --> G

    style A fill:#1a1a2e,color:#fff
    style G fill:#16213e,color:#fff
```

<br><br>

---

<br><br>

## 1.3 上下文工程要解决的核心问题

### 问题 1 — 噪声太多

> 模型会读取你给它的所有内容，包括噪声。

- 无关上下文会降低输出质量
- 解决方案：**过滤并限定范围**，只给模型完成_当前_任务所需的内容

<br><br>

---

<br><br>

### 问题 2 — 一次塞得太多

> 一开始就把所有东西全倒进去，不是一种策略。

- 又长又密的 prompt 难以维护，也难以调试
- 解决方案：**渐进式披露**，按需分层提供上下文

<!--
**progressive disclosure** = index
-->

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 智能体
    participant M as 记忆
    participant T as 工具

    U->>A: 任务请求
    A->>M: 检索相关记忆
    M-->>A: 仅返回限定范围的上下文
    A->>T: 如有需要则调用工具
    T-->>A: 定向结果
    A->>U: 响应
```

<br><br>

---

<br><br>

### 问题 3 — 输出不一致

> 同样的 prompt，不同的结果。熟悉吗？

- 不一致通常是**上下文问题**，不是模型问题
- 解决方案：**结构化上下文**，角色 + 约束 + 示例 = 稳定输出

<!--
Due to the nature of neural networks, LLMs are inherently black boxes and uncertain.

Even the human, if we don't give them a clear instruction, they might interpret the same question differently each time.
-->

```mermaid
graph LR
    A['做这个工作'] --> B[不可预测的输出]
    C[角色 + 约束 + 示例] --> D[稳定、可预测的输出]

    style A fill:#c0392b,color:#fff
    style B fill:#e74c3c,color:#fff
    style C fill:#27ae60,color:#fff
    style D fill:#2ecc71,color:#fff
```

<br><br>

---

<br><br>

## 1.4 上下文工程的构建模块

### Role — 模型是谁？

> 没有角色的模型就是一张白纸，而白纸通常只能给出平均水平的答案。

- Role 定义了**人格、专长和行为边界**
- 可以把它理解成你的 agent class 的构造函数

```
You are a senior SRE with 10 years of experience on Kubernetes platforms.
You are precise, concise, and always consider failure modes first.
```

<br><br>

---

<br><br>

### Few-Shot — 直接展示，不要空讲

> 描述你想要的输出很难，展示一个例子就容易得多。

- Few-shot examples = **上下文内训练数据**
- 2–5 个例子，往往比一整段说明更有效

```
Input:  "Cluster CPU usage is at 94% for 10 minutes"
Output: "⚠️ HIGH — Scale node pool or investigate runaway pods immediately"

Input:  "Pod restarted once in the last hour"
Output: "ℹ️ LOW — Monitor for recurrence, no immediate action needed"
```

<br><br>

---

<br><br>

### Memory — 不要重复你自己

```mermaid
graph LR
    A[对话轮次 1] --> M[(记忆存储)]
    B[对话轮次 2] --> M
    C[对话轮次 3] --> M
    M --> D[检索相关记忆]
    D --> E[更丰富、更一致的响应]
```

- **短期记忆**：一次会话内部（也就是上下文窗口本身）
- **长期记忆**：跨会话持久保存（vector DB、key-value store）

<br><br>

---

<br><br>

### Tools & MCP — 智能体的手臂

> 没有工具，模型只能说；有了工具，它才能做。

| 类型 | 示例 | 类比 |
| ---------- | ----------------------------------- | ------------------- |
| Local Tool | 运行脚本、读取文件 | 本地函数调用 |
| MCP Server | 查询远程 API、获取实时数据 | REST endpoint |

```mermaid
graph LR
    A[智能体] -->|工具调用| B[本地：文件 / 脚本]
    A -->|MCP 调用| C[远程：API / 服务]
    B --> D[结果返回到上下文]
    C --> D
```

<br><br>

---

<br><br>

### Vector DB — 可扩展的语义记忆

> 你不可能把所有内容都塞进上下文窗口，所以要把真正重要的检索出来。

```mermaid
graph TD
    A[大型知识库] --> B[Embedding 模型]
    B --> C[(Vector DB)]
    D[用户查询] --> E[查询向量化]
    E --> C
    C -->|Top-K 相关片段| F[上下文窗口]
    F --> G[模型响应]
```

- 存储：文档向量化 → 保存向量
- 检索：查询向量化 → 查找最近向量 → 注入上下文

<br><br>

---

<br><br>

## 1.5 🔬 现场演示 — Infographic Generator

### 它做什么

> 输入一段文本 → 输出一张高信息密度、视觉结构清晰的信息图。

一次输入，一次输出。看似简单，但如果没有上下文工程，其实很难做好。

<br><br>

---

<br><br>

### 底层是怎么工作的

```mermaid
graph TD
    A[用户文本输入] --> B[系统提示：Role]
    B --> C["Persona: 视觉设计师 + 信息架构师"]

    A --> D[Few-Shot 示例]
    D --> E["展示：好布局 vs. 差布局"]

    A --> F[Skills / 结构化指令]
    F --> G["规则：层级、密度、颜色使用"]

    B & E & G --> H[Context Window]
    H --> I[GPT 模型]
    I --> J[信息图输出]

    style H fill:#1a1a2e,color:#fff
    style I fill:#16213e,color:#fff
    style J fill:#27ae60,color:#fff
```

<br><br>

---

<br><br>

### 使用了哪些技术

| Technique | 应用方式 |
| --------------- | ----------------------------------------------------------------- |
| **Role** | 将 persona 定义为具备版式能力的视觉设计师 |
| **Few-Shot** | 提供好的信息层级与差的信息层级示例 |
| **Skills** | 模块化指令：颜色规则、密度规则、结构规则 |
| **Constraints** | 严格限定输出格式，不允许自由散文式回答 |

> **关键洞察**：不是模型变聪明了，而是上下文变好了。

<br><br>

---

<br><br>

## 1.6 🔬 案例分析 — Awesome Copilot

### 它是什么

> 一个经过整理的、可复用的智能体指令、角色和技能定义集合。

你可以把它理解为：**`npm` for prompts**，或者说是面向 agent 行为的标准库。

- 每一项都是一个自包含、可复用的上下文块
- 可组合：可以自由拼装，构建更复杂的智能体
- 社区维护：共享、审查、持续改进

<br><br>

---

<br><br>

### 类库类比

```mermaid
graph LR
    subgraph "传统工程"
        A[函数库] --> B[导入并组合]
        B --> C[应用程序]
    end

    subgraph "智能体工程"
        D[Prompt / Skill 库] --> E[组合进 Context]
        E --> F[Agent]
    end

    style A fill:#2c3e50,color:#fff
    style D fill:#2c3e50,color:#fff
    style C fill:#27ae60,color:#fff
    style F fill:#27ae60,color:#fff
```

<br><br>

---

<br><br>

### 为什么这很重要

| 工程习惯 | 应用到上下文中 |
| --------------------------- | ------------------------------------------ |
| Don't repeat yourself (DRY) | 在不同 agents 间复用 prompt 组件 |
| Code review | 对 prompts 做审查并纳入版本控制 |
| Shared libraries | 维护团队级 prompt library |
| Documentation | 记录每个 skill/role 做什么、为什么这样做 |

> **工程纪律没有变，变化的只是载体。**

<br><br>

---

<br><br>

### 记住三件事

```mermaid
graph LR
    A["1️⃣ Context = 模型看到的一切"] --> D[更好的工程师]
    B["2️⃣ 这些技术并不新<br>只是被重新框定了"] --> D
    C["3️⃣ 复用、组合、版本化<br>你的上下文"] --> D
```

<br><br>

---

<br><br>

### 下一节 — Session 2：智能体工程

> 我们已经学会如何把模型“喂”好。  
> 下一步：如何让它自己“行动”。

```
Session 1: Context Engineering   ✅  — 塑造输入
Session 2: Agent Engineering     →   构建循环
Session 3: Harness Engineering   →   控制系统
```

<br><br>

---

<br><br>

_🔗 资源_

- _[awesome-copilot](https://github.com/github/awesome-copilot) — 可复用的智能体指令集合_
- _[Infographic Generator](https://chat.example.com) — 已运行在 ExampleGPT 上_
