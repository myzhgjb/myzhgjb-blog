---
title: "别让 Agent 悄悄烧光预算：一个 token 费用账本与成本预测器"
date: 2026-12-11
tags:
  - Agent
  - 成本控制
  - 可观测性
  - Python
categories:
  - agent-reliability-engineering
---

# 别让 Agent 悄悄烧光预算：一个 token 费用账本与成本预测器

多 Agent 系统跑起来后，有个被低估的问题：成本失控。某个 agent 陷入循环反复调用模型，一轮任务就能烧掉远超预期的费用，等账单出来才追悔莫及。cost-ledger 聚焦「预算护栏 + 用量记账 + 成本预测」：按调用记录每个 agent 的 token 和费用，在记账时用三重预算规则决定是否放行，用历史速率预测是否会超支，并生成按 agent、按模型分摊的对账报表。纯标准库实现，零依赖。

## 参考项目与出处

参考 **langfuse/langfuse**（https://github.com/langfuse/langfuse），开源 LLM 可观测平台，提供 trace 可视化、cost tracking、prompt 版本管理和数据集评测。我从它身上汲取的是「按模型计价、按调用记账、可核对报表」这套成本可观测的理念。出处：GitHub Trending 与 AI 工程社区的 LLM 可观测性讨论（LangFuse / LangSmith / Helicone 一类工具）。本项目完全重写为一个零依赖的本地账本，不接入任何服务，也不复用其代码。

## 核心架构

核心是 `Ledger.charge()` 一次记账的五步：

```
调用请求 → 按规则计价 → 三重预算校验 → 放行则记事件 / 拒绝则返回理由 → 聚合报表
```

**PriceBook** 管理计价规则，每条规则声明某模型每 1K token 的输入、输出单价。计价与账本解耦，换模型定价不影响账本逻辑。

**BudgetGuard** 是三重护栏：单次调用上限、总预算上限、软阈值告警。返回值是三态：OK / WARN / OVER。WARN 放行但提示接近阈值，OVER 直接拒绝。有个关键取舍——**被拒绝的调用不写进账本**，账本只反映真实发生的开销，否则预测和分摊都会被污染。

**CostAnalyzer** 在账本之上做三件事：`forecast()` 用历史均次费用预测 N 次调用后是否超支、`verify_integrity()` 对账（序号连续、分摊求和一致）、`check_alerts()` 产生去重告警。这里对账逻辑很重要：按 agent 分摊之和、按模型分摊之和，都必须和总额对得上，否则说明记账逻辑有 bug。

## 关键实现要点

分层预算 `TieredBudget` 解决一个实际问题：即便总预算够，也不能让单个 agent 吃光所有额度。给每个 agent 角色分配独立额度，超出就拒绝：

```python
def try_charge(self, amount):
    if amount > self.allowance - self.spent:
        return False, f"{self.agent} 分层额度不足"
    self.spent += amount
    return True, "分层额度通过"
```

`RateLimit` 则补上频率维度——单位时间窗口内的调用次数上限。成本失控往往同时表现为「花得多」和「调得频」，两个维度都要卡。

预测函数有个细节：没有任何历史调用时均次费用为 0，此时不该预测「会超支」，也不该算出「还能调用 9999 次」这种荒谬值。代码里对空账本做了特判，calls_left 单独处理。

## 运行效果

演示里 6 次调用，涵盖正常记账、软阈值告警、超预算拒绝、非法 token：

```
[OK] planner     deepseek-flash  预算充足
       记账 +0.0039 元 (task=拆解任务)
[OK] researcher  deepseek-v4-pro 已达到预算 80% 软阈值
       记账 +0.0704 元 (task=检索资料)
[BLOCK] summarizer  deepseek-flash  预计累计 1.1595 超过总预算 1.0
[BLOCK] planner     deepseek-flash  token 数不能为负
--- 成本预测与对账 ---
  预测: 已花 0.2142 / 预算 1.00, 均次 0.0535, 预计 10 次后共 0.7495 (预算内), 还可调用 14 次
  对账: 通过
  花费最高 Agent: reviewer
```

![demo 运行输出](../../assets/cost-ledger/01-demo-output.png)

单元测试 42 项全部通过，覆盖计价、护栏三态、分摊、对账、预测、分层预算、频率限制。

![测试结果](../../assets/cost-ledger/02-test-result.png)

## 与参考项目的差距

LangFuse 是完整可观测平台，有服务端、Web UI、分布式 trace 采集和数据集评测。本项目刻意做减法：纯本地内存账本、计价规则静态配置、无 trace 关联（只记费用不记调用链和延迟分布）。适合做 Agent 成本控制的教学样例或轻量预算中间件，生产环境的可观测需求仍应使用专业平台。

## 源码仓库链接

https://github.com/myzhgjb/cost-ledger

## 小结

成本可观测不是「锦上添花」，而是 Agent 能不能上生产的前提。把计价、护栏、预测、对账做成一个 314 行的独立账本，至少能让「这个任务花了多少钱」这个问题随时有确定答案。

**许可证**：MIT License.
