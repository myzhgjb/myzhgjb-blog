---
title: "给 Agent 技能库装个规划器：匹配、依赖展开、预算裁剪一次做完"
date: 2026-12-10
tags:
  - Agent
  - 技能编排
  - 规划
  - Python
categories:
  - agent-orchestration
---

# 给 Agent 技能库装个规划器：匹配、依赖展开、预算裁剪一次做完

Agent 技能一多，「该用哪几个技能、什么顺序、预算够不够」就成了新问题。今天这个项目把技能库变成一张可规划的图谱：输入任务文本，输出一份确定性执行计划。全程不调用大模型，结果可复现、可审计。

## 参考项目与出处

参考 **obra/superpowers**（https://github.com/obra/superpowers），GitHub Trending 上持续在榜的 Agent 技能框架，用可组合 Skill + TDD + 子 Agent 评审驱动软件开发。它是完整方法论，我只抽离「技能匹配 → 依赖规划 → 预算裁剪」这一层重写。出处：GitHub Trending / Hacker News 的 Agent 技能框架讨论。

## 核心架构

**Skill 数据模型**：每个技能有 name / description / tags / cost / value / requires / tier 七个字段。cost 是相对执行成本，value 是相对价值，requires 声明前置技能名。用 frozen dataclass 保证注册后不可变。

**match 打分**：中文按单字、英文按词切分（正则 `[a-z0-9]+|[\u4e00-\u9fff]`），得分 = 标签命中×3 + 描述命中×1 + 名称命中×2。这里踩过一个坑：最初用 `[a-z0-9]+` 只匹配英文，中文标签全部命中失败，测试直接挂了。中文场景必须单独处理分词。

**expand 依赖展开**：选中技能时强制带入全部前置技能，用 Kahn 拓扑排序，同层按名字排序保证确定性。循环依赖直接抛错。

**plan 规划流水线**：四步：阈值过滤 → 依赖展开 → 0/1 背包在预算内最大化价值 → 按档位分层重排。背包用 cost 做状态维度，dp[cost] 存 (总价值, 技能元组)。

**档位排序**：thorough 按价值降序、economy 按成本升序、balanced 按价值/成本比。排序按依赖深度分层进行，保证前置技能仍在前。

**审计事件**：每次规划写 plan.start / match.done / expand.done / budget.done / plan.done 事件，时钟可注入，便于事后对账。

## 关键实现要点

```python
def _knapsack(self, names: list[str], budget: int, mode: str) -> set[str]:
    # dp[cost] = (总价值, 已选技能元组)
    dp = {0: (0, ())}
    for name in names:
        skill = self.get(name)
        if skill.cost > budget:
            continue
        nxt = dict(dp)
        for cost, (value, chosen) in dp.items():
            nc = cost + skill.cost
            if nc > budget:
                continue
            candidate = (value + skill.value, chosen + (name,))
            cur = nxt.get(nc, (-1, ()))
            if candidate[0] > cur[0] or (
                candidate[0] == cur[0] and mode == "economy"
                and len(candidate[1]) < len(cur[1])
            ):
                nxt[nc] = candidate
        dp = nxt
    best_cost = max(dp, key=lambda c: (dp[c][0], -c))
    return set(dp[best_cost][1])
```

背包这里有个设计取舍：依赖不进背包约束，而是在 expand 阶段就强制展开。这样背包只需要处理「选哪些根技能」，不用处理「选了 A 必须选 B」的复杂约束，代码简单很多，代价是可能为了带一个高价值技能而被迫纳入低价值前置——这在依赖图不深时是可接受的。

## 运行效果

本地实测 `python -m unittest discover -s tests`：28 项测试全部通过。`python src/skill_graph.py --demo` 输出两种场景：场景1 依赖链展开（预算7）选出 brainstorm→quick-lint→write-plan→tdd，成本7价值14；场景2 同层技能排序，thorough 顺序是 deep-audit→broad-scan→quick-lint（按价值），economy 是 quick-lint→deep-audit→broad-scan（按成本），档位差异真实显现。

![单元测试截图](assets/skill-graph-planner/01-tests.png)

![运行演示截图](assets/skill-graph-planner/02-demo.png)

上面两张图是本地真实运行截图：第一张是 unittest 输出，第二张是 `--demo` 演示输出。

## 与参考项目的差距

superpowers 覆盖 brainstorming、git worktree、TDD、子 Agent 评审、跨 harness 适配等完整方法论；本项目只做技能规划这一层，不含大模型调用、不含真实技能执行，价值/成本权重是人工设定的确定性启发式，没有学习进化能力。

## 源码仓库

https://github.com/myzhgjb/skill-graph-planner

## 小结

这个项目把 Agent 能力的一个切面做成独立、可验证的模块。纯 Python 标准库、零第三方依赖、Windows 上 PATH 里的 Python 3.13 直接可跑。如果你在搭自己的 Agent 系统，希望这层实现能帮你把「看起来很神秘」的部分拆清楚。

---

MIT License © 2026 myzhgjb
