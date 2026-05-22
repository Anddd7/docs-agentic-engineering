# 🤖 智能体工程系列分享 - 大纲

> **核心观点**：智能体不会取代人，但会重塑每一个现有工具。

---

## 🚫 这门课不包含什么

- ❌ 手把手教程
- ❌ 浅层技术综述
- ❌ 训练模型 / 成为下一个 OpenAI

## ✅ 这门课包含什么

三个模块，带你从**理解**走到**实践**，真正把 Agent 技术用进真实工作中：

| 模块 | 核心问题 | 关键词 |
| --- | --- | --- |
| 🧠 上下文工程 | 我们如何给 AI 恰到好处的信息？ | Prompt, Memory, MCP |
| ⚙️ 智能体工程 | 我们如何让 AI 自主完成复杂任务？ | Loop, Tool-use, ReAct |
| 🏗️ 护栏工程 | 我们如何安全、可靠地把 Agents 带到生产中？ | Guardrails, Eval, Obs |

---

## 🧠 模块 1：上下文工程

> **一句话总结**：Agent 工程的核心，本质上都是 Context。

### 1.1 “编程”死了吗？一种新的编程范式

- Prompt（自然语言）正在成为最新的一层高级编程语言
- Python / Java 正越来越像抽象栈里的“新二进制”
- 但**软件工程并没有消失**：模型会商品化，长期优势来自**上下文工程与工具体系**

### 1.2 上下文就是一切

通过经典编程概念的映射，理解上下文工程的核心组成：

| 传统编程 | 智能体等价物 | 作用 |
| --- | --- | --- |
| Function | Command | 定义单一行为 |
| Package / Module | Agent | 封装能力边界 |
| Local Interface | Tools | 调用本地能力 |
| Remote Interface | MCP | 调用外部服务 |
| Cache | Memory | 减少重复上下文 |
| Database | Vector DB | 语义化信息检索 |

### 1.3 上下文工程要解决的核心问题

- ⚡ **噪声控制** - 过滤无关上下文，保护输出质量
- 📦 **渐进式披露** - 避免一开始把所有东西全塞进去
- 🎯 **稳定性** - 结构化上下文（角色 + 约束 + 示例）能提升一致性

### 1.4 🔬 实践案例：[`awesome-copilot`](https://github.com/github/awesome-copilot)

---

## ⚙️ 模块 2：智能体工程

> **一句话总结**：Agent = 能感知上下文、使用工具、并在控制循环中自主决策的 LLM。

### 2.1 从 ChatBot 到 Agent

```
ChatBot = LLM + Context

Agent   = loop(
            LLM + Context + Tool-use
          )
```

- ChatBot 是**单轮问答**
- Agent 是**持续推理 + 自主行动**的循环

### 2.2 Agent 是如何工作的？ReAct 模式

```
Observe → Reason → Act → Observe → ...
                              ↓
                     （当目标达成时退出循环）
```

- **Observe**：感知当前上下文和环境状态
- **Reason**：基于上下文推断下一步动作
- **Act**：调用工具 / 产生输出 / 决定是否继续

工具能力和循环质量依赖于清晰的接口：

- 一个工具，只做一件事
- 输入/输出小而明确
- 输出可组合，便于下游 agent/tool 复用

### 2.3 🔬 实践案例：[`nano-agent`](https://github.com/sanbuphy/nanoAgent)

---

## 🏗️ 模块 3：护栏工程

> **一句话总结**：能跑一次只是 demo；能稳定运行才是工程。Harness 就是让这件事成立的那一层。

### 3.1 为什么护栏工程重要

- 从 Demo 到 Production 的核心差距：可靠性、边界控制、可恢复性
- 日常工作的实际目标：让 Agents 以**安全、稳定、可审计**的方式支持真实任务

### 3.2 工作基线与可靠上下文（必要条件）

- Harness 是一个持续运行的系统，由三部分构成：
- 上下文工程：让智能体始终在解决正确的问题
- 架构约束：让智能体以正确的方式工作
- 垃圾回收：防止长期漂移和熵增

### 3.3 Guardrails + Eval + Observability：让过程可测量、可控制

- 架构约束最适合用**双重监控**实现：
- 可强制执行规则交给确定性 linter
- 语义/任务级漂移交给 LLM guard agent
- 组合后的基线：确定性违规 + 非确定性漂移覆盖

- 垃圾回收必须产品化为周期性工作：
- 定期检查文档与实现的一致性
- 定期清理架构违规
- 把清理变成计划内流程，而不是紧急维护

### 3.4 🔬 案例：[`OpenSpec`](https://github.com/Fission-AI/OpenSpec)

- OpenSpec 把 specification 变成执行前置条件
- 先定义验收标准和边界，再用证据对比 expected 与 actual

### 3.5 🔬 案例：[`skill-creator`](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md)

- 像构建软件一样构建 skills/agents：先定义验收标准，再测试、再迭代
- 用生成 + 审查循环，以及可比较证据，控制 prompt 漂移

---

## 🗺️ 学习路径总览

```
上下文工程
      ↓
  理解“喂给 AI 的信息”如何决定输出质量
      ↓
智能体工程
      ↓
  理解 AI 如何在循环中自主完成任务
      ↓
护栏工程
      ↓
  理解如何在实践中工程化、测试并约束 Agents
```

---

_🎯 目标：课程结束时，你不仅会“使用” Agents，还能判断何时该用、怎样用好、以及如何安全地使用。_
