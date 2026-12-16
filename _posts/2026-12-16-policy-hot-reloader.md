---
title: "给 Agent 装护栏，还要能热更新：策略引擎的实现"
date: 2026-12-16
tags:
  - Agent
  - 安全护栏
  - 策略引擎
  - Python
categories:
  - agent-control-plane
---

## 导语：规则要改，服务不能停

给 Agent 加安全护栏时，规则需要随业务调整——今天允许删除单条记录，明天可能要禁止全量删除。如果每次改规则都重启服务，代价太高。策略即代码 + 热重载让规则在不中断进程的情况下原子替换，还能追溯到版本。`policy-hot-reloader` 是我的零依赖实现。

## 参考项目与出处

- **openai/openai-agents-python**（https://github.com/openai/openai-agents-python）——OpenAI Agents SDK 的 Guardrails 输入/输出安全校验。
- **crewAIInc/crewAI**（https://github.com/crewAIInc/crewAI）——Agent guardrail 机制。
- **open-policy-agent/opa**（https://github.com/open-policy-agent/opa）——策略即代码的代表，声明式规则评估。

来源为 CSDN AI Agent 社区、腾讯云开发者社区与 GitHub。我借鉴「声明式规则 + 决策评估」的理念，用 Python 独立重写。

## 核心架构

三层结构。`Condition` 是一条条件，对字段取值做比较，支持 eq/ne/contains/matches/in/gt/lt/exists 八种操作，字段路径支持点号嵌套（如 `params.user.role`）。`Rule` 组合多条条件 + 一个决策（allow/deny/ask/rate_limit）+ 优先级。`PolicyEngine` 是主引擎，负责热加载、评估、审计。

`reload(spec)` 做原子替换：先完整解析所有规则、校验 id 唯一性，全部成功后才一次性切换 `_rules`、`_rate_limits`、`_default`，版本递增并写审计日志。解析失败不污染当前版本——这个「先解析后切换」的顺序是热重载正确性的核心。

`evaluate(action, params, context)` 构造上下文对象，按优先级遍历规则，首个命中的规则决定决策。限流规则特殊：命中后先过固定时间窗计数器，超限才返回 RATE_LIMIT，否则继续评估后续规则，避免误放行。

## 关键实现要点

并发安全用 `threading.RLock`。评估时可能触发限流计数修改，加载时替换规则引用，两者必须互斥，否则会出现「规则已换但计数还是旧的」这类竞态。

规则解析和规则使用是分离的：`_parse_condition` / `_parse_rule` 只负责把 dict 声明转成对象，`matches()` 才做实际评估。这让 `validate_rule()` 可以复用解析逻辑做预校验，而不修改引擎状态。

demo 里有个很直观的对比。v1 策略禁止 drop_table、删除操作需确认、导出操作限流 2 次；v2 热重载后移除了「需确认」规则，新增「禁止全量删除」。实测输出显示 `delete_all` 在 v1 下走默认 allow，热重载到 v2 后变成 deny——同一进程、不重启，策略即时生效。

```python
spec["rules"] = [r for r in spec["rules"] if r["id"] != "ask-on-delete"]
spec["rules"].append({
    "id": "deny-delete-all", "decision": "deny", "priority": 80,
    "conditions": [{"field": "action", "op": "eq", "value": "delete_all"}],
})
```

## 运行效果

demo 先加载 v1，评估七种调用：drop_table 被 deny、delete_user 未确认被 ask、确认后 allow、导出第三次触发 rate_limit。然后热重载到 v2，delete_all 从 allow 变 deny。审计日志记录两次 reload 的版本与规则数。

![demo 实跑输出](../../assets/policy-hot-reloader/01-demo.png)

19 项单测覆盖条件操作、嵌套字段、优先级顺序、限流、热重载决策变化、禁用规则、默认拒绝、审计日志、规则校验、导出等。

![unittest 验证](../../assets/policy-hot-reloader/02-tests.png)

## 与参考项目的差距

OPA 用 Rego 语言支持复杂逻辑与数据连接，本项目只支持声明式条件，表达能力有限。OpenAI Guardrails 深度集成 LLM 输入输出与模型判官，本项目只做结构化规则。没有策略持久化——重启后规则丢失；热重载是进程内替换，无分布式同步。`ask` 决策只返回信号，不含人工审批交互。未来可加规则文件监听、Rego 兼容层与审批工作流。

## 源码仓库链接

https://github.com/myzhgjb/policy-hot-reloader

## 小结

护栏不该是硬编码的 if-else。把规则声明化、把加载原子化、把评估与审计分离，策略就从散落的代码变成了可版本化、可追溯的资产。这个实现用 330 行代码把热重载护栏讲透了。
