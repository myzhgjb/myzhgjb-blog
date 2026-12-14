---
title: "别让 Agent 烧穿预算：预防性熔断与多维成本归因"
date: 2026-12-14
tags:
  - Agent
  - 成本治理
  - 可观测性
  - Python
categories:
  - agent-governance
---

## 导语：无限自主在生产里没有意义

Hacker News 上有人分享自托管 Agent 系统 Cubebot，里面一句话很实在："unlimited autonomy is useless in production"——无限自主在生产环境没有意义。原因之一是成本：一个 Agent 陷入循环反复调用大模型，几小时就能烧掉几百块。

`spend-budget-governor` 是一个多 Agent 预算治理器：给每个 Agent 分配预算，记录每笔成本，调用前做预防性熔断（超额直接拒绝），并提供按 Agent / 模型 / 类型的成本归因报告，帮你定位成本黑洞。

## 参考项目与出处

灵感来自 Hacker News 的 [Show HN: Cubebot – self-hosted AI agents with their own memory and computer](https://news.ycombinator.com/item?id=50704614)（github.com/vicotrbb）。它给每个 agent 独立的身份、per-agent 的 spend 追踪、精细授权和审计日志。我用 Python 标准库重写，聚焦"预算治理 + 成本归因"这一个能力。

## 核心架构

代码在 `src/spend_governor.py`（308 行），四块：

1. **AgentBudget**：单 Agent 账户——上限、已花、告警比例、激活态。`status()` 返回 `ok / near_limit / blocked`。
2. **SpendGovernor**：预算分配、预防性熔断 `charge()`、暂停/恢复、调整预算、告警、事件过滤、可支撑调用次数估算。
3. **CostEvent**：成本事件（agent/model/kind/金额/时间），支撑 `by_agent / by_model / by_kind / top_spenders` 多维归因。
4. **report()**：输出预算使用率表格 + 多维归因的可读报告。

## 关键实现要点

第一个取舍：**熔断是预防性的**。在调用前用 `would_exceed()` 预估，超额直接拒绝，而不是花完再拦——后者成本已经失控了：

```python
def would_exceed(self, agent, amount_yuan):
    b = self.budgets.get(agent)
    if b is None or not b.active:
        return True
    return to_milli(amount_yuan) > b.remaining()
```

第二个坑：浮点计账会累积误差，`0.1 + 0.2 ≠ 0.3`。所有金额用"毫"整数存储（1 元 = 1000 毫），加减全程整数：

```python
MILLI = 1000
def to_milli(yuan): return int(round(yuan * MILLI))
def to_yuan(milli): return round(milli / MILLI, 3)
```

`charge()` 在超预算时返回 `blocked` 且不产生成本事件——被拒绝的调用不该污染归因数据。`pause()/resume()` 支持临时冻结某个 Agent；`adjust_budget()` 调整上限时不允许低于已花费；`affordable_calls()` 按平均单次成本估算还能调用多少次，便于动态决策。`report()` 把使用率、按模型、按类型、成本 Top 一次输出。

## 运行效果

20 项单元测试全过，`--demo` 真实输出：

```text
[1] 正常计费
  researcher  0.30元 -> True [ok] 计费成功
  researcher  0.40元 -> True [near_limit] 计费成功
[2] 预防性熔断：researcher 只剩 0.30 元，尝试花 0.50 元
  False [blocked] 预算熔断：researcher 剩余 0.3 元，本次需 0.5 元
[3] 未分配预算的 Agent
  False [blocked] Agent 'stranger' 未分配预算
[5] 预算告警
  researcher 使用率 70%，接近预算上限
[6] 剩余额度可支撑调用次数（按每次 0.1 元）
  researcher 还能调用 3 次 / coder 还能调用 13 次
[8] 成本归因报告（节选）
  总支出：1.5 元 / 事件数：5
  按模型：gpt-4o=0.7元  deepseek-v4-pro=0.5元
  按类型：llm=1.3元  tool=0.2元
```

![单元测试结果](../assets/spend-budget-governor/01-tests.png)

![运行演示](../assets/spend-budget-governor/02-demo.png)

## 与参考项目的差距

Cubebot 是生产级 Rust 系统，有真实的多模型路由、加密密钥库、per-agent 授权和完整审计。本项目是进程内最小实现：金额由调用方手工上报（不接真实 LLM 计费 API），无持久化和并发控制，熔断是单线程同步的。定位为"预算治理机制"的可运行教学样本。

## 源码仓库链接

https://github.com/myzhgjb/spend-budget-governor

## 小结

成本治理的核心是"事前拦截 + 事后归因"。把熔断放在调用前、用整数避免浮点误差、按 Agent/模型/类型多维归因，就能用很轻的代码把成本失控风险压住。这也是 Agent 走向生产绕不开的一课——能跑起来只是第一步，跑得起、跑得久才算数。

**许可**：MIT License。
