---
title: "长对话的 token 救火队：一个可解释的上下文压缩引擎"
date: 2026-12-15
tags:
  - Agent
  - 上下文工程
  - token 优化
  - Python
categories:
  - agent-cognition-kit
---

## 导语：对话越长，Agent 越贵

长对话有两个隐形成本：token 费用随轮次线性增长，延迟也跟着涨。但回头看看历史消息，大部分是「嗯嗯好的」「让我再想想」这类低价值内容。上下文压缩（compaction）要做的，就是在保留关键信息的前提下把消息流削薄。`context-compaction-engine` 是我的零依赖实现：给每条消息打重要性分，高分原样留、中分做抽取式摘要、低分丢弃，同时强制保留系统提示和最近几轮，最后卡在 token 预算内。

## 参考项目与出处

- **TencentCloud/TencentDB-Agent-Memory**（https://github.com/TencentCloud/TencentDB-Agent-Memory）——团队级记忆中枢，把对话/文档/代码整理成四类可复用记忆资产。
- **deepset-ai/haystack**（https://github.com/deepset-ai/haystack）——上下文工程框架，对检索、路由、记忆、生成有显式控制。
- **MemTensor/MemOS**（https://github.com/MemTensor/MemOS）——主打 token 节省的混合检索记忆系统。

## 核心架构

`src/context_compaction.py`（356 行）的结构：

**消息模型** `Message` 带角色、内容、时间戳、pinned 标记。正文里写 `[PIN]` 会自动设为 pinned，且标记会从内容中剥离。

**打分** `score_message()` 综合五个信号：角色权重（system > user > assistant > tool）× 0.5、位置新鲜度 × 0.25、决策标记（「决定/注意/必须/结论」）× 0.15、信息密度 × 0.10、时间衰减 × 0.05。pinned 直接满分。

**摘要** `summarize()` 是抽取式的：按句子算唯一 token 数，取信息量最高的 N 句，再按原文顺序拼回。不做生成，所以无幻觉风险。

**压缩** `ContextCompactor.compact()`：system / pinned / 最近 N 条强制保留，其余按分数分流到「原样 / 蒸馏 / 丢弃」，强制项优先占位，按 token 预算装入。

**策略** `CompactionPolicy` 封装阈值组合，内置 aggressive / balanced / conservative 三档；`batch_compaction_stats()` 对多段对话批量统计压缩率与丢弃率。

## 关键实现要点

强制保留逻辑是压缩安全性的底线，代码里显式列出：

```python
forced_idx = set()
for i, msg in enumerate(messages):
    if msg.role == "system" or msg.pinned or i >= total - self.recent_window:
        forced_idx.add(i)
```

system 消息丢了，Agent 就忘了自己是谁；最近 N 轮丢了，当前对话就断了上下文。这两类**无论分数多低、预算多紧都必须留**——即使因此略微超出预算也在所不惜。这是有意的设计取舍：宁可超一点预算，不能丢系统指令。

第二个要点是**信息密度的定义**：

```python
def information_density(text):
    toks = TOKEN_RE.findall(text)
    if not toks:
        return 0.0
    return len(set(toks)) / len(toks)
```

用「唯一 token / 总 token」衡量信息量。像「嗯嗯好的我明白了我明白了」这种重复啰嗦的消息，唯一 token 占比很低，会被打低分优先丢掉。而信息密集的技术结论得分高，被保留。这个信号让「闲聊」和「干货」在打分上自然分开，比单纯看长度靠谱。

第三个取舍是用**抽取式而非生成式摘要**：快、确定、无幻觉，代价是跨句融合能力弱。对压缩场景（只要保住关键句，不要求行文流畅）来说够用。

## 运行效果

![Demo 实跑输出](../../assets/context-compaction-engine/01-demo.png)

真实运行 `python src/context_compaction.py`：7 条消息、原始 72 tokens，均衡策略下保留 4 条、压缩到 55 tokens（预算 70）。system 消息和「决定采用混合检索：BM25 加时间衰减」这类带决策标记的消息被高分保留，闲聊回复被丢弃。三种策略对比也很有意思：同样预算 50，aggressive 保留 3 条、conservative 保留 5 条——不同场景可以灵活切换。

![unittest 验证](../../assets/context-compaction-engine/02-tests.png)

24 项单元测试通过，覆盖 PIN 标记、token 估算、角色权重、新鲜度加成、决策标记识别、信息密度范围、摘要效果、预算约束、策略切换、批量统计等。

## 与参考项目的差距

TencentDB-Agent-Memory 是完整团队级记忆中枢，含治理与共享；我只聚焦单会话压缩这一环。haystack 覆盖检索/路由/生成全链路，我没有检索后端。抽取式摘要无法像 LLM 那样生成全新表述，token 估算是启发式（约 1.3 token/单元）而非精确 tokenizer——接真实模型时要换成分词器。后续可加生成式摘要插件位、语义去重、基于任务目标的针对性保留、精确 tokenizer 适配。

## 源码仓库链接

https://github.com/myzhgjb/context-compaction-engine

## 小结

上下文压缩的本质是**一个带安全约束的取舍问题**：在有限预算里，什么必须留、什么可以摘要、什么果断丢。这个项目的三个设计决策——强制保留系统/最近消息、用信息密度区分干货与闲聊、抽取式摘要保底线——分别对应了安全性、相关性和可靠性。它们组合起来，让压缩既可解释又可调控。三档预设策略则把「松紧程度」这个旋钮显式暴露出来，用起来很直观。

MIT 许可。
