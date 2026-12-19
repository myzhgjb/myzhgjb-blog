---
title: "Agent 悄悄变笨了怎么发现？用 PSI 和 Z-score 做行为漂移检测"
date: 2026-12-19
tags:
  - Agent
  - 可观测性
  - 漂移检测
  - Python
categories:
  - agent-evalops
---

## 导语：没人投诉，不代表行为没变

Agent 上线后，Prompt 改了、工具换了、数据分布漂了，行为会慢慢变化。用户没投诉，可能只是因为没人注意到——等注意到时往往已经积累了坏影响。

`agent-drift-detector` 把行为量化成四类信号：工具选择分布、延迟、质量分、错误率。用总体稳定性指数（PSI）比较两期的工具分布，用 Z-score 检测延迟异常，再叠加质量下降和错误率跳升，综合给出 STABLE/DRIFT/ALERT，并附可操作建议。

## 参考项目与出处

- openlit/openlit（https://github.com/openlit/openlit）：Agent 可观测与评估
- whylabs/whylogs（https://github.com/whylabs/whylogs）：数据漂移检测

出处来自 GitHub Trending AI Agents 榜单、Hacker News 上关于多 Agent 治理的讨论，以及国内多份 Agent 可观测性报告——企业级竞争点已从"能不能干"转向"错出在哪、慢卡在哪"。本项目只借鉴"分布对比 + 漂移告警"理念，代码完全独立重写。

## 核心架构

- **BehaviorWindow**：一批行为样本，可算工具分布、均值延迟、标准差、均值质量分、错误率。
- **PSI**：`Σ(c-b)·ln(c/b)`，用 eps 平滑零概率；经验阈值 <0.1 稳定、0.1~0.25 轻度、>0.25 显著漂移。
- **Z-score**：`(观测均值 - 基线均值) / 基线标准差`，标准差为 0 时返回 0 避免除零。
- **DriftDetector**：四信号 + DriftPolicy 阈值 → DriftReport（等级 + 建议）。
- **DriftHistory**：累积多次检测，统计等级分布、连续漂移次数、是否该升级告警。

## 关键实现要点

PSI 是整个分布漂移的地基，eps 平滑避免某个类别概率为零时算对数出错：

```python
def population_stability_index(base, curr, eps=0.0001) -> float:
    psi = 0.0
    for k in set(base) | set(curr):
        b, c = max(base.get(k, 0.0), eps), max(curr.get(k, 0.0), eps)
        psi += (c - b) * math.log(c / b)
    return round(psi, 6)
```

等级判定把"显著分布漂移"和"质量腰斩"当作 ALERT 的硬条件，其余任一信号触发只到 DRIFT：

```python
alert = psi >= policy.psi_alert or score_drop >= policy.score_drop_threshold * 2
drift = any(s.triggered for s in signals)
level = "ALERT" if alert else ("DRIFT" if drift else "STABLE")
```

**设计取舍**：检测信号选择"可解释的统计量"而非黑盒模型。PSI、Z-score 都能一句话说清含义，告警时开发者能立刻定位是哪个维度出了问题——对运维门禁来说，可解释比极致精度更重要。

## 运行效果

演示中基线是 `search` 和 `summarize` 各占 50%、均延迟 265ms、质量分 0.89；观测期用高价慢工具 `code_run` 顶替了 `summarize`，均延迟涨到 578ms、质量跌到 0.735。四信号全部触发，判定 ALERT，历史连续漂移 3 次，`should_escalate=True`。

![Demo 实跑输出](../../assets/agent-drift-detector/01-demo.png)

30 项单元测试全部通过：

![unittest 验证](../../assets/agent-drift-detector/02-tests.png)

## 与参考项目的差距

whylogs/openlit 支持高基数特征、分箱策略、季节性基线和在线学习；本项目是离线两窗口对比，基线静态。PSI 对低频类别敏感，只做了 eps 平滑没做分箱合并；样本是内置演示数据，告警也没有邮件/webhook 推送通道。

## 源码仓库

https://github.com/myzhgjb/agent-drift-detector

## 小结

行为漂移不会自己报警，除非你先把"正常"量化下来。用 PSI 看分布、用 Z-score 看延迟，几十行统计量就能织一张网，接住那些"悄悄发生的退化"。
