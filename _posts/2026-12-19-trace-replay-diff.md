---
title: "改完 Prompt 怎么知道行为跑偏了？给 Agent 做一次轨迹回归体检"
date: 2026-12-19
tags:
  - Agent
  - 可观测性
  - 回归测试
  - Python
categories:
  - agent-evalops
---

## 导语：改好一个 case，弄坏三个

Agent 系统迭代时最隐蔽的风险，不是"写得差"，而是"改 A 坏 B"。你调整了工具描述，退款场景变好了，结果天气查询悄悄换了工具。这种回归靠人工点几个用例根本发现不了——因为下游摘要可能"看起来还对"。

`trace-replay-diff` 解决的就是这个问题：把一次 Agent 运行录成有序事件轨迹，回放，然后对两条轨迹做结构化 diff，逐条告诉你哪里变了、严重不严重、该不该放行。

## 参考项目与出处

- openlit/openlit（https://github.com/openlit/openlit）：LLM/Agent 可观测平台
- langchain-ai/langsmith-sdk（https://github.com/langchain-ai/langsmith-sdk）：轨迹与数据集评测

出处来自 GitHub Trending AI Agents 榜单，以及 Hacker News 上「OpenAI finds researchers often can't tell what its Codex agents decided」的讨论——连 OpenAI 的研究者都难以说清 Agent 到底做了什么决策，轨迹可观测的价值可见一斑。本项目只借鉴"轨迹即数据、可对比可回放"的理念，代码完全独立重写。

## 核心架构

四个模块串成一条流水线：

- **TraceEvent**：事件单元，含 `seq / kind / name / payload / duration_ms`。它的 `fingerprint()` 把类型、名称、规范化后的 payload 拼起来算 SHA256 前 16 位，作为快速比对键。
- **TraceRecorder**：按调用顺序收事件，支持 `save/load` JSON；`stop()` 后拒绝写入，保证轨迹完整性。
- **TraceReplayer**：按序回放，可挂 hook 观察每一步，还能汇总事件类型分布和最终输出。
- **TraceDiff + DiffReport**：diff 以事件序列为轴逐位对齐，payload 差异逐字段展开，长度差异记为 added/removed；报告按事件类型映射严重度（error=critical、final=high、tool=medium…），综合相似度给出判定。

## 关键实现要点

指纹函数是比对的地基，规范化用 `sort_keys` 保证字典顺序不影响结果：

```python
def fingerprint(self) -> str:
    norm = json.dumps(self.payload, sort_keys=True,
                      ensure_ascii=False, default=str)
    raw = f"{self.kind.value}|{self.name}|{norm}"
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()[:16]
```

diff 的核心逻辑先比指纹，相同则跳过；不同则按 `kind / name / payload / duration_ms` 四字段逐项展开：

```python
for i in range(n):
    ea, eb = a[i], b[i]
    if ea.fingerprint() == eb.fingerprint():
        continue
    for field_name in self.COMPARE_FIELDS:
        va, vb = getattr(ea, field_name), getattr(eb, field_name)
        if field_name == "payload":
            changes.extend(self._diff_payload(ea.seq, va, vb))
        elif va != vb:
            changes.append(EventChange("modified", eb.seq, field_name, va, vb, ...))
```

**设计取舍**：判定故意做成"确定性规则"，而不是让 LLM 判断语义等价。代价是无法理解"换个说法但意思一样"的改写；收益是完全可复现、可进 CI——回归门禁最怕的就是判断本身不稳定。

## 运行效果

演示里基线查询"苏州"天气，候选轨迹把工具参数误改成了"上海"，但下游摘要结果没变。工具正确识别为 medium 级变更、给出 WARN（而非直接 BLOCK）：

![Demo 实跑输出](../../assets/trace-replay-diff/01-demo.png)

19 项单元测试全部通过：

![unittest 验证](../../assets/trace-replay-diff/02-tests.png)

实测关键输出：轨迹相似度 80.00%、变更总数 1、`['medium']: 1`、回归判定 WARN，定位到 `#2 payload.city '苏州' -> '上海'`。

## 与参考项目的差距

openlit/langsmith 是完整的生产级平台（分布式追踪、采样、UI、云端存储），本项目是本地单文件实现，无网络、无 UI、无采样。diff 用逐位对齐简化模型，不处理事件乱序造成的位置偏移（真实场景可用 LCS 序列对齐改进）；严重度是静态规则表，不支持自定义权重。

## 源码仓库

https://github.com/myzhgjb/trace-replay-diff

## 小结

轨迹是 Agent 可观测的最小单元。把运行录下来、能 diff、能回放，回归就从"靠感觉"变成"看报告"。这个项目用 400 行标准库把这件事讲清楚了。
