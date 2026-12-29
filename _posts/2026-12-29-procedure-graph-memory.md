---
title: "把工具轨迹变成可复用过程图：procedure-graph-memory 实战"
date: 2026-12-29
tags: [AI Agent, 过程记忆, 图搜索, 工具调用, Python]
categories: [agent-policy-and-resilience]
---

## 导语

大多数 Agent 记忆层存的是「事实」：用户偏好、文档片段、历史对话。但另一类更有价值的信息是「过程」：这类任务上次是怎么用工具一步步做完的。如果每次相似请求都从零规划，工具调用和延迟就白白重复。本项目把历史 tool-call trace 归纳成带权过程图，相似任务来时只注入一个约 45 token 的过程指针。

## 参考项目与出处

- **Memorable**（YC 公司，https://ycombinator.com/companies/memorable）：捕获 Agent 的 tool-call trace 存成轻量图，相似任务用图搜索外推工作流并注入 50-100 token 指针，宣称减少 60% 工具调用、40% 延迟。
- **cocoindex-io/cocomem**：https://github.com/cocoindex-io/cocomem —— 直接索引各编码 Agent 的 session 日志，把「什么值得记」推迟到查询时决定。
- **akitaonrails/ai-memory**：https://github.com/akitaonrails/ai-memory —— 编译成 Markdown wiki、按访问频率加权留存。

## 核心架构

- **canonical_args / TraceStep**：把路径、文件名、数字、密钥和带值 flag 归一化为 `{v}`，让「参数不同但步骤相同」的轨迹可以合并成同一个过程节点。
- **ProcedureGraph**：`record_trace` 增量更新节点（`occurrences / successes`）与边（`count / successes`），再挖掘支持度 ≥2 的高频连续子序列，剔除被更长高频路径完全覆盖的短路径。
- **search / extrapolate**：按任务词覆盖度、过程支持度、成功率与边权综合打分；从命中过程出发沿最高权重边外推更长的工具链。
- **inject / feedback / prune**：生成 `[procedure:id ...]` 短指针并估算 token 节省；成功反馈提升成功率，失败反馈降低边权并修剪低成功率过程。过程 ID 用 SHA-256 计算，保证跨进程稳定。

## 关键实现要点

参数归一化决定了过程能否被复用，规则覆盖路径、带扩展名文件、数字 ID 与带值选项：

```python
def canonical_args(raw: str) -> str:
    s = DYNAMIC_RE.sub("{v}", raw.strip().lower())
    s = re.sub(r"(?<!\w)(tests|test|unit|src|docs)(?!\w)", "{v}", s)
    s = re.sub(r"-\w\s+\S+", "{v}", s)
    return re.sub(r"\s+", " ", s).strip()[:80] or "{empty}"
```

过程挖掘只取真实出现过的连续工具序列，边权来自轨迹成功率，因此一条经常报错的路径会自动降权；负反馈超过阈值时直接 `prune`，避免把失效流程反复注入 prompt。反馈更新时把成功率夹在 `[0, 1]`，防止重复正反馈算出 150% 这种荒谬置信度：

```python
proc.successes = min(proc.support, max(0, proc.successes + delta))
for a, b in zip(proc.path, proc.path[1:]):
    edge = self.edges.get((a, b))
    if edge:
        edge.successes = min(edge.count, max(0, edge.successes + delta))
```

## 运行效果

实测命令：`python src/procedure_graph.py`，`python -m unittest discover -s tests`（14 项全过）。

![过程图记忆真实运行输出](../assets/procedure-graph-memory/01-demo-output.png)

![过程图记忆单元测试结果](../assets/procedure-graph-memory/02-unittest-result.png)

实测 5 条轨迹归纳出 6 个节点、6 条边、2 个高频过程。面对「发布前跑单元测试并检查依赖」，命中 `proc-f51b7ba7`（`read_config -> run_tests -> check_deps`，support=2、成功率 100%），指针仅 45 token，相比 320 token 的完整计划节省 275 token；图搜索还沿边外推出 `install_deps` 作为下一步。一次负反馈后成功率跌破阈值，该过程被修剪，过程数从 2 降到 1。

## 设计取舍与边界条件

**参数归一化：合并率与语义的权衡**。如果把路径、文件名、数字全部替换成 `{v}`，两条「读配置 → 跑测试 → 检查依赖」的轨迹即使参数完全不同也会合并成一个过程，这正是复用率提升的来源；但代价是会丢掉「测试的是单测还是集成测试」这类语义差别。当前用 `canonical_args` 只归一化路径、带扩展名文件、数字 ID、目录名与带值 flag，保留工具名和动作语义，是在合并率与区分度之间取的折中。

**为什么要剔除被覆盖的短路径**。高频子序列挖掘会同时产出长度 2 与长度 3 的片段，而长度 3 的路径往往已经包含长度 2 的路径。若不剔除，检索结果里会同时出现两条高度重叠的候选过程，既浪费指针配额，也让排序分数失真。本项目只保留没有被更长高频路径作为连续子串覆盖的过程，实测 5 条轨迹最终收敛成 2 条互不冗余的过程。

**过程 ID 必须跨进程稳定**。最初用 Python 内置 `hash(tuple)` 生成 ID，实测发现每次启动进程 ID 都不同，导致文章里的实测输出与读者复现结果对不上。改为 SHA-256 对节点签名序列取前 8 位后，任意进程、任意机器运行同一组轨迹都得到 `proc-f51b7ba7`，这是可复现实验与缓存命中的前提。

**反馈与修剪防止"过时经验"污染**。历史成功率高不代表现在仍然有效：依赖升级、接口变更后，旧流程可能连续失败。负反馈给 `-2` 权重（正反馈只给 `+1`），并把成功率按 `[0, 1]` 夹逼，避免重复正反馈算出大于 100% 的置信度；低于 `min_rate = 0.4` 的过程直接 `prune`。实测一次负反馈就把 2/2 的过程降到 0/2 并移除，过程数从 2 降为 1。

**边界与局限**。图搜索的起点是词覆盖度，同义改写（例如「发版前验一下」与「发布前跑单元测试」）可能完全不命中；没有向量嵌入与语义匹配，也没有对轨迹做权限脱敏，若原始参数含凭据需在上游先过滤。这些是后续接入真实编码 Agent trace 时优先补齐的能力。

## 与参考项目的差距

Memorable 面向真实编码 Agent 提供加密云/本地部署与多宿主集成，本项目只做过程图归纳与指针生成，没有真实 trace 采集、向量相似度或语义参数归一；任务匹配依赖中英词覆盖，遇到同义改写会漏召回。优势是零依赖、过程挖掘与反馈剪枝全部可断言，指针长度与节省量可量化，适合嵌入自己的 Agent 运行时做程序记忆实验。

## 源码仓库链接

https://github.com/myzhgjb/procedure-graph-memory

## 小结

让 Agent 少走弯路，不一定要塞更多事实进记忆，也可以把「已验证的做法」压成一个极短的指针。这个 377 行项目用带权过程图把轨迹、复用、反馈串成了闭环，是程序记忆方向一个可运行、可测试的起点。
