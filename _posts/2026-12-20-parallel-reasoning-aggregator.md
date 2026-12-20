---
title: "五个脑子比一个靠谱吗？并行推理聚合器的三种投票策略与分歧诊断"
date: 2026-12-20
tags:
  - Agent
  - 多智能体
  - 投票聚合
  - Python
categories:
  - agent-adaptive-systems
---

## 导语

多智能体系统有个朴素假设：让几个 Agent 独立判断，再汇总结果，应该比单个更准。但"汇总"这件事没那么简单——五个分支三个说 approve、两个说 reject，听谁的？如果它们置信度差很多呢？如果三个答案各一票呢？今天这个项目把"汇总"做成一个独立的聚合器：三种策略可选，量化共识度和分歧度，高分歧时告警，还能找出离群分支。

## 参考项目与出处

参考了几个真实项目：

- **Octochains**（parallel isolated reasoning with an aggregator）：https://github.com/kaushikb11/awesome-llm-agents —— 并行隔离推理 + 聚合器。
- **Quorum**（structured multi-agent debate in the terminal）：https://github.com/kaushikb11/awesome-llm-agents —— 结构化的多智能体辩论。
- **deer-flow**（长程 SuperAgent + subagents，字节跳动）：https://github.com/bytedance/deer-flow —— 子智能体协作处理长任务。

我抽取"分支执行—聚合—分歧诊断"主线，用纯标准库重写。

## 核心架构

代码在 `src/parallel_aggregator.py`（360 行），六个模块：

**BranchResult** 是单分支输出：答案、置信度、证据、耗时。构造时校验置信度在 [0,1]。

**BranchRunner** 顺序执行多个隔离的 reasoner；**ParallelBranchRunner** 用线程池并发执行，但保持原始分支顺序便于审计。

**Aggregator** 是核心，三种策略：
- `MAJORITY` 多数投票，平票时取置信度总和最高者；
- `WEIGHTED` 置信度加权投票，每个答案的权重是分支置信度之和；
- `CONFIDENCE` 直接取置信度最高的分支。

聚合后算 `consensus`（最大票占比）、`disagreement`（1 - consensus）、`vote_distribution`，分歧超过阈值就打 `warned` 标记。还提供 `confidence_interval()` 用标准误算 95% 近似区间。

**DisagreementAnalyzer** 做诊断：`find_outliers()` 找出与多数答案不一致、且置信度明显低于均值的分支；`entropy()` 算答案分布的香农熵。

**AggregationHistory** 追踪多次查询的结论稳定率。

## 关键实现要点

分歧度不是"有几个不同答案"这么简单。我用共识度（最大票占比）的补数定义分歧：5 个分支 3:2，分歧 0.4；3 个分支各一票，分歧 0.67。配合香农熵一起看——3:2 的熵是 0.971，三分天下是 1.585，熵更能反映"分散程度"。

```python
def entropy(self, results):
    votes = {}
    for r in results:
        votes[r.answer] = votes.get(r.answer, 0) + 1
    n = len(results)
    h = 0.0
    for count in votes.values():
        p = count / n
        h -= p * math.log2(p)
    return round(h, 4)
```

线程池并发时有个细节：完成顺序是不确定的，但审计要求结果顺序和分支注册顺序一致。我用 `pool.map`（它保持输入顺序），又按注册顺序排了一次，双保险。

一个设计取舍：并发执行对纯函数 reasoner 其实没加速（还更有开销），但对真实场景里带网络调用的 reasoner 有意义。所以 `ParallelBranchRunner` 保留了 `parallel=False` 开关，方便对比。

## 运行效果

跑 `python src/parallel_aggregator.py`，实测：

```
[2] 多策略聚合:
    结论=approve 置信度=0.783 共5分支 共识=0.60 分歧=0.40 策略=majority
    结论=approve 置信度=0.651 共5分支 共识=0.60 分歧=0.40 策略=weighted
    结论=approve 置信度=0.850 共5分支 共识=0.60 分歧=0.40 策略=confidence
[3] 高分歧场景: 结论=yes 共识=0.33 分歧=0.67 [高分歧告警]
[4] 置信度区间: (0.6301, 0.8139)
[5] 分歧诊断: 答案分布熵=0.971 / 高分歧熵=1.585
```

注意三种策略给出的置信度不同：majority 是胜出分支的平均置信度 0.783，weighted 是胜出方权重占比 0.651，confidence 直接取最高分支 0.850。同一个结论，三种置信度语义，用哪个取决于业务对"置信度"的定义。19 项 unittest 全过。

运行截图：

![并行推理聚合器运行输出]({{ site.baseurl }}/assets/parallel-reasoning-aggregator/01-demo-output.png)

![并行推理聚合器测试结果]({{ site.baseurl }}/assets/parallel-reasoning-aggregator/02-unittest-result.png)

## 与参考项目的差距

Octochains 和 Quorum 接真实 LLM 分支，deer-flow 有完整的子智能体编排和消息网关。我这个 reasoner 是纯函数模拟，并发是本机线程池（非分布式），没有真正的多轮 debate 交互。胜在聚合策略、分歧量化、离群诊断这三块逻辑透明，适合先理解"多分支怎么汇总"的数学基础。

## 源码仓库链接

https://github.com/myzhgjb/parallel-reasoning-aggregator

## 更多设计取舍

三种策略为什么要都保留，而不是选一个最好的？因为它们回答的是不同问题。多数投票回答"哪个答案最主流"，加权投票回答"哪个答案得到的高置信支持最多"，最高置信回答"哪个分支最确定"。在 demo 里三者结论都是 approve，但置信度分别是 0.783、0.651、0.850——同一个结论，三种置信度语义。如果你的下游要根据置信度决定是否自动执行，选错策略会导致行为差异很大。所以把它们做成可切换的，而不是武断定一个。

为什么分歧超过阈值只"告警"而不"拒绝"？因为高分歧不等于错误。三个分支各执一词，可能只是任务本身模糊（比如"这段代码好不好"），此时强行选一个反而更糟。告警的意义是把决策权交回上层——让人类或其他机制来决定要不要采纳。这不是推卸责任，而是承认聚合器只该做它能做的事。

置信区间用标准误而不是真实分布的分位数，是因为分支数量太少（demo 里 5 个），分位数估计不稳定。标准误 × 1.96 给的是近似正态区间，够用来做"置信度大概落在什么范围"的粗粒度判断。分支数上到几十个之后，可以换成 bootstrap 重采样算更稳健的区间。

## 小结

多分支汇总不是简单的"少数服从多数"。选哪种策略、怎么定义置信度、分歧到什么程度要告警、哪些分支是离群点——这些决策共同决定了多智能体系统到底比单智能体强多少。把聚合器做独立，才能单独调优和评测。
