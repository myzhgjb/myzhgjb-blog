---
title: "多 Agent 怎么协作？一块共享黑板 + 触发式调度就够了"
date: 2026-12-11
tags:
  - Agent
  - 多智能体
  - 协作模式
  - Python
categories:
  - agent-reliability-engineering
---

# 多 Agent 怎么协作？一块共享黑板 + 触发式调度就够了

多 Agent 系统的核心难题是协作结构：Agent 之间如何传递中间结果，如何决定谁下一步行动，如何避免各干各的。blackboard-agents 实现一个经典的「共享黑板」（Blackboard）模式：所有 Agent 读写同一块结构化黑板，每个 Agent 声明自己被哪些条目类型触发，调度器按触发条件选择可运行的 Agent，直到流水线完成。再加上 TTL 过期、冲突检测和优先级调度，构成一个完整的多 Agent 协作骨架。纯标准库实现，零依赖。

## 参考项目与出处

参考 **microsoft/autogen**（https://github.com/microsoft/autogen，现 AG2）与 **geekan/MetaGPT**（https://github.com/geekan/MetaGPT）。AutoGen 提供多智能体可编程对话拓扑，MetaGPT 用 SOP 驱动「软件公司」角色协作（产品经理、架构师、工程师）。我从它们身上汲取的是「专职角色 + 结构化协作」这个理念。出处：GitHub Trending 上的多 Agent 框架讨论、AI Agent 设计模式综述（CSDN、腾讯云开发者社区）。本项目完全重写为零依赖的黑板模式最小引擎，不复用任何代码。

## 核心架构

```
       任务(TASK goal) → 黑板
              │
   ┌──────────┼──────────┬──────────┬──────────┐
planner   researcher  writer   reviewer  finalizer
   │ PLAN     │ FACT     │ DRAFT   │ REVIEW   │ RESULT
   └──────────┴──────────┴──────────┴──────────┘
              ▲ 调度器按触发条件选下一个可运行 Agent
```

**Blackboard** 按 `(kind, key)` 索引，支持版本化写入（同 key 多次写版本号递增）、订阅通知、谓词查询和跨黑板合并。条目有六种类型：TASK / FACT / PLAN / DRAFT / REVIEW / RESULT。

**Agent** 用 `triggers: Set[EntryKind]` 声明触发条件——黑板上有对应类型的条目才运行。这是触发式而非轮询，避免 Agent 无脑空转。调度器还维护一个 `produced` 集合，让本轮刚产生的条目类型立即触发下游，于是一条流水线能在一轮内级联跑完。

## 关键实现要点

写调度循环时踩过一个真实的坑：一开始没往黑板写种子条目，结果第一轮所有 Agent 的触发条件都不满足，协作直接结束，产出为空。修复方式是在 `run()` 开始时把任务作为 TASK 条目写进黑板，作为整个流水线的触发器。这提醒我——**触发式系统必须有明确的初始触发器**，否则设计得再精巧也跑不起来。

```python
seed = self.board.write(EntryKind.TASK, "goal", task, "system")
```

`EntryStore` 用列表而非字典存储条目，这是为了支持冲突检测：同一个 key 可以被不同 agent 写成不同的值，`conflicts()` 找出「同 key、不同作者、不同值」的组合。`ConflictResolver` 按 latest / first / reject 三种策略裁决，把结果写回黑板。

`PriorityScheduler` 让 Agent 带 priority 字段，调度前按优先级降序排序，处理「多个 Agent 同时可运行、但有先后关系」的场景。`TraceRecorder` 记录每个 Agent 的 start / write / skip 事件，便于回放调试。

## 运行效果

5 个专职 Agent 一次完整协作：

```
[seed] [task] goal='多智能体协作实践' (by system v1)
[Round 1] planner (规划者) 执行:
    → [plan] outline="围绕'多智能体协作实践'写三段: 背景/方法/结论"
[Round 1] researcher (研究员) 执行:
    → [fact] evidence='参考了 smolagents 与 LangGraph 的设计'
[Round 1] writer (写作者) 执行:
    → [draft] article='《多智能体协作实践》初稿已完成'
[Round 1] reviewer (评审员) 执行:
    → [review] notes='建议补充运行截图与数据来源'
[Round 1] finalizer (定稿员) 执行:
    → [result] final='《多智能体协作实践》已定稿并采纳评审意见'
最终结果: 《多智能体协作实践》已定稿并采纳评审意见
黑板写入总次数: 6
```

![demo 运行输出](../../assets/blackboard-agents/01-demo-output.png)

单元测试 38 项全部通过，覆盖版本化、TTL 过期、冲突检测与裁决、优先级排序、追踪统计。

![测试结果](../../assets/blackboard-agents/02-test-result.png)

## 与参考项目的差距

AutoGen 支持多智能体对话、群聊、代码执行、分布式运行时与 MCP 集成；MetaGPT 提供完整 SOP 和角色标准化。本项目刻意做减法：Agent 的 capability 是确定性函数不接 LLM，专注协作结构本身；调度器串行执行无并发竞争；黑板在内存无持久化。适合做多 Agent 协作模式的教学样例或确定性流水线骨架。

## 源码仓库链接

https://github.com/myzhgjb/blackboard-agents

## 小结

多 Agent 协作不一定要复杂的对话协议。一块共享黑板 + 触发式调度，就能让专职 Agent 各司其职、按条件接力。把协作结构本身和 LLM 能力解耦，反而更容易理解、调试和验证。

**许可证**：MIT License.
