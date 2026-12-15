---
title: "四路信号融合：给 Agent 造一个可解释的长期记忆检索器"
date: 2026-12-15
tags:
  - Agent
  - 记忆检索
  - RRF
  - Python
categories:
  - agent-cognition-kit
---

## 导语：长期记忆不是「全都塞进上下文」

做 Agent 的人迟早会撞上同一堵墙：对话一长，历史消息就把 token 预算吃光了。直觉解法是「把重要的记下来，下次检索出来用」——可「重要」怎么定义？和当前问题相关的、刚写入的、人工标过重要级的、老是被用到的，这四种信号经常互相打架。单一向量检索只看语义相似，会漏掉「昨天刚定下的决策」这类高价值但措辞无关的记忆。

`hybrid-memory-retriever` 就是我为此写的一个零依赖混合检索器：把 BM25 字面相关性、时间衰减、重要性标注、访问频率四路信号各自独立排序，用 RRF 融合，再按 token 预算裁剪成能直接注入 prompt 的上下文。

## 参考项目与出处

这次重写参考了三个真实开源项目，但代码完全独立实现，没有照抄：

- **MemTensor/MemOS**（https://github.com/MemTensor/MemOS）——自演化记忆操作系统，主打混合检索与 token 节省。它启发了「多路信号 + token 预算」的整体思路。
- **memvid/memvid**（https://github.com/memvid/memvid）——单文件记忆层，强调离线检索。
- **aiming-lab/SimpleMem**（https://github.com/aiming-lab/SimpleMem，ICML'26）——终身记忆研究。

## 核心架构

代码集中在 `src/hybrid_memory.py`（431 行），分四层：

**数据层** `MemoryItem` / `MemoryStore`。一条记忆带内容、标签、importance（0~1）、创建时间、访问次数。`MemoryStore` 提供增删改查和 JSON 持久化。

**打分层** 四个独立打分器：`BM25Index` 算字面相关性，`RecencyScorer` 按半衰期做时间衰减，`ImportanceScorer` 直接用标注分，`FrequencyScorer` 用 `log1p(访问次数)` 归一。

**融合层** `reciprocal_rank_fusion()` 实现 `score(d) = Σ 1/(k+rank)`。每个打分器先 `ranks_from_scores()` 降级成名次，再融合。

**消费层** `HybridRetriever.retrieve()` 加权融合、过滤 BM25 为 0 的噪声、取 top_k、按 token 预算裁剪；`build_context()` 拼成 prompt 文本。

## 关键实现要点

第一个取舍是用 **RRF 而不是加权求和**。四路分数量纲完全不同：BM25 无上界、recency 在 0~1、frequency 是对数值。直接加权求和需要脆弱的归一化，调权像玄学。RRF 只用名次，天然免疫量纲：

```python
def reciprocal_rank_fusion(rankings, k=60):
    fused = defaultdict(float)
    for ranking in rankings.values():
        for rank, item_id in enumerate(ranking, start=1):
            fused[item_id] += 1.0 / (k + rank)
    return dict(fused)
```

想要某路 signal 更重要？把它的排序在融合时重复几次即可——`weights={"bm25": 3, "recency": 1}` 就是给 BM25 三倍话语权，比调浮点权重直观得多。

第二个坑是**中文分词**。我第一版正则写的是 `[a-z0-9]+`，跑起来发现中文记忆完全召回不到。必须显式加上中文范围：

```python
TOKEN_RE = re.compile(r"[a-z0-9]+|[\u4e00-\u9fff]")
```

中文按单字切分虽然粗糙，但配合 BM25 的 IDF 足够让「截图」「字体」这类查询命中对应记忆。

## 运行效果

![Demo 实跑输出](../../assets/hybrid-memory-retriever/01-demo.png)

上面是真实运行 `python src/hybrid_memory.py` 的输出。查询「截图 字体 中文」时，m5（截图渲染必须用微软雅黑）以 `bm25#1` 排在首位，融合分 0.0508。`build_context()` 把它拼成一行带标签的记忆，直接可以塞进 system prompt。

![unittest 验证](../../assets/hybrid-memory-retriever/02-tests.png)

20 项单元测试全部通过，覆盖中文分词不被丢弃、BM25 相关排序、时间衰减单调性、RRF 共识奖励、重复 id 拒绝、JSON 往返、token 预算裁剪等。

## 与参考项目的差距

MemOS 有真正的向量检索、记忆演化总结和跨任务技能复用；我这个版本聚焦确定性、可解释的四路信号融合，没有 embedding，语义召回能力弱于 MemOS，但完全离线、零依赖、结果可复现。memvid 用单文件 + 近似最近邻做大规模记忆，我这里是内存仓库 + BM25，只适合中小记忆库。SimpleMem 面向多模态，我只处理文本。要补的话，可以加真正的稠密向量通道、记忆冲突消解、基于反馈的权重自学习。

## 源码仓库链接

https://github.com/myzhgjb/hybrid-memory-retriever

## 小结

这个项目的核心结论是：**记忆检索的质量，往往不取决于某个「最强」的排序算法，而取决于能不能把多种互补信号稳定地融合起来**。RRF 是一个简单但极其鲁棒的选择——不需要训练、不需要归一化、对不同量纲天然友好。四路信号里，BM25 管「像不像」，recency 管「新不新」，importance 管「重不重要」，frequency 管「常不常用」，拼起来就覆盖了 Agent 记忆的大部分实际需求。

MIT 许可，欢迎改造。
