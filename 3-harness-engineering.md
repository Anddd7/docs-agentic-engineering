# 🤖 智能体工程 Session 3 - 护栏工程

**“强大的模型不等于可靠的系统。Harness 是让日常交付稳定下来的工程层。”**

<br><br>

---

<br><br>

## 3.1 心智模型：马、马具、骑手

- **Model = 🐎**：强大而迅速，但它自己并不知道该往哪里跑。
- **Harness = 🏇**：约束、反馈循环、文档、工具编排与生命周期管理。
- **Engineer = 🧑‍💻**：不再只是直接写代码的人，而是设计环境、让 agents 能可靠写代码的人。

```mermaid
graph LR
    M[Model = 🐎] --> H[Harness = 🏇]
    H --> E[Engineer = 🧑‍💻]
    E --> R[可靠的日常交付]

    style M fill:#2c3e50,color:#fff
    style H fill:#2980b9,color:#fff
    style E fill:#16a085,color:#fff
    style R fill:#27ae60,color:#fff
```

<br><br>

---

<br><br>

## 3.2 Harness 的三个核心部分

| 类别 | 目标 | 关键动作 |
| ------------------------------- | ---------------------------------------- | ----------------------------------------------------------------------------- |
| **A. 上下文工程** | 让 agent 解决正确的问题 | 持续强化仓库知识 + 提供动态上下文访问 |
| **B. 架构约束** | 让 agent 以正确方式工作 | 确定性 linter + LLM agent 双重监控 |
| **C. 垃圾回收** | 防止系统长期退化 | 周期性清理文档不一致和架构违规 |

> Harness 不是一个单独设置项，而是一套持续运行的工程系统。

```mermaid
graph TD
    A[Harness Engineering] --> B[Context Engineering]
    A --> C[Architecture Constraints]
    A --> D[Garbage Collection]

    B --> B1[知识库强化]
    B --> B2[动态上下文访问]

    C --> C1[确定性 Linter]
    C --> C2[LLM Agent Monitoring]

    D --> D1[文档一致性清理]
    D --> D2[架构违规清理]

    style A fill:#1a1a2e,color:#fff
    style B fill:#2980b9,color:#fff
    style C fill:#16a085,color:#fff
    style D fill:#d35400,color:#fff
```

<br><br>

---

<br><br>

## 3.3 让 Agents 正确工作

_核心问题：如果工作环境错了，输出就不可能长期保持正确。_

### A. 上下文工程的实践原则

- **设计良好的上下文**：提前结构化任务边界、服务事实、历史决策和风险约束。
- **职责分离**：把策略、执行、校验拆开，而不是把一切塞进一个 prompt。
- **渐进式披露**：通过 prompt -> skill -> agent -> memory 分层提供能力和上下文。
- **专用 CLI**：给 agents 稳定的终端接口，而不是噪声很大的原始 API。

```mermaid
graph LR
    P[prompt<br>最小任务意图] --- S[skill<br>可复用步骤]
    S --- A[agent<br>编排与决策]
    A --- M[memory<br>长期状态]

    style P fill:#2c3e50,color:#fff
    style S fill:#2980b9,color:#fff
    style A fill:#16a085,color:#fff
    style M fill:#d35400,color:#fff
```

<br><br>

---

<br><br>

### Demo: OpenSpec

> OpenSpec 把任务 specification 变成执行前置条件，而不是事后补充。

- 在允许执行前，先定义验收标准和边界。
- 让 expected 与 actual 能直接比较。
- 把 review 从主观判断，转成基于证据的差异分析。

**[Goto: OpenSpec](https://github.com/Fission-AI/OpenSpec)**

<br><br>

---

<br><br>

## 3.4 构建能持续正确运行的 Agents

_核心问题：问题不在于某一次结果看起来对不对，而在于系统能否长期保持正确。_

### B. 架构约束：双重监控

- **确定性 linter**：作为基线，强制执行格式、依赖和架构规则。
- **LLM 守卫 agent**：捕获超出确定性检查范围的语义和任务级漂移。
- 组合价值：一个抓确定性违规，一个抓非确定性漂移。

```mermaid
graph LR
    X[Agent Output] --> L[确定性 Linter]
    X --> G[LLM 守卫 Agent]
    L --> V{通过？}
    G --> V
    V -->|是| O[合并并发布]
    V -->|否| F[修复并重试]

    style L fill:#2c3e50,color:#fff
    style G fill:#8e44ad,color:#fff
    style O fill:#27ae60,color:#fff
    style F fill:#e67e22,color:#fff
```

<br><br>

---

<br><br>

### C. 垃圾回收：把熵重新压下去

- 定期扫描文档与实现之间的不匹配。
- 定期扫描架构约束的绕过情况。
- 把清理产品化成周期性流程，而不是等到出事后救火。

```mermaid
graph LR
    A[系统运行] --> B[漂移累积]
    B --> C[文档不一致 / 架构违规]
    C --> D[GC 清理批次]
    D --> E[一致性恢复]
    E --> A

    style D fill:#d35400,color:#fff
    style E fill:#27ae60,color:#fff
```

<br><br>

---

<br><br>

### Demo: Skill Creator

> 像构建软件一样构建 agents 和 skills：先定义验收标准，再跑测试，再持续迭代。

- 在开始迭代前定义成功标准和失败模式。
- 使用生成与审查的双智能体模式。
- 跨迭代保留可比较证据，以控制 prompt 漂移。

**[Goto: Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)**

<br><br>

---

<br><br>

## x. 个人观点

我相信，未来互联网的主导交互模式将是 agent-to-agent。

- 人们主要与自己的本地 agent 交互。
- 本地 agent 再与其他 agents 交换信息和资源。
- 个人杠杆会越来越多地来自自己构建的 agentic framework 和 agents。

从现在开始搭建自己的 agent 系统，不只是效率选择。它也是你在未来 agent 网络中建立可见度与人格化存在的方式。

```mermaid
graph LR
    subgraph "互联网"

        subgraph "Agent 网络"
            LA[个人 Agent 🤖]
            LA --- A1[外部 Agent A 🤖]
            LA --- A2[外部 Agent B 🤖]
            LA --- A3[外部 Agent C 🤖]
        end

        M[资源 🌐] --> LA
        A1 --> M
        A2 --> M
        A3 --> M

    end

    H[人类 👨] --> LA

    style H fill:#2c3e50,color:#fff
    style LA fill:#2980b9,color:#fff
    style M fill:#27ae60,color:#fff
```

<!--
agentic-copilot: rebuild myself as an agentic system

- prompts, skills, agents of me
- cli and scripts for agents
- rebuild workflows
-->

<br><br>

---

<br><br>

> ### x.x. AI 会吞掉一切吗？
>
> - 我们花了很多年学习知识、构建系统，而 AI 现在可能几天内就能把它们重构一遍。
> - DevOps、SDLC 以及很多最佳实践，本来都是为了提升协作效率。如果 AI 去掉了大量交接步骤，并能把想法直接变成产品，我们就必须重新追问：UI、BA、frontend、backend 这些角色边界，是否还会保持不变。
> - 当 AI 把速度和效率推向极致时，我们需要停下来提醒自己：速度不是目标，效率不是目标，价值才是目标。
>
> 🤣 好消息是：未来几年里，集群和物理机器的运维与维修，仍然不太可能被完全替代。

<br><br>

---

<br><br>

_资源_

- _[OpenSpec](https://github.com/Fission-AI/OpenSpec) - 面向 agents 的 spec-first 执行契约_
- _[Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) - 面向 skill 质量的迭代式工程工作流_
