---
title: "简单问答用小模型，医疗决策用大模型：写了个确定性路由器"
date: 2026-12-09
tags:
  - Agent
  - 模型路由
  - 成本控制
  - Python
categories:
  - agent-mechanisms
---

# 简单问答用小模型，医疗决策用大模型：写了个确定性路由器

不是每个任务都值得调用最贵的大模型。但"什么时候该升级"如果全靠拍脑袋，
要么成本失控，要么该用强模型时省了钱。今天这个项目把路由决策做成确定性规则：
读任务特征，输出模型档位和推理强度，估算成本延迟，超预算自动降档。

## 参考项目与出处

参考 **ARC 1.0**（https://www.reddit.com/r/LocalLLaMA/comments/1xw29ic/arc_10_a_decision_model_for_routing_ai_agents/）：
Reddit 上的 0.6B 决策模型（Apache 2.0），读 Agent 对话后输出模型选择和 reasoning-effort 信号，
应用层再结合可用模型、价格和策略做路由。ARC 的价值在于把「路由」做成一个独立小模型。
我这次做它的规则版——不依赖模型，信号完全可解释。

## 核心架构

输入 `TaskFeatures`：复杂度、工具调用数、上下文字符数、风险、延迟预算、成本预算。
决策分三步：

1. `_base_tier` 按复杂度/风险/工具数选 local / standard / frontier；
2. `_effort` 按复杂度和风险选 low / medium / high；
3. 估算成本 = 档位单价 × tokens × 推理强度系数，估算延迟同理。

然后进入**预算约束**：如果成本或延迟超限，就逐级降档，并在信号列表里记下"超出预算 -> 降档"。
额外提供 `plan_batch()`，在一个总成本上限内给一批任务贪心分配档位——优先降档那些
「质量损失小、成本节省大」的任务。

可解释性是这个设计的重点：每次决策都带 `signals` 列表，写清楚为什么选这个档位、为什么降档。
黑盒路由出了问题时，你至少能复盘。

## 关键实现要点

预算降档的核心循环：

```python
while (cost > f.cost_budget or latency > f.latency_budget_ms) and tier is not self.tiers[0]:
    idx = self.tiers.index(tier)
    tier = self.tiers[idx - 1]              # 降一档
    cost = tier.cost_per_k * (est_tokens / 1000) * self.EFFORTS[effort]
    latency = int(tier.latency_ms * (0.8 + 0.2 * self.EFFORTS[effort]))
    downgraded = True
    signals.append("超出预算 -> 降档到 " + tier.name)
```

一个容易忽略的点：推理强度也影响成本和延迟，所以 `high` 档的 frontier 延迟是 9600ms，
远超默认的 5000ms 预算，会触发降档——这是刻意设计的，避免"高风险任务"把延迟预算吃光。
写测试时我一开始没注意这点，三个用例意外降档，后来给它们显式设了更大的延迟预算。

## 运行效果

```
[简单问答] -> local-8b / low 成本约 0.0025 元, 延迟 900ms
[代码审查] -> standard / medium 成本约 0.8 元, 延迟 3000ms
[医疗决策] -> frontier / high 成本约 19.2 元, 延迟 9600ms
[低成本批处理] -> local-8b / high
  - 超出预算 -> 降档到 standard
Ran 23 tests ... OK
```

四类任务分别落在三档上，低成本批处理被预算约束强制降档。截图见 `assets/model-effort-router/`。

## 与参考项目的差距

ARC 用 0.6B 模型从对话里自动学路由信号，我的规则版需要上游显式提供特征，不会从历史学习偏好。
好处是零依赖、可完全审计；代价是不够灵活。适合做基线，或者作为模型路由器之前的兜底策略。

## 源码仓库链接

https://github.com/myzhgjb/model-effort-router

## 小结

319 行、23 项测试，把"该用哪个模型"变成了一个可解释、可约束的决策函数。
对成本敏感的 Agent 应用来说，路由层往往是比 prompt 优化更直接的省钱手段。
