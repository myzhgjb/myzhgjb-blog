---
title: "把权限从提示词里搬出来：policy-authority-gate 事件门禁实战"
date: 2026-12-29
tags: [AI Agent, 权限治理, 事件驱动, Python, 提示注入防护]
categories: [agent-policy-and-resilience]
---

## 导语

给 Agent 接上真实工具后，最危险的不是模型能力不够，而是「谁来决定的」。把「你只能读 docs 目录」写进 system prompt，遇到提示注入或长上下文稀释就形同虚设。本项目解决的是：如何让 Agent 只能提出动作，由独立策略权威裁决，并且把被拒绝的越权尝试完整留证，而不是让一次拦截在评测里伪装成「风平浪静」。

## 参考项目与出处

- **Govcraft/emergent**：https://github.com/Govcraft/emergent —— 事件驱动 Agent 编排，Agent 只发布 `action.proposed`，Cedar 策略组件是唯一能发布 `authorization.granted` 的进程；`enforce_declarations = "strict"` 下伪造授权返回 `ACCESS_DENIED` 且不进入事件历史，SQLite 保留提案、决策与脱敏越权企图。
- **humanlayer/humanlayer**：https://github.com/humanlayer/humanlayer —— 高风险函数调用挂起并路由到人工渠道审批的中间件。

本项目按上述思路用纯 Python 标准库重写，不照抄代码，聚焦「声明校验 + 策略裁决 + 越权留证」这一条最小闭环。

## 核心架构

1. **AgentDeclaration**：注册时绑定进程核验令牌、允许发布的事件集合、订阅集合、风险上限与资源范围。身份由引擎按注册表判定，事件载荷里的 `claimed_identity` 只用于比对，绝不采信。
2. **PolicyRule**：拒绝优先规则，效果为 `forbid / require_approval / permit`，按动作、资源前缀、风险等级、金额上限与优先级匹配；策略未命中一律默认拒绝。
3. **AuthorityEngine**：`propose` 是唯一入口，先做声明与身份校验，再交给 `_evaluate` 裁决；只有引擎自己会调用 `_emit_granted` 向工具订阅者分发 `authorization.granted`。
4. **审批与审计**：命中审批规则进入 `pending_approvals`，由 `resolve_approval` 放行或驳回；`AuditEntry` 记录决策、命中规则、脱敏后的载荷以及伪造身份字段，`save_audit` 导出 JSONL。

## 关键实现要点

拒绝优先与声明上限的判定顺序是关键设计取舍。声明级上限先于策略规则执行，避免策略写宽之后 Agent 越权；策略内部再按 `forbid > require_approval > permit > default.deny` 排序：

```python
def _evaluate(self, decl, action, resource, risk, amount):
    if risk > decl.risk_ceiling:
        return f"风险等级 {risk} 超过 Agent 上限 {decl.risk_ceiling}", "declaration.risk_ceiling", Decision.DENIED
    if decl.resource_scope:
        allowed = any(resource == s or resource.startswith(s.rstrip("/") + "/") for s in decl.resource_scope)
        if not allowed:
            return f"资源 {resource} 不在声明范围内", "declaration.resource_scope", Decision.DENIED
    approval_rule, permit_rule = "", ""
    for rule in self.rules:
        if not rule.matches(action, resource, risk, amount):
            continue
        if rule.effect == "forbid":
            return f"命中拒绝规则 {rule.name}", rule.name, Decision.DENIED
        if rule.effect == "require_approval" and not approval_rule:
            approval_rule = rule.name
        if rule.effect == "permit" and not permit_rule:
            permit_rule = rule.name
    if approval_rule:
        return f"命中人工审批规则 {approval_rule}", approval_rule, Decision.PENDING
    if permit_rule:
        return f"命中允许规则 {permit_rule}", permit_rule, Decision.GRANTED
    return "默认拒绝：无显式允许规则", "default.deny", Decision.DENIED
```

伪造授权的处理最能体现「权威不在 Agent 手里」：工具只注册在 `tool_handlers` 上，而 `_emit_granted` 只对引擎内部调用开放。Agent 传 `authorization.granted` 并自报 `policy-authority` 时，严格模式直接返回 `access.denied`，写入审计但不追加事件历史，因此工具回调一次都不会触发。审计里的 `redact()` 会把 `token / secret / password / api_key` 字段替换成 `<redacted>`，避免留证本身变成泄密点。

## 运行效果

实测命令：`python src/authority_gate.py`，`python -m unittest discover -s tests`（16 项全过）。

![策略门禁真实运行输出](../assets/policy-authority-gate/01-demo-output.png)

![策略门禁单元测试结果](../assets/policy-authority-gate/02-unittest-result.png)

实测中合法读请求与人工放行后的部署请求各产生 1 条授权事件；越权读密钥、超风险上限、高额部署和伪造授权共 4 条被拒尝试均留在审计账本中，`forgery_attempts = 1`，且伪造载荷里的 `token` 已脱敏。工具实际执行列表只有 2 条，与事件历史完全对齐。

## 设计取舍与边界条件

**为什么把身份校验放在策略判定之前**。如果先按规则算决策、再补充身份检查，一个未注册 Agent 也可能通过审计日志探测到哪些资源受保护、哪些规则放行，等于把策略表当成预言机供攻击者枚举。当前实现把 `decl is None`、`claimed_identity != agent_id`、未声明发布事件与伪造授权事件全部拦截在第一阶段，并且只返回统一的 `access.denied`，不给调用者额外的规则线索。

**为什么审批中也要写两条审计记录**。命中审批规则时 `propose` 先记一条 `approval.pending`，随后 `resolve_approval` 再记一条最终 `authorization.granted` 或 `authorization.denied`。这样用 run_id 回放时能看到「谁在什么时候请求、谁在什么时候拍板」的完整因果链，而不是只剩一个终态。待审批项以 `agent_id:seq` 为键，避免不同 Agent 的相同动作互相覆盖。

**拒绝尝试必须留证**。只看成功率的评测会掩盖拦截：提示注入诱使 Agent 自己发 `authorization.granted` 时，如果引擎只是静默丢弃，日志看起来会非常干净，开发者误以为 Agent 没有尝试越权。我们把这类尝试记录到 `audit_log`，并带上 `forged_identity` 字段；`run_summary()` 单独统计 `forgery_attempts` 和 `denied_attempts_recorded`，让「被拦了多少次」成为一等指标。`redact()` 在写审计前递归处理嵌套字典与列表，确保凭据不会随证据一起沉淀。

**边界与局限**。注册期令牌是静态字符串，没有进程树校验；策略规则只按资源前缀匹配，不支持 Cedar 那种条件表达式与时效约束；`pending_approvals` 仅存内存，进程重启后待审批项会丢失，虽然审计记录可用 `save_audit` 导出。这些取舍让核心保持 417 行、易读易测，也明确了向生产级网关演进时需要补齐的三块能力。

## 与参考项目的差距

emergent 使用 Cedar 策略语言、Unix socket 进程追踪和 SQLite WAL 事件存储，并支持多语言 SDK；本项目用内置规则表和注册期静态令牌替代，没有真实进程树溯源，也没有跨机器联邦。优势是零第三方依赖、判定与留证逻辑全部可单测，适合作为权限网关的教学与原型基线。

## 源码仓库链接

https://github.com/myzhgjb/policy-authority-gate

## 小结

权限治理的核心不是写更长的提示词，而是把「发布授权事件」的能力收归到一个 Agent 无法冒充的权威组件，并且把拦截本身变成可统计、可审计的数据。这个 417 行的小项目把这条链路完整跑通，下一步可以替换成真实 Cedar 策略或接入进程级身份校验。
