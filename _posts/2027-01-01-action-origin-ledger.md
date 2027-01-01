---
title: "共享 Action 的调用来源怎么记？action-origin-ledger 实战"
date: 2027-01-01
tags: [AI Agent, 来源溯源, 权限门禁, Python]
categories: 41-agent-harness-and-state
---

## 导语

一个企业里，同一个业务动作往往同时被多种入口触发：Agent 通过工具调用更新客户记录，前端页面直接点按钮更新，MCP 服务把动作暴露给外部助手，定时任务在凌晨批量同步，A2A 协议则让另一个 Agent 远程发起请求。多数 Agent 框架把注意力放在「模型决定调用哪个工具」，却很少把「这次调用究竟从哪条入口进来、由谁发起、出于什么理由」当成一等公民。结果是审计只能看到一串函数调用，越权发生时无法判断是提示注入、外部客户端还是内部自动化造成的。

`action-origin-ledger` 解决这个问题的方式很直接：把业务 Action 收进唯一注册表，所有入口都必须经过同一个来源门禁，成功与拒绝都进溯源账本。项目用纯 Python 标准库实现，零第三方依赖，Windows 上 PATH 里的 Python 3.13 可直接运行。

## 参考项目与出处

- **BuilderIO/agent-native**：https://github.com/BuilderIO/agent-native 。它用 TypeScript 把 UI、Agent 工具、共享数据与自动化放进同一个应用框架，源码中的 `ActionCaller` 显式区分 tool、http、frontend、cli、mcp、a2a、automation 等调用来源。
- 社区解读（稀土掘金「每天一个开源项目#106 Agent-Native：5.4K 星的 Agent 应用框架」）：https://juejin.cn/post/7687547094714548278

本项目不是照搬它的应用框架，而是抽取「显式调用来源」这一设计思想，重写为一个聚焦溯源与权限裁决的独立管线。

## 核心架构

系统由四个层次组成。

**ActionSpec** 是业务动作的声明：处理函数、允许来源集合、风险等级（low/medium/high）、必填字段与字段类型契约。注册时校验名称格式与来源合法性，重复注册直接报错，避免两个模块悄悄覆盖同一动作。

**OriginPolicy** 按来源配置最大风险、需要填写理由的风险阈值、滑动窗口限流（次数 / 秒）与主体白名单。例如 `cli` 允许 high 风险但只认 `ops-bot` 和 `admin`，而 `http` 的上限是 medium。

**ActionOriginLedger** 是唯一执行入口 `invoke()`。判定顺序被固定下来：来源识别 → Action 查找 → 来源许可 → 风险上限 → 主体白名单 → 理由强制 → 参数契约 → 限流 → 父调用存在性 → 处理器执行。顺序本身是设计取舍：把最便宜、最不依赖外部状态的检查放在前面，而且任何一步失败都只写 Denial 审计，绝不触达业务处理器。

**溯源与审计** 用 `Invocation` 记录 `seq / origin / actor / risk / reason / payload / result / trace_id / parent_seq`，`chain(seq)` 沿父指针回溯完整因果链；`export_jsonl()` 把成功和拒绝按时间交错导出，`summary()` 给出按来源聚合的统计。

## 关键实现要点

核心裁决循环的关键片段如下：

```python
if origin not in spec.allowed_origins:
    return self._deny(action, origin, actor, "origin_forbidden", ...)
if RISK_LEVELS[spec.risk] > RISK_LEVELS[policy.max_risk]:
    return self._deny(action, origin, actor, "risk_exceeded", ...)
if policy.allowed_actors and actor not in policy.allowed_actors:
    return self._deny(action, origin, actor, "actor_forbidden", ...)
if RISK_LEVELS[spec.risk] >= RISK_LEVELS[policy.require_reason_above] and not reason.strip():
    return self._deny(action, origin, actor, "reason_required", ...)
```

一个容易被忽略的细节是限流键的选取：`_rate_key()` 只有在策略配置了主体白名单时才按 `(origin, actor)` 分桶，否则按 `(origin, "*")` 分桶。这样既避免无白名单来源被某个恶意主体无限撑爆内存，又能在白名单模式下精准限制单个操作者。参数契约用 `isinstance` 校验而非强转，防止 `"123"` 被悄悄当成整数写入业务系统。

## 运行效果

在源码仓库根目录执行 `python src/action_origin.py`，实测输出节选：

```
  [ok                ] http       doc.read        -> read:kb/agent-guide.md(17 chars)
  [ok                ] mcp        crm.update      -> updated:C-102 -> 已核实
  [ok                ] cli        service.deploy  -> deployed:api@v2.1
  [actor_forbidden   ] cli        service.deploy  -> None
  [origin_forbidden  ] http       service.deploy  -> None
  [bad_payload       ] cli        doc.read        -> None
因果链(第3次调用): mcp:doc.read -> mcp:crm.update
拒绝统计: {"actor_forbidden": 1, "origin_forbidden": 1, "bad_payload": 1, "unknown_action": 1}
```

![来源门禁运行输出](assets/action-origin-ledger/01-demo-output.png)

单元测试 `python -m unittest discover -s tests` 共 15 项全部通过，覆盖多来源共享动作、全部拒绝分支、因果链回溯、限流、处理器异常审计与 JSONL 导出。

![单元测试结果](assets/action-origin-ledger/02-unittest-result.png)

## 与参考项目的差距

agent-native 是完整的 TypeScript 应用框架，包含 React UI、共享状态同步、A2A/MCP 协议栈与 npm 包体系；本项目只做来源溯源与门禁，状态留在内存，审计以 JSONL 落盘，也不实现真实网络协议。优势是零依赖、判定链路可读，所有拒绝分支都能在本地确定性复现，适合嵌进任何已有 Python Agent 作为前置治理层。

## 设计取舍与边界条件

把来源策略做成显式配置而不是写死在处理器里，代价是每次新增入口都要同步维护一份策略；但换来的是审计口径统一，不会出现「某个新 MCP 入口忘了做鉴权」的静默漏洞。这里选择拒绝优先的串行校验，而不是把多条策略合并后一次性裁决，是为了让每条拒绝码都能对应到唯一原因，便于后续统计与告警。边界条件上有三点需要说明：第一，限流计数在进程内存中，多实例部署时不能跨进程共享，需要换成 Redis 之类的外部计数器；第二，`handler` 抛出的异常被统一转成 `handler_error` 审计，不会向上冒泡，因此业务侧若需要回滚事务应在处理器内部完成；第三，`parent_seq` 只校验存在性，不校验父子是否属于同一 `trace_id`，这是为了让跨链路的引用也能被记录，但牺牲了严格的链路封闭性。

## 源码仓库链接

https://github.com/myzhgjb/action-origin-ledger

## 小结

把「谁通过哪条入口触发了哪个业务动作」变成强制性的结构化字段，比事后翻日志可靠得多。来源不是附属元数据，而是权限决策的一等输入；当规则、名单和拒绝原因都能用 15 个单测钉死时，审计才真正可验证。
