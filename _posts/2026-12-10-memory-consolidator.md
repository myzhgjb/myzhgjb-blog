---
title: "Agent 的记忆该什么时候忘、什么时候记牢？写了个分层巩固器"
date: 2026-12-10
tags:
  - Agent
  - 记忆系统
  - 检索
  - Python
categories:
  - agent-orchestration
---

# Agent 的记忆该什么时候忘、什么时候记牢？写了个分层巩固器

Agent 的记忆不是简单存字符串：短期记忆容量有限、久不访问会淡忘、反复用到的才值得固化。今天这个项目实现一个分层记忆系统：working → episodic → semantic 三层，带时间衰减、巩固提升和多因子加权检索。

## 参考项目与出处

参考 **NousResearch/hermes-agent**（https://github.com/NousResearch/hermes-agent），Hacker News 与 GitHub Trending 热议的「随用户成长」个人 Agent，主打自我演进记忆与多模型支持。它是完整 Agent 产品，我只抽离「记忆分层 + 衰减 + 巩固 + 加权检索」这一层。

## 核心架构

**三层记忆**：working 短期缓冲（容量有限）、episodic 情景记忆（带时间戳与访问计数）、semantic 语义记忆（巩固后的长期条目）。

**容量淘汰**：working 超容量时按 effective_score 最低者降为 episodic，而不是直接删除——情景记忆仍可被检索。

**时间衰减**：effective_score = importance × exp(-age/tau) × (1 + 0.1·ln(1+accesses))。时钟可注入，测试里推进时间即可验证衰减。

**巩固 consolidate**：importance + 0.1×访问次数 ≥ 阈值且访问次数达标，从 working/episodic 提升为 semantic。

**加权检索 recall**：score = 相关性×0.5 + 有效分数×0.3 + 新鲜度×0.2。相关性是查询词在 content/tags 的命中率，中文按单字切分。

**MemoryGraph**：在记忆之上维护有向关联图，支持邻接查询与一跳相关推荐。

**MemoryReport**：结构化健康报告：最旧、最常访问、陈旧条目统计。

## 关键实现要点

```python
def recall(self, query, top_k=5, layer=None):
    q = self._tokens(query)
    if not q:
        return []
    now = self.now()
    hits = []
    for item in self._items.values():
        if layer and item.layer != layer:
            continue
        text = set(self._tokens(item.content))
        for t in item.tags:
            text |= self._tokens(t)
        overlap = len(q & text) / len(q)
        if overlap <= 0:
            continue
        freshness = math.exp(-max(0.0, now - item.last_access) / self.decay_tau)
        score = overlap * 0.5 + self.effective_score(item) * 0.3 + freshness * 0.2
        hits.append(RecallHit(item, round(score, 6)))
    hits.sort(key=lambda h: (-h.score, h.item.key))
    return hits[:top_k]
```

检索打分刻意不用向量相似度，而是「文本命中率 + 有效分数 + 新鲜度」的线性组合。原因有两个：一是零第三方依赖的约束，二是这三个因子各自可解释——用户问「为什么这条记忆排在前面」时，能明确回答是相关度高、重要度高还是刚访问过。可解释性在记忆系统里比绝对精度更重要。

## 运行效果

实测 42 项单元测试全部通过。`--demo` 写入6条记忆（working 容量3，3条溢出降为 episodic），访问 u6 三次后巩固为 semantic（有效分数从 0.900 升到 1.025），时间推进200后检索「苏州 考公」返回 u1(0.3095)、u2(0.3055) 两条。快照事件、关联图、健康报告都有覆盖。

![单元测试截图](assets/memory-consolidator/01-tests.png)

![运行演示截图](assets/memory-consolidator/02-demo.png)

上面两张图是本地真实运行截图：第一张是 unittest 输出，第二张是 `--demo` 演示输出。

## 与参考项目的差距

hermes-agent 有真实跨会话持久记忆、多模态与模型驱动的重要性判断；本项目重要性由调用方传入、相关性是字符串命中、无持久化存储、无向量检索，是记忆机制的教学级抽象。

## 源码仓库

https://github.com/myzhgjb/memory-consolidator

## 小结

这个项目把 Agent 能力的一个切面做成独立、可验证的模块。纯 Python 标准库、零第三方依赖、Windows 上 PATH 里的 Python 3.13 直接可跑。如果你在搭自己的 Agent 系统，希望这层实现能帮你把「看起来很神秘」的部分拆清楚。

---

MIT License © 2026 myzhgjb
