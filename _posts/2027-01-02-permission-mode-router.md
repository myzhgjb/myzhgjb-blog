---
title: "从 Std 到 Yolo：把 Agent 权限模式做成可审计的决策内核"
date: 2027-01-02
tags: [agent, permission, security, python, human-in-the-loop]
categories: [42-agent-runtime-primitives]
---

# 从 Std 到 Yolo：把 Agent 权限模式做成可审计的决策内核

## 导语

给 Agent 授权是个典型的两难：全部自动执行，一次误操作就可能删库或推错生产；每一步都弹窗确认，长任务又根本跑不动。一个务实的折中是按场景切换权限档位——日常任务给标准档、巡检给只读档、隔离环境给放行档、高风险改动由用户自定义规则，并且对越界动作保留人工审批入口。

`permission-mode-router` 把这套思路抽成独立的 Python 决策库：动作按类型与风险建模，显式规则与模式基线按严格优先级裁决，待确认动作进入审批队列，支持批准、拒绝与超时自动拒绝，并输出逐步审计记录。零第三方依赖。

## 参考项目与出处

- **Water-Run/yaca**（Yet Another Coding Agent，单文件便携 Windows GUI Agent，提供 Std / Readonly / Yolo / User 四种权限模式，可在每一步检查目标、批准或拒绝操作）：https://github.com/Water-Run/yaca
- Show HN 讨论（2027-01-01， portable GUI agent for legacy Windows）：https://news.ycombinator.com/

yaca 把权限判断嵌在 GUI 交互里；本项目重写的是与界面解耦的决策内核，可以直接放进任意 Agent 执行循环。

## 核心架构

- **ActionRequest**：包含 request_id、action、kind（`read / write / exec / network / delegate`）、target、risk（`info..critical`）、rationale、command、session 与创建 tick。
- **ModePolicy**：定义每档模式的允许动作类型、自动放行风险上限、理由强制阈值；内置 `std / readonly / yolo / user` 四档，也支持注册自定义模式。
- **PermissionRule**：正则匹配 `action:target` 或命令文本，效果为 `allow / deny / ask`，可指定生效模式集合。
- **PermissionRouter**：`submit()` 负责裁决，`approve()` / `reject()` / `expire_pending()` 管理审批队列，`export_audit()` 输出 JSON 审计流。

## 关键实现要点

裁决优先级是安全边界的核心，任何规则都不能绕过显式拒绝和只读硬边界：

```python
if rule and rule.effect == "deny":
    return self._record(..., "rule_deny")          # 连 yolo 也不能越过
if mode == "readonly" and req.kind != "read":
    return self._record(..., "mode_boundary")       # 只读档硬边界
if rule and rule.effect == "allow":
    return self._record(..., "rule_allow")
if rule and rule.effect == "ask":
    return self._queue(..., "rule_ask")
if req.kind not in policy.allowed_kinds:
    return self._record(..., "baseline")
```

这里刻意让 `readonly` 的硬边界排在 `rule_allow` 之前：即便有人给只读会话误配了一条 `allow` 规则，写/执行/联网动作仍然会被拒绝。而 `yolo` 档虽然允许全部动作类型且自动放行到 `critical`，破坏性命令的 `deny` 规则依旧排在它前面，避免出现「开了放行档就毫无护栏」。

审批队列还考虑了悬挂请求的问题：`advance(now)` 推进时钟，`expire_pending(ttl)` 把超过 TTL 未处理的人审批求自动记为 `approval_timeout` 拒绝，而不是长期占着 pending 状态。辅助方法 `classify_command()` 用保守正则从命令文本推断类型和风险，`explain()` 列出命中的规则与模式基线，便于追查「为什么这条被拦了」。

## 运行效果

执行 `python src/permission_router.py --demo` 的真实输出节选：

```
=== permission-mode-router · 真实运行 ===
--- 首次裁决 ---
  R1 [std     ] allow   阶段=baseline      std 模式自动放行 low/read
  R3 [std     ] pending 阶段=baseline      medium 风险超过 std 自动放行上限
  R5 [yolo    ] deny    阶段=rule_deny     规则拒绝: 禁止破坏性删除/格式化
  R6 [readonly] deny    阶段=mode_boundary 只读模式禁止修改/执行/联网/委派
  R7 [user    ] allow   阶段=rule_allow    规则放行: 用户规则：允许读取文档
待审批队列: ['R3', 'R4', 'R8']
--- 人工审批 ---
  R3 -> allow   actor=hgjb 原因=测试命令已核对
  R4 -> deny    actor=hgjb 原因=禁止生产环境自动部署
超时自动拒绝: ['R9']
运行摘要: {"decisions": 13, "modes": ["readonly", "std", "user", "yolo"], "rules": 4, "pending": 4, "approvals": 3, "allow": 5, "deny": 4}
```

同一批动作在四个模式下的裁决差异、人工审批与超时拒绝都被完整记录。18 项 unittest 全部通过。

![真实运行输出](../assets/permission-mode-router/01-demo-output.png)

![单元测试结果](../assets/permission-mode-router/02-unittest-result.png)

### 设计取舍与边界条件

权限判定最容易出问题的不是主流程，而是规则之间的相互覆盖。这里定下三条不变量并用单测锁住：拒绝规则永远最先判、只读模式的非读动作不能被任何 allow 规则放行、`pending` 请求在处理完成或超时前不允许同 ID 再次入队。除此之外还有几处现实边界。第一，`ActionRequest` 的 `kind` 与 `risk` 由调用方声明，`classify_command()` 只是保守的静态辅助，不能替代对 shell 管道、子命令和环境变量展开的完整语义分析；高风险场景下应由工具注册表给出不可伪造的动作分类。第二，审批队列保存在内存中，进程重启会丢失待审请求；生产接入时需要在派发前把 pending 持久化，或在恢复时默认拒绝以避免「重启即绕过审批」。第三，`expire_pending()` 依赖显式 `advance(now)`，若调用方忘记推进时钟，超时策略不会自己触发。第四，规则按注册顺序返回第一条命中项，因此规则库应按「具体拒绝 → 具体放行 → 通用询问」的顺序维护，必要时可给 `PermissionRule` 增加优先级字段做严格排序。

## 与参考项目的差距

yaca 是面向老版本 Windows 的单文件 GUI 应用，内置 Lua、TLS 与图形界面，权限判断与窗口交互、会话管理紧耦合；本项目只有决策与审批逻辑，不做进程隔离、文件系统沙箱或模型调用，风险等级也主要由上游声明而非语义理解自动推导。优势是裁决顺序清晰、只读边界不可绕过、每条记录都带阶段与 actor，可低成本嵌入自动化流水线并做离线审计。

## 源码仓库链接

https://github.com/myzhgjb/permission-mode-router

## 小结

权限模式不是「信任开关」，而是一组有优先级的约束。把拒绝规则、只读硬边界、放行规则与人工审批分层落下来，既能让日常动作无感通过，也能在危险动作前稳稳停住。这个 344 行的决策内核，适合作为 Agent 执行工具前的一道固定门禁。
