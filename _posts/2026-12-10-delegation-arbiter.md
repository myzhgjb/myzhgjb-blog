---
title: "多个 Agent 给出不同答案听谁的？写了个确定性仲裁器"
date: 2026-12-10
tags:
  - Agent
  - 多智能体
  - 仲裁
  - Python
categories:
  - agent-orchestration
---

# 多个 Agent 给出不同答案听谁的？写了个确定性仲裁器

多 Agent 协作有个绕不开的问题：几个 worker 各自给出结果，怎么收敛成一个？今天这个项目把「能力匹配 → 分派 → 评审 → 仲裁」做成独立层，支持加权、共识、成本优先三种策略，全部确定性可测。

## 参考项目与出处

参考 **TauricResearch/TradingAgents**（https://github.com/TauricResearch/TradingAgents）的多角色 Agent 分工与辩论决策，以及 **EverMind-AI/Raven**（https://github.com/EverMind-AI/Raven）的 Host Agent 协调子 Agent。两者都依赖真实 LLM，我只抽离决策层：Worker 用可调用对象注入，评审用打分函数注入。

## 核心架构

**Worker 模型**：name / skills / reliability / cost 四个字段。reliability 是可靠性权重，参与最终得分计算。

**match_worker**：按能力标签筛候选，best 策略取可靠性最高，cheap 取成本最低。分派时 replicas>1 选多个 worker 并行求解。

**execute 评审**：worker_fn 产出结果，review_fn 打分（0~1），最终 score = 评审分 × 可靠性。≥0.6 accept，≥0.3 escalate，否则 reject。

**arbitrate 仲裁**：weighted 取加权分最高；consensus 取 accept 结果中票数最多者，平票按分数；cost_first 同等 accept 下优先低成本。

**dispatch_batch 批处理**：批量仲裁多个 (任务, 技能) 对，RetryPolicy 控制失败重试次数与触发条件，输出 BatchReport 成功率。

## 关键实现要点

```python
if strategy == "weighted":
    winner = max(acceptable, key=lambda a: (a.score, -self.workers[a.worker].cost, a.worker))
elif strategy == "cost_first":
    winner = min(acceptable, key=lambda a: (self.workers[a.worker].cost, -a.score, a.worker))
else:  # consensus
    tally = {}
    for a in acceptable:
        tally.setdefault(a.result, []).append(a)
    best_group = max(tally.values(), key=lambda g: (len(g), max(x.score for x in g)))
    winner = max(best_group, key=lambda a: (a.score, a.worker))
    result.consensus = len(best_group) / len(acceptable)
```

consensus 策略的实现有个细节：先按「相同结果字符串」分组，取票数最多的组，组内再按分数选代表。这样避免了一个高分孤立答案压过三个低分一致答案——共识策略的核心就是「一致比尖锐更重要」。同时所有 max/min 都带 name 作为最后 tie-breaker，杜绝字典序不确定。

## 运行效果

实测 34 项单元测试全部通过。`--demo` 里四个 worker（analyst/coder/reviewer/writer）对同一任务给出结果：weighted 和 cost_first 都选 reviewer（score 0.75），consensus 选 reviewer 但共识度只有 0.33（三个答案都不同），无可用 worker 时返回空 winner 并记录日志。批处理与重试策略也有独立测试覆盖。

![单元测试截图](assets/delegation-arbiter/01-tests.png)

![运行演示截图](assets/delegation-arbiter/02-demo.png)

上面两张图是本地真实运行截图：第一张是 unittest 输出，第二张是 `--demo` 演示输出。

## 与参考项目的差距

TradingAgents 有真实的多角色辩论、市场数据接入与 LLM 推理；Raven 有真实子 Agent 进程与持久记忆。本项目 Worker 是本地函数、评审是启发式打分，无 LLM、无异步、无真实辩论，仲裁规则固定不可学习。

## 源码仓库

https://github.com/myzhgjb/delegation-arbiter

## 小结

这个项目把 Agent 能力的一个切面做成独立、可验证的模块。纯 Python 标准库、零第三方依赖、Windows 上 PATH 里的 Python 3.13 直接可跑。如果你在搭自己的 Agent 系统，希望这层实现能帮你把「看起来很神秘」的部分拆清楚。

---

MIT License © 2026 myzhgjb
