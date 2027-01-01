---
title: "供应商限流了怎么办？配额感知自动降级路由实现"
date: 2027-01-01
tags: [AI Agent, 模型路由, 熔断器, 配额管理]
categories: 41-agent-harness-and-state
---

## 导语

当 Agent 接入多家模型供应商，把调用写死到某一个模型名上就成了单点故障：主模型触发限流、窗口配额耗尽或临时 5xx，整条任务链随之失败。更隐蔽的问题是预算失控——故障重试若无全局上限，可能在一分钟内把额度烧光。

`quota-aware-fallback` 把「选哪个模型」变成可观测的路由决策：滑动窗口配额账本实时统计 token 消耗，健康熔断器隔离连续失败的供应商，按能力标签、优先级、单价与全局支出上限排序候选链，失败时逐级降级并记录每一步原因。纯 Python 标准库实现，零第三方依赖。

## 参考项目与出处

- **diegosouzapw/OmniRoute**：https://github.com/diegosouzapw/OmniRoute 。免费 MIT AI 网关，单端点聚合数百供应商、配额感知自动降级、RTK+Caveman 压缩节省 token，支持 MCP/A2A 与桌面端。
- 社区出处（稀土掘金「鲫鱼科技周报 2026-08-01 GitHub 趋势周榜」）：https://juejin.cn/post/7668494566690406435

本项目抽取其「配额感知 + 自动降级」策略，用纯标准库重写为可确定性单测的本地路由器。

## 核心架构

**Provider / Request**：供应商声明模型、每千 token 单价、窗口配额、能力标签与优先级；请求声明能力、tokens、成本上限与首选列表。能力标签让需要 `reasoning` 的请求不会落到只支持 `chat` 的廉价节点。

**QuotaLedger**：按 `(供应商, 时间戳, tokens)` 维护滑动窗口队列，`used()` 自动剔除超出窗口的旧记录，因此配额随时间自然恢复，无需定时清零任务。

**HealthCircuit**：`closed → open → half_open → closed` 三态。失败累计达到阈值即熔断；冷却期满允许一次半开探测，成功立刻恢复，失败重新打开。

**FallbackRouter**：`eligible()` 按「首选 → 优先级 → 单价」排序并过滤能力、配额、熔断状态；`dry_run()` 只规划不扣配额；`route()` 逐候选尝试，按 `capability_miss / quota_exhausted / circuit_open / cost_exceeded / failed / ok` 记录 `Step` 步骤追踪，同时受全局 `spend_cap` 约束。

## 关键实现要点

路由循环里把「跳过原因」写成结构化步骤，而不是简单抛异常：

```python
for p in ordered:
    used = self.ledger.used(p.name, now, p.window)
    if used + req.tokens > p.quota:
        steps.append(Step(p.name, "quota_exhausted", f"窗口已用 {used}/{p.quota}"))
        continue
    if not self.circuit.allow(p.name, now):
        steps.append(Step(p.name, "circuit_open", ...))
        continue
    cost = p.cost_per_1k * req.tokens / 1000.0
    if self.total_spend + cost > self.spend_cap:
        steps.append(Step(p.name, "cost_exceeded", ...))
        continue
    ...
```

这个设计让每次请求既能得到最终结果，也能复盘「为什么没选更便宜的主模型」。时钟通过 `_clock` 注入，滑动窗口滚动与熔断冷却都能用固定时间戳精确测试，不需要真实等待 30 秒。成本计算在预留配额之前完成，避免超预算调用污染账本。

## 运行效果

执行 `python src/quota_fallback.py`，实测输出节选：

```
=== 正常主路由 ===
规划: planned -> deepseek-flash (3 个候选)
R1 -> deepseek-flash cost=0.200
=== 主供应商连续失败触发熔断 + 降级 ===
R2 -> deepseek-v4-pro: deepseek-flash:failed -> deepseek-v4-pro:ok
R3 -> local-ollama: deepseek-flash:failed -> deepseek-v4-pro:cost_exceeded -> local-ollama:ok
熔断状态: {'deepseek-flash': 'open', 'deepseek-v4-pro': 'closed', 'local-ollama': 'closed'}
=== 窗口配额耗尽后继续降级 ===
R4 -> deepseek-flash:quota_exhausted -> deepseek-v4-pro:ok
=== 冷却后半开恢复 ===
R5 -> deepseek-flash (恢复主路由)
```

![配额降级运行输出](assets/quota-aware-fallback/01-demo-output.png)

`python -m unittest discover -s tests` 共 13 项测试全部通过，覆盖供应商与请求校验、规划不扣配额、能力过滤、配额耗尽降级、滑动窗口恢复、失败熔断、冷却后半开恢复、强制熔断、支出上限、首选覆盖、全不可用与账本释放。

![单元测试结果](assets/quota-aware-fallback/02-unittest-result.png)

## 与参考项目的差距

OmniRoute 是面向真实 HTTP 调用的网关，包含数百供应商协议适配、token 压缩、MCP/A2A 暴露、桌面端与持久化统计；本项目是本地决策库，不发起网络请求，故障通过 `fail_providers` 注入模拟，统计留在内存并可导出 JSON。优势是路由与熔断逻辑完全透明，全部降级分支可用固定时钟确定性单测，适合嵌入已有 Agent 作为前置调度策略。

## 设计取舍与边界条件

候选排序采用「首选 → 优先级 → 单价」的字典序，而不是纯成本最优：在 Agent 场景里，稳定与质量通常比省几分钱更重要，所以允许调用方用 `preferred` 或供应商 `priority` 表达业务偏好，把价格作为同优先级下的决胜项。熔断采用连续失败计数而非错误率滑窗，实现简单且对低流量场景更敏感，但代价是偶发一次网络抖动加上阈值调得过低会误隔离健康节点，因此默认阈值设为 2 并配合 30 秒冷却。边界条件上，全局 `spend_cap` 在 `route()` 入口先做总预算判断，再在每个候选上做「当前支出 + 本次预计成本」的前置判断，确保超预算请求不会先扣配额再失败；`dry_run()` 不消耗配额也不改变熔断器状态，适合做容量预估；如果所有候选都因能力不匹配、配额耗尽或熔断被跳过，`route()` 返回 `failed` 并保留完整步骤链，调用方可以据此区分「应该排队等待窗口恢复」还是「应该降级到非模型兜底逻辑」。

## 源码仓库链接

https://github.com/myzhgjb/quota-aware-fallback

## 小结

降级不应该写成一串 `try/except` 嵌套，而应该是一个有配额、有健康状态、有预算上限、有步骤追踪的显式决策过程。把每一次「为什么跳过某个供应商」都记录下来，故障恢复才算可解释。
