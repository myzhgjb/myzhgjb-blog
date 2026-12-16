---
title: "三个臭皮匠真的顶诸葛亮吗：多 Agent 同行评审集群"
date: 2026-12-16
tags:
  - Agent
  - 多智能体
  - 共识机制
  - Python
categories:
  - agent-control-plane
---

## 导语：多个评审者比一个靠谱吗

单个 Agent 的判断容易有盲区。让几个不同角色的评审者独立打分再聚合，理论上能降低偏差、暴露分歧。但问题随之而来：分数怎么加权？分歧到什么程度算没达成共识？什么时候可以停止评审？`peer-review-swarm` 是我的零依赖实现，把这套同行评审机制做成了一个可运行的状态机。

## 参考项目与出处

- **microsoft/autogen**（https://github.com/microsoft/autogen）——对话式多 agent，支持群聊式协作。
- **crewAIInc/crewAI**（https://github.com/crewAIInc/crewAI）——角色驱动的轻量多 agent 协作框架。
- **Detrol/quorum-cli**（https://github.com/Detrol/quorum-cli）——多模型共识与分歧度量工具。

来源为 CSDN AI Agent 社区、腾讯云开发者社区、GitHub 与 Hacker News。我只借鉴多角色协作的思路，代码完全独立实现。

## 核心架构

`Reviewer` 代表一个评审 agent，有名字、维度（正确性/安全/性能/可维护性）、权重和评审函数。`Review` 是一次评审结果，含分数（0-10）、裁决（approve/request_changes/abstain）、置信度与评论。`ReviewSwarm` 是主集群，管理评审人集合、驱动多轮评审-修订循环、做聚合与收敛判断。

`run()` 的循环逻辑：每轮让所有评审人对当前工件打分，`aggregate()` 聚合，找出最低分的评审作为「最弱意见」，据此修订工件，进入下一轮。收敛条件是「裁决为 approve 且共识度达标」，或者用满轮次上限。

聚合算法有两个关键点。一是置信度加权：最终分数 = Σ(分数 × 置信度 × 角色权重) / Σ(置信度 × 角色权重)，让高置信、高权重的评审者影响更大。二是共识度：`agreement = max(0, 1 - 标准差/5)`，用分数离散度而非投票一致率——因为「三个都给 8 分」这种高分一致，和「三个都给 3 分」的低分一致，共识度都该高，只是裁决不同。

## 关键实现要点

评审函数是注入的，框架不绑 LLM。demo 里用 `_make_fn` 生成确定性评审函数：分数随关键词出现和轮次递增。这让整个演示可复现，接真实模型时只要替换 `reviewer_fn` 即可。

裁决聚合有个细节：先过滤掉 abstain，如果剩下的全是 approve 才是 APPROVE，全是 request_changes 才是 REQUEST_CHANGES，混合就是 ABSTAIN。这样「一票否决」和「一票通过」都不会误判。

```python
non_abstain = [r for r in reviews if r.verdict != Verdict.ABSTAIN]
if non_abstain and all(r.verdict == Verdict.APPROVE for r in non_abstain):
    verdict = Verdict.APPROVE
elif non_abstain and all(r.verdict == Verdict.REQUEST_CHANGES
                         for r in non_abstain):
    verdict = Verdict.REQUEST_CHANGES
else:
    verdict = Verdict.ABSTAIN
```

除了核心评审，我还补了三个分析能力：`reviewer_stats()` 统计每个评审人的均分、严格率与影响力；`score_trend()` 分析分数演化方向与斜率；`worst_dimension()` 定位全局最弱维度。这些让集群不仅能给结论，还能解释结论是怎么来的。

## 运行效果

demo 构造四个评审维度，对一个初始工件评审。实测输出三轮演进：轮1 加权分 6.17、3 票要求修改，轮2 升到 7.10、3 票赞成，轮3 达到 8.06、4 票全赞成，收敛退出。分数演化 [6.25, 7.12, 8.0] 呈上升趋势，最弱维度在末轮是 maintainability。评审人统计和分数趋势分析也一并输出。

![demo 实跑输出](../../assets/peer-review-swarm/01-demo.png)

20 项单测覆盖分数钳制、聚合（全赞成/全反对/混合/加权/分维度）、注册去重、评审轮次、收敛、自定义修订、统计与趋势、导出等。

![unittest 验证](../../assets/peer-review-swarm/02-tests.png)

## 与参考项目的差距

AutoGen 支持真实 agent 间的自然语言对话与工具调用，本项目评审函数是确定性替身。crewAI 有完整的任务/流程/记忆体系，本项目只做评审聚合这一环。共识度是基于分数离散度的启发式，未做评审者专业性的统计校准。修订逻辑简单，无法生成实质性的代码或方案改写。未来可加真实 LLM 评审、Borda count 聚合、评审者信誉权重与冲突仲裁人角色。

## 源码仓库链接

https://github.com/myzhgjb/peer-review-swarm

## 小结

多 Agent 评审的价值不在「人多力量大」的朴素直觉，而在可解释的聚合与收敛机制。把加权、分歧度量、收敛判定做成显式可配的组件，评审集群才从概念变成工程。这个实现用 340 行标准库代码，把每个环节都摊开讲清楚了。
