# 🤖 智能体工程系列 - 总结回顾

## 执行摘要

这个内部系列聚焦于一个非常实际的信息：仅有模型能力，并不能保证交付质量。真正的价值来自对完整智能体系统的工程化设计。

整体递进关系如下：

1. **上下文工程**：控制模型能看到什么。
2. **智能体工程**：设计带工具的可靠执行循环。
3. **护栏工程**：加入约束、评估和维护，让系统长期保持正确。

## 核心要点速览

| 模块 | 核心问题 | 关键结论 |
| --- | --- | --- |
| 上下文工程 | 我们如何喂给模型正确的信息？ | 上下文质量决定输出质量。 |
| 智能体工程 | 我们如何从“回复”走向“执行”？ | Agent = loop(Model + Tools + decisions)。 |
| 护栏工程 | 我们如何安全地规模化运行 agents？ | 可靠性需要 guardrails、eval 和周期性清理。 |

## 系列回顾

### 1) 上下文工程

- Prompt 只是上下文的一部分；上下文还包括 role、memory、tools、examples 和 MCP。
- 大多数质量问题本质上都是上下文问题：噪声、过载、以及不稳定的 framing。
- 实用策略：渐进式披露（只在需要的时候获取需要的信息）。
- 稳定输出来自结构化上下文：role + constraints + examples。

### 2) 智能体工程

- Chatbot 是单轮响应；agent 是执行循环。
- 标准循环模式：Observe -> Reason -> Act -> Observe。
- 工具质量决定智能体质量；好工具应当窄、明确、可组合。
- 当任务很长、很复杂，或需要校验时，多智能体模式更有优势。

### 3) 护栏工程

- Demo 级成功不等于具备生产可用性。
- Harness 由三套持续运行的系统构成：
  - 上下文强化，
  - 架构约束，
  - 垃圾回收。
- 实践中最好用的基线是双重监控：
  - 确定性 linter 负责可执行规则，
  - LLM guard 负责语义/任务漂移。
- 持续清理（文档漂移 + 架构漂移）必须成为计划内工作，而不是紧急工作。

## 对团队的实际收益

- 先构建可复用能力块（instruction/skill/tool），再通过 agents 做编排。
- 把 context 当成一等工程资产，而不是 prompt 之后才补的东西。
- 在执行前先定义验收标准，再用证据对比 expected 与 actual。
- 标准化高频工作流，提升速度、质量和交接一致性。

## 参考资料

### 开源项目

- _[Model Context Protocol](https://modelcontextprotocol.io) - MCP 规范_
- _[Agent Skills](https://agentskills.io/home) - 可移植智能体技能的开放标准_
- _[awesome-copilot](https://github.com/github/awesome-copilot) - 可复用的智能体指令集合_
- _[Discipline Agents in OMO](https://github.com/code-yeongyu/oh-my-openagent) - 面向软件工程任务的多智能体系统_
- _[OpenSpec](https://github.com/Fission-AI/OpenSpec) - 面向智能体的 spec-first 执行契约_
- _[Skill Creator](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) - 面向 skill 质量的迭代式工程工作流_
- _[nano-agent](https://github.com/sanbuphy/nanoAgent) - 智能体循环的精简参考实现_
- _[agency-agents](https://github.com/msitarzewski/agency-agents) - 从前端到 bots 的完整 AI agency 模式_
