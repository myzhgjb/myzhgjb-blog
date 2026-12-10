---
title: "给 Agent 做四层记忆：L0 到 L3 加 BM25 检索，零依赖实现"
date: 2026-12-09
tags:
  - Agent
  - 记忆系统
  - BM25
  - Python
categories:
  - agent-mechanisms
---

# 给 Agent 做四层记忆：L0 到 L3 加 BM25 检索，零依赖实现

Agent 跑长了就会「失忆」——要么上下文塞不下，要么把无关历史全翻出来。
分层记忆是常见解法：原始对话、事实原子、场景摘要、长期画像各存一层，用的时候按层检索。
今天这个项目参考 TencentDB Agent Memory 的四层模型，用纯标准库重写了一个可跑通的内核。

## 参考项目与出处

参考 **TencentDB Agent Memory**（https://github.com/TencentDB-Agent/Memory），
2026 年 10 月在 Reddit r/LocalLLaMA 和 r/AI_Agents 引发讨论，特点是本地 SQLite 存储、
L0 Conversation / L1 Atom / L2 Scenario / L3 Core 四层记忆、BM25 + 向量 + RRF 混合检索。
国内报道：https://tech.wmzhe.com/article/tencentdb-agent-memory-sqlite-local-debate.html
我保留四层结构和混合召回思路，但把 LLM 抽取和向量检索换成了规则实现。

## 核心架构

写入链：`ingest_conversation` 存 L0 原文 → `extract_atoms` 用 `key: value` 规则抽 L1 事实 →
`promote_to_scenario` 聚合成 L2 场景 → `promote_to_persona` 汇总 L3 画像。

检索链分四步：

1. `visible(team, user)` 先做权限过滤，public 谁都能看，team 限团队，private 限 owner；
2. BM25 文本召回；
3. 标签精确匹配召回；
4. RRF 融合两路结果（`1/(60+rank)`），再按字符预算裁剪。

中文检索有个坑：直接用 `\w+` 分词会把「用户住在苏州」当成一个整词，查「苏州」命中不了。
我的处理是汉字串切成单字 + 相邻 bigram，这样「苏州」这个 bigram 就能命中。不用装任何分词库。

## 关键实现要点

BM25 的核心（k1=1.5, b=0.75）：

```python
def _bm25(self, query, corpus):
    q_tokens = tokenize(query)
    doc_tokens = {it.item_id: tokenize(it.text + " " + " ".join(it.tags))
                  for it in corpus}
    n = len(corpus)
    avgdl = sum(len(t) for t in doc_tokens.values()) / max(1, n)
    df = defaultdict(int)
    for toks in doc_tokens.values():
        for t in set(toks): df[t] += 1
    for it in corpus:
        tf = Counter(doc_tokens[it.item_id])
        for t in q_tokens:
            idf = math.log(1 + (n - df[t] + 0.5) / (df[t] + 0.5))
            scores[it.item_id] += idf * tf[t] * (k1+1) / (
                tf[t] + k1 * (1 - b + b * len(toks) / avgdl))
```

RRF 融合的取舍：BM25 擅长关键词，标签匹配擅长结构化字段，两路各排各的再用倒数排名融合，
比直接加权分数更稳——因为两路的分数尺度完全不同。

## 运行效果

```
分层写入: {"total": 7, "levels": {"L0": 1, "L1": 4, "L2": 1, "L3": 1}}
--- 检索 q='苏州 DeepSeek' ---
  [L1] M0003 score=2.4062 assistant = city: 苏州
  [L0] M0001 score=1.8026 user: name: 张伟
--- 权限过滤 ---
  u2 可见条目: 1 / u1 可见条目: 7
Ran 24 tests ... OK
```

同一个用户 u1 能看到 7 条，另一个用户只能看到 1 条公开记忆——private 边界生效了。
截图见 `assets/tiered-memory-store/`。

## 与参考项目的差距

原项目有向量检索、LLM 事实抽取和真实 SQLite 持久化，我这个版本都用规则替代了：
没有向量、没有 LLM、内存存储 + JSON 导出导入。好处是零依赖、可完全单测；
代价是不做语义相似度，只做关键词和结构匹配。

## 源码仓库链接

https://github.com/myzhgjb/tiered-memory-store

## 小结

364 行代码把「分层记忆」这件听起来很重的事做成了一个能 import 就能用的模块。
它适合做原型和教学，也适合作为接入真向量库之前的基线——先确认分层和权限逻辑对不对，再谈语义检索。
