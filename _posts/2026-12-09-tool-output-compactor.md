---
title: "工具输出太大撑爆上下文？我用纯 Python 写了个确定性压缩器"
date: 2026-12-09
tags:
  - Agent
  - 上下文工程
  - Python
  - 工具调用
categories:
  - agent-mechanisms
---

# 工具输出太大撑爆上下文？我用纯 Python 写了个确定性压缩器

做 Agent 的人几乎都踩过这个坑：工具返回一个几万字符的日志，直接塞进 prompt，
token 暴涨、响应变慢、关键错误还被淹没在一堆 INFO 里。今天这个项目解决的就是这一件事——
在工具输出进入模型之前，用确定性规则把它压进字符预算，同时保证错误不丢、删掉的内容还能找回来。

## 参考项目与出处

参考的是 **mksglu/context-mode**（https://github.com/mksglu/context-mode），
它曾登上 Hacker News 第一，官方宣称能把工具输出压缩 98%。我的关注点不是复刻它，
而是把它揭示的问题——「上下文爆炸」——单独抽出来，做一个规则透明、可单测的最小实现。
出处：AI Agent GitHub Digest 2026-10-23（http://quidproquo.cc/posts/daily/2026-10-23-ai-agent-github-digest）。

## 核心架构

压缩器分成七个确定性的步骤：

1. `split_lines` 按行切分，保留原始行号；
2. `dedupe` 用正则剥掉时间戳和 `[INFO]` 前缀后归一化，折叠重复行；
3. `classify` 用正则识别 error / exception / traceback / failed 等关键行；
4. `select` 选出头 N 行 + 全部关键行 + 尾 N 行；
5. `enforce_budget` 强制字符上限，超了就从中间行开始裁；
6. `build_anchors` 给被删的非空行编号 A01/A02…；
7. 输出 `CompactionResult`，带文本、锚点、统计和审计事件。

这里有个关键取舍：**关键行即使超预算也优先保留**。压缩的目的是省 token，不是藏错误。
另一处是锚点——它让「压缩不丢信息」这句话有据可查，想要原文用 `expand('A01')` 就能取回。

## 关键实现要点

核心压缩逻辑（简化）：

```python
def compact(self, text, budget):
    lines = self.split_lines(text)
    deduped_lines, deduped = self.dedupe(lines)
    critical_idx = [p for p, (_, line) in enumerate(deduped_lines)
                    if self.is_critical(line)]
    selected = set(range(min(budget.head_lines, len(deduped_lines))))
    selected |= set(range(max(0, len(deduped_lines) - budget.tail_lines),
                          len(deduped_lines)))
    selected |= set(critical_idx)          # 关键行强制保留
    kept = sorted(selected)
    anchors = [Anchor(f"A{len(anchors)+1:02d}", line_no, line.strip())
               for pos in dropped_positions ...]
    rendered, truncated = self._render(deduped_lines, kept, anchors, budget)
    return CompactionResult(..., text=rendered, anchors=anchors)
```

设计取舍：不用 LLM 做语义摘要，因为摘要会「幻觉掉」细节且不可复现；
纯规则虽然笨，但每次输出完全一致，能写进单测，适合放在 Agent 循环的关键路径上。
预算 `Budget` 是硬约束——我用 120/300/800 三档上限各跑了一遍，输出都没有越界。

## 运行效果

内置 demo 用 42 行模拟日志（中间夹了一条 ERROR 和一段 Traceback）实测：

```
原始 1931 字符 / 42 行
压缩后 503 字符 / 保留 17 行, 压缩比 3.84x
去重 0 行, 关键行保留 13, 锚点 25 个
--- 回查 A01 ---
2026-12-09 10:00:05 INFO step 5 ok, cache hit
Ran 17 tests ... OK
```

ERROR 和 Traceback 都在压缩结果里，25 个被删行都能通过锚点回查。
截图见 `assets/tool-output-compactor/01-tests.png` 和 `02-demo.png`。

## 与参考项目的差距

context-mode 面向的是通用上下文压缩，细节未完全公开；我这个版本只处理「工具输出」这一个入口，
不做语义级摘要、不跨多次工具调用全局去重。它的定位很明确：模型调用前的最后一道确定性压缩闸门。

## 源码仓库链接

https://github.com/myzhgjb/tool-output-compactor

## 小结

上下文工程里最容易被忽视的不是「怎么塞进去」，而是「塞之前先剪掉什么」。
这个 374 行的模块证明了：不靠模型，也能把工具输出压缩 3.8 倍且错误零丢失。
下一步可以把它接进真实的 Agent 循环，统计 token 节省对成本和准确率的影响。
