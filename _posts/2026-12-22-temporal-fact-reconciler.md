---
title: "Agent 记忆不是聊天记录堆积：时序事实、冲突消解与半衰期衰减"
date: 2026-12-22
tags:
  - Agent
  - 记忆系统
  - 时序知识
  - Python
categories:
  - agent-trace-and-guardrails
---

## 导语

把 Agent 的记忆理解成「把历史对话全存下来再检索」，很快就会撞上一个现实问题：事实是会变的。项目 A 的负责人一月是张三、六月换成李四，如果两条记录都永久有效，任何一次「现在谁负责 A」的查询都可能拿回过期答案。r/LocalLLaMA 上那篇广为流传的 Agent Memory 盘点帖，把 Letta、Mem0、Cognee、Zep 等方案放在一起比较，其中 Zep 的时序知识图谱尤其点题：事实必须带有效区间。今天实现的 `temporal-fact-reconciler` 用纯标准库把这条主线做透：结构化事实登记、三种冲突消解策略、as_of 时点查询、半衰期衰减排序与证据溯源。

## 参考项目与出处

- **getzep/zep**：https://github.com/getzep/zep —— 维护时序知识图谱，跟踪事实随时间的变化。
- **mem0ai/mem0**：https://github.com/mem0ai/mem0 —— 面向 Agent 的智能记忆层。
- **letta-ai/letta**：https://github.com/letta-ai/letta —— 有状态 Agent 与分层记忆管理。
- **r/LocalLLaMA「Agent Memory」讨论帖**：https://www.reddit.com/r/LocalLLaMA/comments/1gvhpjj/agent_memory/ —— 面向本地模型梳理记忆方案的经典清单。

我抽取「事实带时间区间 + 冲突消解 + 时点查询」这一抽象，独立实现为单文件账本。

## 核心架构

实现位于 `src/temporal_facts.py`（326 行），分五块。

**Fact** 以 `(subject, predicate, obj)` 三元组为核心，附 `valid_from`、`valid_to`、`confidence`、`source`、`evidence`、`tags`，提供 `active_at(ts)` 与基于 SHA-256 的短摘要 `digest()`。时间解析 `parse_ts` 用标准库 `datetime.strptime` 支持 `YYYY-MM-DD` 与带 `Z` 的 ISO 时间戳，统一按 UTC 处理。

**TemporalFactLedger.add** 是核心：新事实入库前，找出同键（subject + predicate，忽略大小写）且有效区间重叠的既有事实，按策略裁定胜者，并把败者的 `valid_to` 截断到胜者的 `valid_from`。如果截断后区间为空，败者直接移除。冲突记录进 `conflicts` 列表，写明 winner、loser、策略与原因。

**三种策略**各有适用场景：`latest_wins` 适合权威数据按时间推进（人事任命、版本发布）；`confidence_wins` 适合多来源证据质量参差的情况；`hold` 则保留既有事实、拒绝覆盖，适合人工核定过的规则。

**查询与检索**：`query(..., as_of=...)` 做严格时点切片，既能问「现在谁负责」，也能回放「二月时谁负责」；`ranked(query_text, as_of)` 把中文按字、英文按词切分做召回，再乘以半衰期衰减分排序。

**维护与审计**：`decay` 计算 `confidence * 0.5^(age_days / half_life_days)`；`retract` 撤回、`supersede` 显式取代、`explain` 输出来源证据与冲突历史、`consistency_check` 扫描残留重叠、`timeline` 与 `export_json` 导出时间线。

## 关键实现要点

最容易写错的地方是截断后的时间字段类型：起初我把 `min(...)` 的浮点时间戳直接赋给 `fact.valid_to`，下一次 `parse_ts` 就因拿到 float 而崩溃。正确做法是先算出 `end_ts`，判断区间是否有效，再用 `datetime.fromtimestamp(..., tz=timezone.utc)` 格式化回 ISO 字符串：

```python
end_ts = min(parse_ts(winner.valid_from), parse_ts(loser.valid_to or "9999-12-31"))
if end_ts <= parse_ts(loser.valid_from):
    self.facts.pop(loser.fact_id, None)
else:
    loser.valid_to = datetime.fromtimestamp(
        end_ts, tz=timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
```

另一个细节是 `hold` 策略下新事实本身是败者，此时不能把它当成已入库的旧事实去删除，也不能继续走登记流程，而是直接返回既有胜者的 ID，并在冲突历史里留下记录。

衰减模型没有采用复杂的时效曲线，而是选定半衰期指数衰减：`confidence * 0.5^(age_days / half_life_days)`。理由是它只需要一个可解释的参数，业务方可以用「六十天后置信度减半」这样的直白语言来调，而不必理解隐藏权重；同时把「事实本身的可信度」和「随时间流逝的 freshness」拆成两个因子，检索排序时再乘以关键词召回覆盖率，避免高置信但完全不相关的旧事实靠衰减分挤进前列。`explain()` 则把来源、证据文本、当前衰减值和冲突历史打包返回，让调用方在回答用户时可以说清「这个结论凭什么成立、什么时候开始失效」。

## 运行效果

运行 `python src/temporal_facts.py`，实测：

```
2026-02-01 有效事实: [('f-1', '张三')]
2026-08-01 有效事实: [('f-2', '李四')]
冲突消解: [{'subject': '项目A', 'predicate': '负责人', 'winner': 'f-2',
            'loser': 'f-1', 'strategy': 'latest_wins',
            'reason': '生效时间 2026-06-01 更新'}]
检索排序: [('f-2', '李四', 0.4695), ('f-4', '王五', 0.2692)]
衰减分(f-2 @2026-12-22): 0.09
统计: {'total_facts': 4, 'active_facts': 2, 'conflicts': 1,
       'strategy': 'latest_wins', 'subjects': 2}
```

`python -m unittest discover -s tests` 共 18 项断言全过，覆盖时间格式、字段校验、三种冲突策略、时点查询、区间过期、撤回与取代、溯源和一致性检查。

![真实运行输出](../../assets/temporal-fact-reconciler/01-demo-output.png)

![unittest 测试结果](../../assets/temporal-fact-reconciler/02-unittest-result.png)

## 与参考项目的差距

Zep、Mem0、Letta 都有向量嵌入、实体消歧、LLM 驱动的记忆抽取与图遍历能力，本项目没有：检索只靠字符/词重叠与衰减分，中文按单字切分会有噪声；结构化三元组也要求调用方自己抽取，不含自然语言到事实的解析。优势在于时间语义完全显式、冲突消解可切换、每条结论都能 `explain` 到来源与证据，适合作为轻量记忆层或更大系统的可测试构件。

## 源码仓库链接

https://github.com/myzhgjb/temporal-fact-reconciler

## 小结

记忆系统的难点从来不是「存得下」，而是「什么时候该忘、什么时候该改」。给每条事实加上生效区间和失效边界，再用明确策略处理重叠，Agent 才不会在半年后还拿着一月的旧答案自信作答。
