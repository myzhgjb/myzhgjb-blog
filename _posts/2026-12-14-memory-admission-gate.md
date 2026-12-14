---
title: "给 Agent 记忆装上门禁：judge 门控准入、冲突消解与可审计拒绝"
date: 2026-12-14
tags:
  - Agent
  - 记忆治理
  - 多智能体
  - Python
categories:
  - agent-governance
---

## 导语：记忆不是越多越好

给一群 Agent 配共享记忆时，最容易踩的坑是"什么都往里写"。Agent 自己随口的一句猜测、工具返回的一条噪声、和既有结论矛盾的说法，一旦进了记忆库，就会在后续推理里被反复引用，把整个系统带偏。真正需要的不是"更大的记忆"，而是"更严的准入"。

`memory-admission-gate` 就是为这个问题做的一个最小可运行实现：每个记忆域（scope）有明确用途声明，由一个独立的 judge 给候选记忆打分，过阈值才准入；被拒条目不删除，连同理由永久留存供审计。

## 参考项目与出处

灵感来自 Hacker News 上的 Show HN:[Cross-platform governed memory for a fleet of agents](https://news.ycombinator.com/item?id=49807583)（github.com/oren198/Strata）。它的核心洞察很值得借鉴：给每个记忆域加一个独立 judge，贡献被接受或拒绝都要记录理由，被拒的也保留，这样本地控制台能回答"Agent 现在相信什么、每条信念从哪来、什么被挡在外面以及为什么"。我保留了这个"门控 + 审计"的精神，但用 Python 标准库完全重写，聚焦准入裁决这一个能力。

## 核心架构

实现分五层，代码在 `src/memory_gate.py`（359 行）：

1. **Scope（记忆域）**：`name + purpose + threshold`，用途声明切成 token 作为相关性基准。
2. **PurposeScorer（评分器）**：综合分 = 0.55×用途相关性 + 0.25×来源可信度 + 0.20×置信度。来源可信度分级 `human(1.0) > peer(0.5) > tool(0.6) > self(0.3)`——人说的比 Agent 自述靠谱。
3. **ConflictDetector（冲突检测）**：内容 token 高度重合、但否定语气相反（"数据库宕机" vs "数据库没有宕机"）的候选，判定为"推翻既有信念"，直接拒绝。
4. **ScopeJudge（裁判）**：组合评分与冲突信号，给出 `admit/decline` 和人类可读理由。
5. **GovernedMemory（治理库）**：多域管理、准入、拒绝留存、审计日志、策略预审。

## 关键实现要点

第一个坑是中文分词。用正则 `[a-z0-9]+` 会整体漏掉中文，必须写成 `[a-z0-9]+|[\u4e00-\u9fff]` 按单字切：

```python
TOKEN_RE = re.compile(r"[a-z0-9]+|[\u4e00-\u9fff]")
def tokens(text):
    return {t for t in TOKEN_RE.findall((text or "").lower())
            if t not in STOPWORDS}
```

第二个坑是冲突判定。中文按单字切后并集会偏大，所以重合度用"交集 / 较小集合"而不是 Jaccard：

```python
overlap = len(ct & bt) / max(1, min(len(ct), len(bt)))
if overlap >= 0.42 and neg != bneg:   # 内容重合且否定语气相反
    hits.append(b.id)
```

设计取舍上，我加了 `GovernancePolicy` 做 judge 之前的硬性预审（置信度下限、来源白名单、容量上限、强制标签）。原因是有些规则不该交给打分——比如"容量满了"就是一票否决，不该被高相关性分数抵消。确定性策略和概率性评分分层，边界更清晰。

## 运行效果

单元测试 20 项全过，`--demo` 的真实输出：

```text
[1] 提交候选记忆（judge 门控准入）
  [准入] 用户偏好深色主题和蓝色按钮
         评分=0.656  理由=用途相关=0.41 来源可信=1.00 -> 达到阈值 0.35
  [拒绝] 今天的咖啡机坏了
         评分=0.175  理由=综合评分 0.17 低于阈值 0.35
  [准入] 昨晚数据库宕机并触发报警，已回滚
         评分=0.497  理由=用途相关=0.29 来源可信=0.60 -> 达到阈值 0.4
[4] 统计
  记忆域=2 准入=3 拒绝=2 决策=5 准入率=60%
```

![单元测试结果](../assets/memory-admission-gate/01-tests.png)

![运行演示](../assets/memory-admission-gate/02-demo.png)

## 与参考项目的差距

Strata 是 Rust + 前端的完整系统，judge 用真实 LLM（qwen3-235b），支持跨平台记忆同步、对抗测试集、本地控制台。本项目的 judge 是确定性评分函数，不做语义理解；存储是进程内内存，无持久化；冲突检测靠 token 重合 + 语气，非向量语义。它是"准入裁决机制"的教学级样本，适合先理解机制再上复杂系统。

## 源码仓库链接

https://github.com/myzhgjb/memory-admission-gate

## 小结

治理记忆的关键不是"存得更多"，而是"挡得住噪声、说得清理由"。把用途相关性、来源可信度、冲突信号拆开打分，再叠加一层确定性策略预审，就能用几十行核心逻辑搭出一个可解释的准入系统。被拒条目永久留存这一点尤其重要——它让系统能回答"为什么这条记忆不在"，这是可恢复性的前提。

**许可**：MIT License。
