---
title: "Agent 花钱没个数？用 EWMA 在账单爆炸前踩刹车"
date: 2026-12-19
tags:
  - Agent
  - 成本优化
  - 可观测性
  - Python
categories:
  - agent-evalops
---

## 导语：单步便宜，跑完一轮账单吓一跳

Agent 的 ReAct 循环会反复调用工具：搜索、摘要、代码执行。单看每一步都几厘钱，但循环二十轮、每轮调一次高价工具，成本就悄悄叠上去了。等问题暴露，钱已经花了。

`tool-budget-forecaster` 的思路是：记录每次调用的 token 用量和单价，用指数加权移动平均（EWMA）根据近期单步成本预测"跑满剩余步数会花多少"，在超预算前发出 OK/WARN/STOP 信号。

## 参考项目与出处

- openlit/openlit（https://github.com/openlit/openlit）：LLM 成本可观测
- crewAIInc/crewAI（https://github.com/crewAIInc/crewAI）：Agent 任务与工具编排

出处来自 GitHub Trending AI Agents 榜单，以及微信公众号「Token 工厂：AI 推理商业化浪潮」和国内多份 Agent 治理报告——"钱花在哪"正成为企业 Agent 平台标配能力。本项目只借鉴"成本归因 + 预算约束"理念，代码完全独立重写。

## 核心架构

- **ToolCall**：一次调用，成本 = `(input_tokens + output_tokens) / 1000 × 单价`。
- **CostLedger**：账本，按工具聚合调用数/成本/token，支持 JSON 持久化。
- **EWMAForecaster**：`v = α·观测 + (1-α)·v_prev`，α 越大越贴近最近观测；`forecast_total(steps) = v × steps`。
- **BudgetGuard**：预测总成本 = 已花 + EWMA × 剩余步数，按占预算比例给信号和建议。
- **LedgerAnalytics**：分位数（p50/p90/p95，线性插值）、成功率、逐步累计趋势、失败调用浪费成本。

## 关键实现要点

EWMA 的更新是整套预测的核心，第一次观测直接作为初值，之后按 α 加权：

```python
def update(self, observed: float) -> float:
    if self._value is None:
        self._value = observed
    else:
        self._value = self.alpha * observed + (1 - self.alpha) * self._value
    return self._value
```

守卫把已花成本和预测成本分开算，这样即使当前没超，也能提前预警"跑下去会超"：

```python
current = self.ledger.total_cost
steps_left = max(0, policy.max_steps - len(self.ledger.calls))
forecast = round(current + self.forecaster.forecast_total(steps_left), 6)
ratio = forecast / policy.max_cost if policy.max_cost > 0 else 0.0
if ratio >= 1.0:
    signal = "STOP"
elif ratio >= policy.warn_ratio:
    signal = "WARN"
else:
    signal = "OK"
```

**设计取舍**：守卫是"建议式"的，不强行中断 Agent——它给出信号和建议，由调用方在循环里决定是否停车。这样职责清晰：预测归预测，控制归控制。

## 运行效果

演示的 5 次调用已花 ¥0.3165，EWMA 预测跑满 10 步将达 ¥0.7134，超出 ¥0.5 预算 42.7%，守卫果断 STOP，并指出 `code_run`（单次 ¥0.225）是主要成本源，建议裁剪或降低步数上限。

![Demo 实跑输出](../../assets/tool-budget-forecaster/01-demo.png)

28 项单元测试全部通过：

![unittest 验证](../../assets/tool-budget-forecaster/02-tests.png)

## 与参考项目的差距

openlit 是 OpenTelemetry 原生、支持真实 token 计量与多 provider 定价表；本项目用手工单价与模拟数据，定价表需自行维护。EWMA 是简单时序预测，没考虑调用间依赖、缓存命中、上下文增长导致的 token 膨胀，也没有多 Agent 的成本归因维度。

## 源码仓库

https://github.com/myzhgjb/tool-budget-forecaster

## 小结

成本治理的第一步不是省钱，是"看得见"。把每次调用记进账本，用简单的 EWMA 外推一把，就能在失控前踩下刹车。
