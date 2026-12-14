---
title: "从执行轨迹里结晶技能：让 Agent 不再从零开始"
date: 2026-12-14
tags:
  - Agent
  - 技能学习
  - 轨迹挖掘
  - Python
categories:
  - agent-governance
---

## 导语：重复踩过的坑应该变成技能

一个 Agent 每周做几十次"生成销售报表"，每次都重新探索"查数据 → 清洗 → 画图"这套流程，既慢又容易漏步。人会把重复成功的做法沉淀成 SOP，Agent 也应该能把历史执行轨迹里反复出现的成功模式，结晶成可复用技能，下次直接匹配调用。

`skill-crystallizer` 做的就是这件事：把多条轨迹按任务聚类，挖掘高频动作序列，生成带"触发条件/步骤/置信度"的技能，并导出 `SKILLS.md`。

## 参考项目与出处

灵感来自 Hacker News 上的 [Dreamer: Make any coding agent self-evolving, across the whole team](https://news.ycombinator.com/item?id=48025774)（github.com/luml-ai/dreamer）。它的思路是：Agent 命中上下文盲区时通过 MCP 提交短记忆，定时任务把一批短记忆 "dream" 成长期记忆并更新 AGENTS.md 和 skills，再推送到 git 回喂给 Agent，形成自进化闭环。我保留了"轨迹 → 技能"这条主线，用 Python 标准库重写成聚焦蒸馏的独立项目。

## 核心架构

代码在 `src/skill_crystallizer.py`（302 行），核心五块：

1. **Step / Trajectory**：`Step(action, target, ok)` 表示一步动作，`Trajectory(task, steps, success)` 表示一条轨迹。
2. **TrajectoryStore**：轨迹仓库，按任务 token 集合签名聚类；`success_only()` 只返回全部步骤成功的轨迹。
3. **PatternMiner**：把每步的动作签名 `action:target` 连成序列，统计 n-gram 频率，`min_support` 阈值以上才算高频。
4. **Crystallizer**：把高频序列转成 `Skill`，置信度 = 支持数 / 该类轨迹数；提供去重、匹配、衰减、版本快照、Markdown 导出。
5. **Skill**：`name + trigger + steps + confidence + uses`，`to_markdown()` 直接产出可读文档。

## 关键实现要点

第一个设计取舍：**只用成功轨迹蒸馏**。失败轨迹里也有高频模式，但那是错误做法，固化下去会传播 bug：

```python
def success_only(self):
    return [t for t in self.items
            if t.success and all(s.ok for s in t.steps)]
```

第二个是动作序列指纹。用 n-gram 支持"部分重合"，比要求整条轨迹完全一致更宽容：

```python
def shingles(seq, n=2):
    return ["|".join(seq[i:i+n]) for i in range(len(seq)-n+1)]
```

置信度定义为 `support / 该类轨迹数`，而不是简单的绝对次数。这样"10 条里出现 9 次"的技能（置信 0.9）会排在"100 条里出现 20 次"的技能（置信 0.2）前面——鼓励稳定复用的模式，而不是偶然高频。

`match()` 方法把新任务的 token 与技能触发条件的 token 做集合重合，再乘置信度排序，实现"遇到同类任务自动推荐技能"。`decay()` 让长期不用的技能置信度逐步衰减，避免技能库无限膨胀。

## 运行效果

16 项单元测试全过，`--demo` 真实输出：

```text
[1] 轨迹统计
  总轨迹=6  成功轨迹=5
[2] 结晶出的技能
  技能·售·成·报  置信=1.00  支持=3
    步骤：query:sales -> clean:csv
  技能·web·务·服  置信=1.00  支持=2
    步骤：build:docker -> push:registry
[4] 技能匹配：给定一个新任务
  技能·售·成·报  匹配度=0.727
[5] 版本快照
  快照版本=1  技能数=2
```

![单元测试结果](../assets/skill-crystallizer/01-tests.png)

![运行演示](../assets/skill-crystallizer/02-demo.png)

## 与参考项目的差距

Dreamer 是完整框架：MCP 提交、团队级轨迹聚合、真实更新 AGENTS.md/skills 并 git 回写，形成闭环。本项目是进程内最小实现——轨迹由代码构造、不接 MCP、不做持久化和 git 回写，置信度是确定性统计而非 LLM 评估。定位为"蒸馏机制"的可运行教学样本。

## 源码仓库链接

https://github.com/myzhgjb/skill-crystallizer

## 小结

技能沉淀的本质是"从成功经验里提取稳定模式"。把成功轨迹聚类、挖高频序列、用相对支持度算置信度，再配上匹配和衰减，就能让 Agent 的经验可复用、可淘汰。这个模式很轻，但抓住了自进化系统里最关键的一环。

**许可**：MIT License。
