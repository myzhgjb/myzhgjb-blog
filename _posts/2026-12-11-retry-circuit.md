---
title: "Agent 调用不稳怎么办：重试、指数退避、熔断与降级回退一次讲清"
date: 2026-12-11
tags:
  - Agent
  - 弹性工程
  - 容错
  - Python
categories:
  - agent-reliability-engineering
---

# Agent 调用不稳怎么办：重试、指数退避、熔断与降级回退一次讲清

Agent 调用外部工具，网络抖动和短时不可用是常态。没有弹性层，Agent 要么一失败就放弃，要么无限重试把依赖打爆。retry-circuit 把「重试 + 退避 + 熔断 + 降级」四件套做成一个独立组件：对瞬时故障做指数退避重试，对永久故障立即失败，对持续失败熔断以快速失败避免雪崩，主工具挂了还能走备用工具回退。纯标准库实现，时间源可注入，测试完全确定性、零真实等待。

## 参考项目与出处

参考 **langchain-ai/langgraph**（https://github.com/langchain-ai/langgraph），LangChain 团队出品的图状态机 Agent 编排框架，主打 durable execution、checkpoint 持久化和失败恢复。我从它身上汲取的核心理念是——**Agent 的执行必须能容忍失败并从中恢复**，而不是假设每一步都成功。出处：GitHub Trending、AI Agent 编排框架的工程讨论。本项目完全重写为一个零依赖的弹性执行单点组件，不复用其任何代码。

## 核心架构

```
调用 → 熔断检查(OPEN则快速失败) → 循环尝试
         ├ 成功 → on_success → 返回
         ├ 永久故障 → 立即失败
         └ 瞬时故障 → 退避 → on_failure → 可能触发熔断
```

**故障分类**是第一原则：`TransientError` 可重试，`PermanentError` 不可重试，其他异常按永久处理。对确定性错误做重试毫无意义，只会浪费时间和额度。

**RetryPolicy** 实现指数退避，第 N 次失败后等待 `base_delay × multiplier^(N-1)`，并用 `max_delay` 封顶。还加了 `Jitter` 抖动（none/full/equal 三种模式），避免多个 Agent 同时失败后在同一时刻重试造成惊群效应。抖动用固定 seed 的伪随机，保证可复现。

**CircuitBreaker** 是三态状态机：CLOSED → OPEN → HALF_OPEN → CLOSED。连续失败达阈值就打开熔断，之后所有调用直接快速失败；冷却期过后进入半开，放一次试探调用，成功则闭合、失败则重新打开。

## 关键实现要点

整个组件能确定性测试，靠的是把时间和睡眠都做成可注入参数：

```python
def __init__(self, retry=None, breaker=None,
             clock=time.monotonic, sleeper=time.sleep):
    self._clock = clock
    self._sleep = sleeper
```

测试里传入假时钟和假睡眠，推进时间只改一个变量，累积退避只往列表里 append。于是「冷却后半开恢复」这种跨时间的场景，测试里不用真的 sleep 一秒，0.001 秒就跑完。这是弹性组件可测试性的关键——**不要把时间硬编码进逻辑**。

`FallbackChain` 补上降级维度：主工具失败后依次尝试备用工具，全失败才返回失败。它和熔断是互补的——熔断防止雪崩，回退保证可用性。`collect_stats()` 从调用记录聚合出成功率、重试次数、累计退避时长，给出一眼可懂的报表。

## 运行效果

7 组场景演示，用假时钟推进，不真实等待：

```
--- 场景 1: 瞬时故障重试后成功 ---
[SUCCESS ] flaky_tool     尝试=3 退避=0.030s 第 3 次成功
   实际退避序列: [0.01, 0.02]
--- 场景 2: 永久故障不重试 ---
[FAILURE ] bad_input      尝试=1 退避=0.000s 永久故障: 参数非法, 不重试
--- 场景 3: 持续失败触发熔断 ---
[FAILURE ] broken_tool    尝试=3 退避=0.030s 瞬时故障: 服务不可用
[REJECTED] broken_tool    尝试=0 退避=0.000s 熔断器打开, 快速失败
--- 场景 7: 降级回退链 ---
  [SUCCESS ] backup   回退链于 primary -> backup 成功
--- 聚合统计 ---
  调用 7 次: 成功 2 / 失败 2 / 熔断拒绝 3, 重试 4 次, 成功率 29%
```

![demo 运行输出](../../assets/retry-circuit/01-demo-output.png)

单元测试 32 项全部通过，覆盖退避计算、抖动范围、熔断三态转换、回退链、统计聚合。

![测试结果](../../assets/retry-circuit/02-test-result.png)

## 与参考项目的差距

LangGraph 是完整的图状态机编排框架，支持 checkpoint 持久化、人在环、子图和流式执行。本项目刻意做减法：只做弹性执行这一点，不管编排和状态；熔断计数在内存，进程重启即丢失，无分布式共享；退避是纯指数未加生产级随机抖动（虽然提供了可选 Jitter）。适合做 Agent 工具调用的弹性教学样例或轻量中间件。

## 源码仓库链接

https://github.com/myzhgjb/retry-circuit

## 小结

弹性工程的四件套——重试、退避、熔断、回退——每一件都在回答同一个问题：依赖不可靠时，系统如何优雅地继续工作。把它们做成 300 行可注入、可确定性测试的组件，Agent 的稳定性就有了底座。

**许可证**：MIT License.
