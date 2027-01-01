---
title: "让 Agent 记忆像人一样遗忘：decay-memory-scorer 实现笔记"
date: 2027-01-01
tags: [AI Agent, 记忆管理, 遗忘曲线, Python]
categories: 41-agent-harness-and-state
---

## 导语

很多 Agent 记忆系统默认「存得越多越好」，检索时做一次向量相似度排序就完事。实际跑久了会发现三个顽固问题：几个月前的过时偏好仍排在前面；同一条事实被反复写入后占满候选集；新事实与旧事实冲突时，检索结果同时出现两个版本。这些问题的根源不是检索算法不够花哨，而是缺少时间维度上的保留度与强化机制。

`decay-memory-scorer` 把艾宾浩斯遗忘曲线做成确定的评分公式：相似度 × 保留度 × 新鲜度 × 重要度，被反复回想的记忆稳定性提升，长期不被引用的记忆自然衰减直至淘汰。项目基于纯 Python 标准库，零第三方依赖。

## 参考项目与出处

- **sachitrafa/yourmemory**：https://github.com/sachitrafa/yourmemory 。该项目让记忆随时间衰减，检索排序采用「相似度 × 新鲜度」，被不断强化的记忆留存更久，提供 REST API 与 Claude Code 的 MCP 工具，后端为 PostgreSQL + pgvector + Ollama。
- 社区出处（r/LocalLLaMA 讨论帖「Built a local memory layer for AI agents where memories actually fade over time」）：https://www.reddit.com/r/LocalLLaMA/comments/1rj18h4/built_a_local_memory_layer_for_ai_agents_where/

本项目抽取其「衰减 + 强化」的核心思想，用可注入时钟的确定性评分器重写，不依赖数据库与嵌入模型。

## 核心架构

**分词与相似度**：`tokenize()` 用正则 `[a-z0-9]+|[\u4e00-\u9fff]` 把中文按单字、英文按词切分，避免 `\w+` 把整句中文粘成一个无法匹配的 token。`ngrams()` 在一元组之外加入二元组并赋予 1.5 权重，`similarity()` 用加权重叠除以几何平均得到 [0, 1] 的分数。

**MemoryItem**：保存文本、标签、重要度、稳定性 `stability`、创建时间、最近回想时间、回想次数与墓碑指针 `superseded_by`。保留度公式是：

```python
half_life = self.stability * (1.0 + 0.35 * self.recall_count)
return math.exp(-max(0.0, now - self.last_access) / half_life)
```

注意时间基准是 `last_access` 而不是 `created_at`：一条被反复使用的旧事实不应因为出生早就被判死刑。新鲜度则仍按 `created_at` 计算，作为新信息的温和加分项。

**DecayMemoryScorer**：`recall()` 先过滤掉低于 `min_retention` 与命中标签不匹配的条目，再计算总分排序；命中后若 `reinforce=True`，调用 `reinforce()` 把 `stability` 乘以 1.25 并刷新 `last_access`。此外提供 `supersede()`（覆盖旧事实并留墓碑）、`prune()`（淘汰过期与墓碑）、`consolidate()`（合并近重复条目）、`save()/load()`（JSON 持久化）。

## 关键实现要点

最终评分与强化的核心片段：

```python
total = sim * (0.35 + 0.45 * ret + 0.20 * fre) * item.importance
```

常数项 0.35 是保底系数：一条高度相关但已衰减的记忆不至于直接归零，仍能作为低置信线索出现；0.45 给保留度最大权重，0.20 给新鲜度，体现「被反复验证的事实优先于刚写下的未经确认信息」的取舍。`consolidate()` 合并时以 `(stability, recall_count)` 选保留者，把被合并条目的标签并进去、重要度取最大、稳定性加上 0.3 倍，避免重复写入把记忆库撑爆。

时钟通过 `self._clock` 注入，测试中直接设为固定时间戳，因此衰减曲线和强化倍数可以被精确断言，不依赖 `sleep`。

## 运行效果

执行 `python src/decay_memory.py`，实测输出节选：

```
=== 首次检索（相似度 × 保留度 × 新鲜度 × 重要度）===
  mem-0001 score=0.8726 sim=0.582 ret=1.000 | 用户偏好苏州科技大学附近的低配电脑模拟器方案
强化后: mem-0001 recall_count=1, stability=4500.0
=== 4000 秒后：衰减与重复回想对比 ===
  mem-0003 score=0.5291 ret=0.435 | API Key 必须通过环境变量注入，禁止写入公开仓库
未强化记忆 mem-0005 保留度: 0.0013
近重复合并: [('mem-0003', 'mem-0004')]
淘汰条目: ['mem-0005']
```

![记忆评分运行输出](assets/decay-memory-scorer/01-demo-output.png)

`python -m unittest discover -s tests` 共 14 项测试全部通过，覆盖中文分词、相似度对称性、随时间衰减、强化与不强化对比、重要度缩放、标签过滤、事实覆盖、合并、淘汰与持久化往返。

![单元测试结果](assets/decay-memory-scorer/02-unittest-result.png)

## 与参考项目的差距

yourmemory 依赖 PostgreSQL + pgvector、Ollama 嵌入、FastAPI 服务与 Docker Compose，适合作为多 Agent 共享的本地记忆后端；本项目是单进程评分库，用加权 n-gram 替代向量嵌入，没有 REST/MCP 接口与网络隔离。优势是零安装成本、公式透明可解释，衰减与合并行为全部能在单元测试里复现，适合做策略实验或嵌入轻量 Agent。

## 设计取舍与边界条件

用加权 n-gram 重叠替代向量嵌入，是本项目最明显的取舍：它放弃了同义改写与跨语言语义匹配的能力，但换来了完全透明、可解释、可单测的评分过程，也避免在本地引入模型下载与向量数据库依赖。对于「事实是否随时间失效」这类治理问题，可解释性往往比召回率上限更重要。另一个取舍是 recalls 会写回记忆条目本身，也就是检索并非纯读操作；这在单线程 Agent 中很自然，但多线程共享同一记忆库时需要给 `recall()` 加写锁，或者在批量检索时传入 `reinforce=False` 后再统一强化。边界条件方面，`importance` 被限制在 `(0, 3]`，`stability` 必须为正，防止除零与负衰减；`consolidate()` 目前只在显式调用时执行，不会随每次写入自动触发，避免高频写入场景下出现 O(n²) 的全量两两比对开销；`supersede()` 留下的墓碑只有在 `prune()` 时才会真正清理，因此删除语义是「逻辑覆盖」而非「物理擦除」。

## 源码仓库链接

https://github.com/myzhgjb/decay-memory-scorer

## 小结

记忆治理的关键不是「存多少」，而是「什么该淡出」。把保留度、新鲜度、重要度和回想强化写进一个可注入时钟的确定性公式后，遗忘不再是一种模糊的启发式，而是可以测试、可以调参的工程能力。
