---
title: "让 Agent 自己改稿：一个可解释的评分量表反思循环"
date: 2026-12-15
tags:
  - Agent
  - 反思
  - Reflexion
  - Python
categories:
  - agent-cognition-kit
---

## 导语：生成即交付，是质量不稳定的根源

很多 Agent 的工作流是「收需求 → 生成 → 交付」一条直线。模型第一版输出往往不够好，但因为没有人（或没有机制）去评判，就直接发出去了。Reflexion 类方法给出了一个朴素的改进：让 Agent 产出初稿后，先自我批评，再针对性修订，循环几轮再交付。`rubric-reflection-loop` 就是这套机制的零依赖实现——用一个评分量表（rubric）多维打分，定位最弱维度，生成建议，确定性修订，直到达标或用尽轮次。

## 参考项目与出处

- **vpeetla-ai/reflection-agent-pattern**（https://github.com/vpeetla-ai/reflection-agent-pattern）——self-critique 反思模式。
- **Reflexion 论文**（Shinn et al., 2023，https://arxiv.org/abs/2303.11366）——用语言反馈 + 情景记忆提升 Agent 的经典工作。
- **MartinCastroAlvarez/langgraph-reflection-agent**（https://github.com/MartinCastroAlvarez/langgraph-reflection-agent）——rubric-critic 反思、Reflexion with 沙盒单测、LATS-lite 树搜索。

## 核心架构

`src/reflection_loop.py`（368 行）的模块划分：

**量表** `Criterion`（名称、权重、目标分）+ `Rubric`（一组维度 + 达标总分）。`Rubric.weakest()` 找出「目标分 − 实际分」差距最大的未达标维度。

**打分** `SCORERS` 注册表里五个启发式评分器：`completeness`（篇幅饱和）、`clarity`（句长适中 + 结构标记）、`evidence`（数字/引用密度）、`conciseness`（惩罚冗余）、`coherence`（相邻句词汇重叠）。用 `@scorer` 装饰器注册，加新维度只要写一个函数。

**修订** `suggest()` 把最弱维度映射成文字建议，`revise()` 做确定性改写（补信息、拆长句、加证据、去冗余、强连贯）。

**循环** `ReflectionLoop.run()` 编排「评分 → 最弱 → 建议 → 修订 → 再评分」，最多 N 轮。`EpisodicMemory` 记录每次任务的首轮最弱维度，给后续任务提供先验建议。

## 关键实现要点

一个容易被忽视的细节：**最弱维度应该按「差距」选，而不是按「绝对分」选**。如果按绝对分最低选，某个天然难拿高分的维度会被反复纠缠，永远改不完。代码里是这么定的：

```python
def weakest(self, scores):
    candidates = [
        (c.target - scores.get(c.name, 0.0), c)
        for c in self.criteria
        if scores.get(c.name, 0.0) < c.target
    ]
    if not candidates:
        return None          # 全部达标就停
    candidates.sort(key=lambda pair: (-pair[0], pair[1].name))
    return candidates[0][1]
```

注意 `if scores.get(c.name) < c.target` 这个过滤——已达标的维度直接不参与竞争。这保证了循环会收敛，而不是在某个维度上空转。

第二个取舍：我用**启发式特征**近似 LLM-as-judge，而不是真的调模型。代价是缺乏语义理解——它判断「完整性」只看 token 数量，判断「证据」只数数字。换来的是完全确定、零成本、可离线、可测试。对流程验证和教学来说，这个取舍是值得的；真要上生产，`SCORERS` 注册表可以整体替换成外部 judge 调用，循环逻辑一行不用改。

## 运行效果

![Demo 实跑输出](../../assets/rubric-reflection-loop/01-demo.png)

真实运行 `python src/reflection_loop.py`：初稿「混合检索更稳健。它融合多个信号。」的 completeness 只有 0.15、evidence 是 0。第 1 轮锁定 completeness，补信息后分数从 0.32 升到 0.58；第 2 轮转攻 evidence，加数据支撑升到 0.71。最终达标，情景记忆还给出「历史任务最常失分的维度是 completeness」的先验建议。

![unittest 验证](../../assets/rubric-reflection-loop/02-tests.png)

18 项单元测试通过，覆盖权重计算、最弱维度选择、评分范围、修订效果、分数单调提升、情景记忆 JSON 往返等。

## 与参考项目的差距

Reflexion 论文用真实 LLM 做 critic 和修订，语义质量高得多；我是启发式近似，可解释但不懂语义。reflection-agent-pattern 面向生产 Prompt 优化，我是通用流程骨架。没接入真实 judge，也没有 LATS 那种分支搜索——目前是贪心地只改最弱维度，可能陷入局部最优。后续可以加多候选并行反思、verifier 驱动的分支搜索、跨任务经验蒸馏成 rubric 权重。

## 源码仓库链接

https://github.com/myzhgjb/rubric-reflection-loop

## 小结

反思循环的价值不在于「让模型多说几遍」，而在于**把模糊的「不够好」拆成可度量的维度，再对每个维度做定向改进**。只要量表设计得合理、最弱维度定位得准，即使是启发式打分器，也能驱动输出质量稳步上升。这也是我理解的 Reflexion 精髓：**反馈要具体，改进要定向，经验要沉淀**——这三件事这个项目都做了，只是把 judge 换成了确定性的规则。

MIT 许可。
