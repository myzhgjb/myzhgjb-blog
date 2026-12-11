---
title: "Agent 生成的计划靠谱吗？执行前先做 DAG 校验和前置条件验证"
date: 2026-12-11
tags:
  - Agent
  - 规划
  - DAG
  - Python
categories:
  - agent-reliability-engineering
---

# Agent 生成的计划靠谱吗？执行前先做 DAG 校验和前置条件验证

Agent 做多步规划（planning）时，生成的计划可能暗藏致命缺陷：步骤间成环、依赖不存在的步骤、产物被重复定义，或者在条件根本不具备时贸然执行破坏性操作。plan-verifier 聚焦「执行前的双重校验」：静态校验计划 DAG 的结构合法性（环、悬空依赖、不可达、产物冲突），运行时按拓扑序验证每步的前置条件是否满足，不满足就阻塞而非执行。特别适合部署、数据迁移这类高风险场景。纯标准库实现，零依赖。

## 参考项目与出处

参考 **crewAIInc/crewAI**（https://github.com/crewAIInc/crewAI），角色分工型多 Agent 自动化框架，提供 Crew（自主协作）和 Flow（事件驱动确定性工作流）两种范式。我从它身上汲取的是「确定性工作流需要显式结构与校验」这个理念——自主协作适合探索，但关键流程必须是可验证的确定性结构。出处：GitHub Trending、Agent 设计模式全景图（腾讯云开发者社区）、CSDN 上的 Agent 开发核心链路讨论。本项目完全重写为零依赖的计划校验单点组件。

## 核心架构

```
Plan → PlanValidator(静态) → List[Issue]
     → PlanExecutor(运行时) → 执行日志 + 步骤状态 + 最终产物
     → PlanAnalyzer(分析) → 并行层级 / 关键路径 / 序列化
```

**PlanValidator** 做五类静态校验：重复 ID、悬空依赖、自依赖、环检测、不可达步骤、产物冲突。环检测用 DFS 三色标记法（白/灰/黑），遇到灰色节点就是环，记录完整环路径。

**PlanExecutor** 用 Kahn 算法算拓扑序（入度队列），保证依赖顺序。运行时对每一步检查两件事：依赖步骤是否都 DONE、前置产物（requires）是否都在产物集合里。任一不满足就标记 BLOCKED 并跳过，绝不强行执行。

## 关键实现要点

调试可达性检测时踩了个概念坑：一开始把「终点」（不被任何步骤依赖的节点）当成了「入口」，结果合规计划被误报「从入口不可达」。后来理清楚——入口是入度为 0（没有任何前置依赖）的步骤，从入口沿「依赖我的步骤」方向遍历才能覆盖所有下游。修正后合规计划校验干净通过。这类 bug 提醒我，DAG 的方向语义必须写清楚，否则很容易把根和叶搞反。

不可达检测的真实价值在孤立子图：比如一组步骤形成了一个环，与入口子图完全不连通，这些步骤从入口永远到不了。代码把它们标为 UNREACHABLE 告警。

```python
def _roots(self, plan):
    # 入口 = 没有任何前置依赖的步骤
    return [s.id for s in plan.steps if not s.depends_on]
```

`PlanAnalyzer` 补上两个实用分析：`parallel_groups()` 按拓扑层级分组，同层步骤可并行执行；`critical_path()` 从终点回溯最长依赖链。还有 `to_dict()` / `from_dict()` 做计划序列化往返，方便把计划存起来或跨进程传输。

## 运行效果

四组场景演示：

```
--- 场景 1: 校验合规计划 ---
  校验通过: 无结构问题
  拓扑序: checkout -> build -> test -> deploy
--- 场景 2: 执行合规计划 ---
[DONE]    checkout (拉取代码): 完成, 产出 ['source']
[DONE]    build (构建镜像): 完成, 产出 ['image']
[DONE]    test (运行测试): 完成, 产出 ['test_report']
[DONE]    deploy (部署生产): 完成, 产出 ['deployed']
完成 4 步, 阻塞 0 步
--- 场景 3: 校验坏计划 (环 + 悬空依赖) ---
  [ERROR  ] DANGLING_DEP: 步骤 d 依赖不存在的步骤 ghost
  [ERROR  ] CYCLE: 检测到环: a -> c -> b -> a
--- 场景 4: 前置条件缺失导致阻塞 ---
[DONE]    init (初始化): 完成, 产出 ['cfg']
[BLOCKED] apply (应用配置): 缺少前置产物 secret
```

![demo 运行输出](../../assets/plan-verifier/01-demo-output.png)

单元测试 25 项全部通过，覆盖环检测、悬空依赖、产物冲突、可达性、拓扑序、前置条件阻塞、关键路径、序列化往返。

![测试结果](../../assets/plan-verifier/02-test-result.png)

## 与参考项目的差距

CrewAI 是完整的多 Agent 自动化框架，支持角色定义、任务分工、Flow 事件驱动、人工输入与 checkpoint。本项目刻意做减法：只校验不编排，不涉及角色分配或 LLM 调用；执行状态在内存无持久化；前置条件只检查产物集合，不支持复杂布尔表达式。适合做 Agent 计划校验的教学样例或高风险操作的安全前置门禁。

## 源码仓库链接

https://github.com/myzhgjb/plan-verifier

## 小结

信任 Agent 的计划之前，先验证它。结构问题在执行前一次性查出，前置条件在执行时逐步确认——这种「静态 + 动态」双重校验，是把 Agent 从「能跑」推进到「敢用于生产」的关键一步。305 行标准库代码，跑通即用。

**许可证**：MIT License.
