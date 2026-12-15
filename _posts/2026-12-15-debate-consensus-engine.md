---
title: "让四个 Agent 辩起来：一个零依赖的多智能体共识引擎"
date: 2026-12-15
tags:
  - Agent
  - 多智能体
  - 辩论
  - 共识
categories:
  - agent-cognition-kit
---

## 导语：单模型会陷在自己的偏见里

一个模型回答「要不要上某个新框架」，答案往往取决于它的训练倾向——有的天生保守，有的天生乐观。多 Agent 辩论的思路是让持不同立场的「专家」互相质证：证据派摆数据，风险派挑缺陷，几轮下来结论通常比单模型更稳健。`debate-consensus-engine` 就是这个机制的零依赖实现——不同立场的 Agent 按规则更新置信度，引擎检测收敛，最后加权裁决。

## 参考项目与出处

- **Detrol/quorum-cli**（https://github.com/Detrol/quorum-cli）——多模型结构化辩论 CLI。
- **trekhleb/yesbrainer**（https://github.com/trekhleb/yesbrainer）——「模型议会」：并行回答 → 辩论 → 裁决，浏览器实现、BYOK。
- **jonathansantilli/freemad**（https://github.com/jonathansantilli/freemad）——FREE-MAD，共识自由的多智能体辩论编排器。

## 核心架构

`src/debate.py`（341 行）分四块：

**论据与 Agent** `Argument` = 强度 × 可信度；`Agent` 带立场（支持/反对）、置信度、开放度、论据集和置信度历史。

**更新规则** `update_confidence()` 是核心：每个 Agent 每轮根据自己的证据强度、盟友增益、对手压力更新置信度。

**共识度量** `compute_metrics()` 算支持占比、平均置信、极化度（两阵营均置信之差）、分歧指数（全局置信标准差×2）。同时满足低分歧、低极化才算收敛。

**引擎与裁决** `DebateEngine.run()` 逐轮推进，连续 N 轮收敛即停；`verdict()` 用 `Σ置信×(0.5+论据强度)` 对比两阵营权重，产出「支持 / 反对 / 僵持」。

## 关键实现要点

置信度更新公式是整个引擎的灵魂：

```python
def update_confidence(agent, others, lr=0.25):
    own = agent.evidence_strength()
    target = 0.5 + 0.5 * own \
        + 0.2 * supporting_boost(agent, others) \
        - 0.4 * opposing_pressure(agent, others)
    target = max(0.05, min(0.95, target))
    step = lr * (0.5 + agent.openness)
    new = agent.confidence + step * (target - agent.confidence)
    return max(0.0, min(1.0, new))
```

几个设计考量：一是**对手压力系数（0.4）大于盟友增益（0.2）**，体现「负面证据更有信息量」的直觉；二是**步长乘以开放度**，让固执的 Agent（openness 低）更难被说服，符合现实中的确认偏误；三是 target 夹在 0.05~0.95，避免极端置信度锁死辩论。

裁决环节我特意加了 **8% 僵持阈值**：

```python
margin = abs(support_weight - oppose_weight) / total
if margin < 0.08:
    outcome = "僵持"
```

没有这个阈值，两边差 1% 也会武断判一方胜出——那不是共识，是假性精确。收敛判定也用了双条件（分歧 + 极化），避免「全员高置信但势均力敌」被误判为已经达成共识。

## 运行效果

![Demo 实跑输出](../../assets/debate-consensus-engine/01-demo.png)

真实运行 `python src/debate.py`：命题「是否在生产环境引入该 Agent 框架」，四个 Agent（证据派、效率派支持；风险派、审计派反对）各带论据。第 1 轮分歧就降到 0.11、极化 0.02，连续两轮收敛后裁决为「反对」——风险派和审计派的加权论据领先 18%。demo 还打印了每个 Agent 的置信度轨迹，能看清立场如何演化。

![unittest 验证](../../assets/debate-consensus-engine/02-tests.png)

18 项单元测试通过，覆盖论据权重钳制、Top-3 证据聚合、对手压力/盟友增益、置信度范围、全同阵营边界、分歧度量、循环裁决、JSON 序列化等。

## 与参考项目的差距

quorum-cli 和 yesbrainer 接真实 LLM，论据由模型现场生成，语义丰富；我是预置论据 + 确定性更新，没有语义能力，但完全可复现、零成本。freemad 有 CLI 适配器和 dashboard，我只做共识算法内核。目前 `opposing_pressure` 只按阵营聚合，不建模论据之间的语义蕴含或矛盾——两条互相印证的论据和两条互相冲突的论据，在我的模型里效果一样。后续可加真实 LLM 生成论据、论据相似度去重、Brooks 式动态权重、多命题批量辩论。

## 源码仓库链接

https://github.com/myzhgjb/debate-consensus-engine

## 小结

多 Agent 辩论的价值，在于**用结构化的分歧代替单模型的独断**。这个项目让我确认了一件事：共识引擎难的不是「让 Agent 说话」，而是「判断什么时候算达成共识」和「差距多小才敢下结论」。分歧指数、极化度、僵持阈值——这三个看似简单的数字，恰恰是防止伪共识的关键闸门。把它做成确定性规则，虽然牺牲了语义丰富度，却让整个演化过程可观测、可调试，这对理解多智能体动力学很有帮助。

MIT 许可。
