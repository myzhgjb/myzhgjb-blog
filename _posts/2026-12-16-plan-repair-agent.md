---
title: "计划跑到一半失败了怎么办：一个自修复执行器的设计"
date: 2026-12-16
tags:
  - Agent
  - 任务规划
  - 容错
  - Python
categories:
  - agent-control-plane
---

## 导语：失败是常态，不是异常

Agent 执行一个五步计划，第三步因为字段解析逻辑报错——直接崩溃？还是无脑重试三次？这两种都不对。网络抖动重试一次就好，可选的通知失败可以跳过，逻辑错误可能需要换个实现，依赖缺失得重排步骤，只有致命错误才该终止。成熟的执行器会区分错误性质，采取不同修复策略。`plan-repair-agent` 就是这套自修复机制的零依赖实现。

## 参考项目与出处

- **Significant-Gravitas/AutoGPT**（https://github.com/Significant-Gravitas/AutoGPT）——自主 agent 的先驱，任务拆解与循环执行。
- **langchain-ai/langgraph**（https://github.com/langchain-ai/langgraph）——带 checkpoint、重试与状态机的工作流框架。
- **openai/openai-agents-python**（https://github.com/openai/openai-agents-python）——Guardrails 与执行编排。

来源为 Hacker News、CSDN AI Agent 社区、腾讯云开发者社区。我只借鉴错误分类与修复策略分层的思路，代码完全独立重写。

## 核心架构

核心是 `AgentError`，一个带 `kind` 字段的结构化异常，类型有 transient（瞬时）、resource（资源）、logic（逻辑）、dependency（依赖）、fatal（致命）。`RepairPolicy` 维护错误类型到修复动作的映射：瞬时和资源类走重试，逻辑类走替换，依赖类走重规划，致命类直接终止。这个映射可以被覆盖，所以策略是可插拔的。

`PlanRepairAgent.run()` 是主循环，按拓扑顺序取下一个 PENDING 步骤，先检查依赖是否满足，不满足就触发重规划。执行单步时在 `_execute()` 里做重试循环，每次失败记录到 history，命中可重试类型就退避后再来，否则交给 `_repair()` 做兜底修复。

## 关键实现要点

最值得讲的是「重试耗尽」的处理。这不是简单地把步骤标记为失败——要区分这个步骤是不是可选的。可选步骤（比如发通知）失败就跳过，计划继续；关键步骤失败就必须终止整个计划，否则后续步骤会在缺失前提的情况下执行，产生更隐蔽的错误。

```python
if action == RepairAction.RETRY:
    # 走到这里说明重试已耗尽
    action = RepairAction.SKIP if step.optional else RepairAction.ABORT
```

另一个设计是上下文传递。每个步骤成功后的结果写入 `self.context[step.id]`，后续步骤的 action 函数能读到前置结果。这让多步计划形成数据流水线，而不是各自独立的任务。

替换（`REPLACE`）要求步骤自带 `replacement` 备用函数。逻辑错误往往是主实现的问题，换一个更保守的实现通常能救回来。如果没提供备用函数，替换会退化为跳过或重规划，不会让计划卡死。

## 运行效果

demo 构造了五个步骤：抓取（前两次网络抖动、第三次成功）、解析、富化（逻辑错误触发替换）、通知（可选、资源错误后跳过）、收尾。实测输出清楚展示了重试两次→成功后继续、逻辑错误→替换成功、可选通知→两次失败后跳过，最终 aborted=False、总共 8 次尝试、状态分布为 3 成功 + 1 替换 + 1 跳过。

![demo 实跑输出](../../assets/plan-repair-agent/01-demo.png)

17 项单测覆盖了策略映射、不可恢复错误降级、重试成功/耗尽、可选跳过、替换、依赖重规划、致命终止、预算门禁、上下文累积等场景。

![unittest 验证](../../assets/plan-repair-agent/02-tests.png)

## 与参考项目的差距

AutoGPT 有真实的 LLM 规划与工具调用，本项目的重规划是确定性替身，只能插入诊断步骤、后置失败步骤，不会生成全新的计划。langgraph 支持异步、持久化 checkpoint 与人工介入，本项目是同步内存执行。错误类型完全依赖调用方声明，声明错了会导致错误的修复策略——这是显式类型的代价。未来可加 LLM 驱动的计划重写、持久化 checkpoint 与人工审批节点。

## 源码仓库链接

https://github.com/myzhgjb/plan-repair-agent

## 小结

自修复的关键不是「能重试」，而是「知道什么错误该用什么招」。把错误分类显式化、把修复策略映射表驱动化，执行器就从一堆 if-else 变成了可解释、可扩展的状态机。这个实现用 350 行标准库代码把这套机制讲清楚了。
