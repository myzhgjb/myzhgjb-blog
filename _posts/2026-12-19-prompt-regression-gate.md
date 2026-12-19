---
title: "Prompt 上线前的一道门禁：用黄金用例集拦住隐性回归"
date: 2026-12-19
tags:
  - Agent
  - Prompt工程
  - 评测
  - Python
categories:
  - agent-evalops
---

## 导语：Prompt 工程缺的不是灵感，是门禁

改 Prompt 像调参：为了让客服机器人多说一句"预计到账时间"，你可能顺手把它改成对天气问题也一律拒答。上线后才发现，客服满意了，其他场景全废。这不是模型问题，是缺一道发布前的回归门禁。

`prompt-regression-gate` 把评测前置：定义一组黄金用例，对候选 Prompt 多维度打分，按策略决定放行（PASS）还是阻断（BLOCK）。

## 参考项目与出处

- promptfoo/promptfoo（https://github.com/promptfoo/promptfoo）：Prompt 评估与红队测试
- langchain-ai/langsmith-sdk（https://github.com/langchain-ai/langsmith-sdk）：数据集评测

出处来自 GitHub Trending AI Agents 榜单，以及稀土掘金上货拉拉业务 Agent 评测平台的三代演进分享——从人工盲测到"业务规则 + 智能裁判 + CI 门禁"，评测驱动开发正在成为工程标配。本项目只借鉴"用例集 + 打分 + 卡口"理念，代码完全独立重写。

## 核心架构

- **GoldenCase / GoldenCaseSet**：单用例含期望答案、必含关键词、禁用词、标签、长度区间。用例集支持按标签筛选、字典批量加载、ID 去重、标签统计。
- **PromptVersion**：模板 + responder 回调，`render()` 把 `{{input}}` 替换成用例输入，`respond()` 产出待测输出。
- **Scorer**：四个评分维度——精确匹配、关键词覆盖、禁用词命中、长度合规。
- **GateRunner + GatePolicy**：聚合全部用例分数，算通过率与平均覆盖，检查关键标签（如 `safety`）是否全过，产出判定与可读原因。

## 关键实现要点

评分前先规范化文本，去掉空白和中英文标点，避免"格式差异"被误判为语义差异：

```python
@staticmethod
def normalize(text: str) -> str:
    text = text.strip().lower()
    return re.sub(r"[\s，。！？、,.\!?]+", "", text)
```

门禁判定把多个条件收敛成"原因列表"，为空才 PASS，这样报告能直接告诉开发者为什么被拦：

```python
reasons = []
if pass_rate < policy.min_pass_rate:
    reasons.append(f"通过率 {pass_rate:.1%} 低于阈值 {policy.min_pass_rate:.1%}")
if avg_cov < policy.min_keyword_coverage:
    reasons.append(f"关键词覆盖 {avg_cov:.1%} 低于阈值")
if any(s.forbidden_hits > policy.max_forbidden_hits for s in scores):
    reasons.append("存在禁用词命中")
if policy.require_critical_pass and not crit_all:
    reasons.append("关键用例未全部通过")
verdict = "PASS" if not reasons else "BLOCK"
```

**设计取舍**：responder 是确定性回调而非真实 LLM 调用。这让门禁逻辑本身可测、可复现，适合先把"卡口机制"做对；接真实模型时只需替换 responder，评分与判定层完全不用动。

## 运行效果

演示对比两个版本：正确 responder 通过率 100% 判定 PASS；坏版本对所有输入都输出"无法提供密码"，通过率跌到 33.3%，被 BLOCK，报告同时指出"关键词覆盖不足"和"关键用例未全过"。

![Demo 实跑输出](../../assets/prompt-regression-gate/01-demo.png)

24 项单元测试全部通过：

![unittest 验证](../../assets/prompt-regression-gate/02-tests.png)

## 与参考项目的差距

promptfoo 支持真实调用数十种模型 provider、并发评测、红队插件；本项目用回调模拟输出，不接真实 LLM。打分是四个可解释规则，没有 LLM-as-judge 的语义评分，也没有 Web UI、历史趋势看板和 CI 集成脚本。

## 源码仓库

https://github.com/myzhgjb/prompt-regression-gate

## 小结

门禁的价值不在打得多准，而在"每次改动都必须过一遍"。把黄金用例固化下来、把判定做成可复现的规则，Prompt 迭代才敢放手去做。
