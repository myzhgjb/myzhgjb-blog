---
title: "自改进 Agent 也需要回归门禁：技能版本精炼与自动回滚"
date: 2027-01-02
tags: [agent, self-improving, regression, python, 技能演化]
categories: [42-agent-runtime-primitives]
---

# 自改进 Agent 也需要回归门禁：技能版本精炼与自动回滚

## 导语

「越用越懂你」是自改进 Agent 最有吸引力的卖点：从完成的任务里沉淀技能，在后续使用中不断修正。但如果没有版本管理和回归验证，一次基于少量失败样本做出的「优化」很可能让原本稳定的核心流程退化，而且覆盖之后连回退都找不到旧版本。

`skill-regression-refiner` 把自我改进改造成可审计的工程闭环：技能按版本保存步骤序列，执行反馈按加权用例记录，系统按失败类型的加权频次自动合成修补步骤生成候选版，再与当前基线做回归对照；只有无回归且提升超过阈值才晋升，出现回归则阻止晋升或回滚。纯 Python 标准库实现。

## 参考项目与出处

- **NousResearch/hermes-agent**（MIT 许可自改进 Agent，内置学习循环：从完成任务中写技能、在使用中精炼技能、维护 Agent 记忆并检索历史对话）：https://github.com/NousResearch/hermes-agent
- 出处：AgentScout 开源 Agent 框架目录（2027-01-01 更新）：https://agentscouthq.com/s/open-source-ai-agent-frameworks.html

Hermes 覆盖完整的技能生成、记忆与多平台网关；本项目只重写「已有技能的反馈驱动精炼 + 回归门禁」这一段，不照抄其架构。

## 核心架构

- **SkillVersion / SkillStep**：技能版本由有序步骤组成，记录 parent_version 与创建 tick，形成可追溯的演化链。
- **EvalCase / Feedback**：用例带权重（核心用例权重更高），反馈记录版本、用例、成功标志、耗时、成本、失败类型。
- **SkillRegistry.metrics()**：按版本聚合成功率、平均耗时、平均成本、失败分布与覆盖用例数。
- **refine_from_failures()**：按 `FAILURE_WEIGHT` 给失败类型加权（如 permission_denied=5、schema_error=4、timeout=3、format_error=2），从 `FAILURE_FIXES` 映射中挑出高频且尚未存在的修补步骤，发布候选版本。
- **run_regression() / apply_decision()**：对比候选版与基线版的共同用例，输出回归项、改进项、加权分差与决策（promote / keep_baseline / rollback），并写入可导出的历史审计。

## 关键实现要点

自动化修正最容易犯的错是「头痛医头、只看失败数」。这里用加权分差代替简单成功率，并对回归零容忍倾向：

```python
if regressions:
    decision = "rollback" if len(regressions) > len(improvements) else "keep_baseline"
elif delta >= self.promote_threshold:
    decision = "promote"
else:
    decision = "keep_baseline"
```

只要出现核心用例回归，无论平均成功率涨了多少，都不会直接晋升；回归多于改进时甚至主动回滚到 parent_version。修补步骤的去重靠 `existing = set(base.step_names())`，避免每轮反馈反复叠加同一条「参数前置校验」。

`FAILURE_FIXES` 目前覆盖五类结构化失败：`schema_error → 参数前置校验`、`timeout → 超时退避重试`、`permission_denied → 权限预检`、`format_error → 输出契约规范化`、`stale_context → 上下文刷新`。映射是显式、可解释的，而不是让模型自由改写提示词——这是为了把「自改进」放在可测试的文本边界内。

## 运行效果

执行 `python src/skill_refiner.py` 的真实输出节选：

```
=== skill-regression-refiner · 真实运行 ===
v1 步骤=['读取告警', '查询日志', '给出结论'] 指标={'v': 1, 'runs': 4, 'success': '1/4', 'rate': 0.25, ...}
自动生成 v2 新增步骤=['权限预检', '参数前置校验', '超时退避重试']
v2 回归: {'score_delta': 0.364, 'regressions': [], 'decision': 'promote', ...} -> 当前生效 v 2
二次精炼 v3 新增步骤=['上下文刷新']
v4 回归: {'score_delta': -0.545, 'regressions': ['C1(format_error)', 'C2(schema_error)'], 'decision': 'rollback', ...} -> 当前生效 v 3
最终步骤: ['读取告警', '查询日志', '给出结论', '权限预检', '参数前置校验', '超时退避重试', '上下文刷新']
历史审计行数: 11
运行摘要: {"skills": 1, "versions": 4, "cases": 4, "feedback": 16, "history": 11, "active": {"api-incident-triage": 3}}
```

演示完整走通了 v1 低成功率 → v2/v3 自动精炼晋升 → v4 过度收紧门禁导致核心用例回归并自动回滚。15 项 unittest 全部通过。

![真实运行输出](../assets/skill-regression-refiner/01-demo-output.png)

![单元测试结果](../assets/skill-regression-refiner/02-unittest-result.png)

### 设计取舍与边界条件

有几个工程约束决定了这套机制能用在什么地方。第一，`run_regression()` 只比较候选版与基线版共同出现的用例，避免「各自挑擅长的题」造成分数虚高；因此上线新用例时至少要同时在两版各跑一次，否则会被排除在对照之外。第二，加权分差用用例权重归一化，`C1` 这样的核心用例权重 2.0，一次回归的代价比边缘用例更大，这与真实业务的故障成本更接近。第三，修补步骤来自预定义映射而非模型自由改写文本，好处是每次变更可解释、可 diff、可回滚；代价是只能覆盖已知失败类型，遇到未知故障需要人工往 `FAILURE_FIXES` 里补充映射。第四，`min_runs_per_case` 字段在构造器中保留为配置项，当前默认单条反馈即可进入对照，如果任务噪声大，应提高到每用例多次采样再决策。第五，`rollback` 依赖 `parent_version` 指向的有效版本，手工发布版本时若不填 parent_version，回滚会落到 v1，这是刻意保守的选择：宁可退到最原始的已知版本，也不要猜一个「也许没问题」的中间版。

## 与参考项目的差距

Hermes 能从自然语言任务轨迹里生成与修订技能文本，带有跨会话记忆与聊天网关；本项目不做 LLM 调用、不做轨迹语义抽取，修补步骤来自预定义的失败类型映射，因而更适合结构化的工具流程而非开放式写作技能。优势是把「自我改进」变成带版本、带用例权重、带回滚门禁的可审计过程，每次晋升都能回答「依据哪些用例、修掉了哪类失败、有没有伤到别处」。

## 源码仓库链接

https://github.com/myzhgjb/skill-regression-refiner

## 小结

自改进与稳定性并不冲突，缺的只是版本和回归两件基础设施。把技能当成代码来管理——有版本号、有测试集、有晋升门禁、有回滚路径——Agent 才敢在真实任务里持续演化，而不是每次改完都靠运气。
