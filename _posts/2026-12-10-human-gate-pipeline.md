---
title: "长任务不能全放手：给 Agent 流水线装上人工审批门禁"
date: 2026-12-10
tags:
  - Agent
  - 工作流
  - 审批门禁
  - Python
categories:
  - agent-orchestration
---

# 长任务不能全放手：给 Agent 流水线装上人工审批门禁

研究、发布、合同这类任务，Agent 可以推进大部分步骤，但关键决策必须人来拍板。今天这个项目实现一个带审批门禁的流水线：到关口就停、批准才走、拒绝就跳过、快照能断点续跑、全程有审计。

## 参考项目与出处

参考两个项目：**EverMind-AI/Raven**（https://github.com/EverMind-AI/Raven）的 Host Agent 编排 + 逐任务评审，以及浙大 Polaris（机器之心报道，https://juejin.cn/post/7673823805182083081）的 promotion gate / submission gate 设计。Raven 是完整多 Agent 平台，Polaris 是科研六阶段系统，我只抽离「阶段状态机 + 人机关口 + 可恢复快照 + 审计」这一层。

## 核心架构

**Stage 状态机**：每个阶段有 pending / running / awaiting_approval / approved / rejected / done / skipped 七态。needs_gate 标记是否设关口。

**run 推进**：从头找第一个 pending 或 awaiting_approval 的阶段，执行器可注入。执行到关口后状态转 awaiting_approval 并停下，等人工决定。异常时保持 pending，允许重试。

**approve 审批**：三种决定：approve 放行；reject 拒绝并把后续 pending 全转 skipped；request_change 回到 pending 清空输出重跑。

**快照恢复**：snapshot() 导出 JSON（阶段状态 + 审计事件 + 序号），restore() 从快照重建 Pipeline，进程重启后接着跑。

**GatePolicy 预检**：人工审批前先做确定性校验：成本上限、输出必备关键字。把可计算的约束和需人判断的部分分开。

**AuditQuery 审计查询**：按类型 / 阶段过滤事件，统计各类型数量，列出所有拒绝/要求修改的记录。

## 关键实现要点

```python
def approve(self, stage_name, approver, decision, note=""):
    stage = next((s for s in self.stages if s.name == stage_name), None)
    if stage is None:
        raise KeyError(f"阶段不存在: {stage_name}")
    if stage.status != StageStatus.AWAITING_APPROVAL:
        raise ValueError(f"{stage_name} 当前不在审批状态")
    if decision == Decision.APPROVE:
        stage.status = StageStatus.APPROVED
        stage.approved_by = approver
        self._log("gate.approved", f"{stage_name} 由 {approver} 批准 {note}")
        return True
    if decision == Decision.REJECT:
        stage.status = StageStatus.REJECTED
        for s in self.stages:
            if s.status == StageStatus.PENDING:
                s.status = StageStatus.SKIPPED
        return False
    stage.status = StageStatus.PENDING
    stage.output = ""
    return False
```

这里的关键取舍是「拒绝后跳过后续」而不是「回到开头重来」。长任务走到第三步被拒，前面两步已经产生结果，全盘重来成本高且 unreasonable。标记 skipped 保留已完成部分，也符合真实审批流程——被打回通常意味着整个流程终止，而不是重新走一遍。

## 运行效果

实测 35 项单元测试全部通过。`--demo` 演示五阶段流水线（brainstorm → write-plan[关口] → tdd → review[关口] → archive）：第一轮执行到 write-plan 停下，审计3条；批准后跑到 review 再停，审计7条；JSON 快照恢复、批准 review 后跑完，审计9条，is_complete() 返回 True。

![单元测试截图](assets/human-gate-pipeline/01-tests.png)

![运行演示截图](assets/human-gate-pipeline/02-demo.png)

上面两张图是本地真实运行截图：第一张是 unittest 输出，第二张是 `--demo` 演示输出。

## 与参考项目的差距

Raven 支持多 Agent 递归自我改进与 EverOS 持久记忆，Polaris 有完整科研六阶段与 Research Wiki 预编译检索；本项目只有线性阶段状态机，无并行、无子 Agent、无真实 LLM 执行，审批者身份由调用方传入而非真实认证系统。

## 源码仓库

https://github.com/myzhgjb/human-gate-pipeline

## 小结

这个项目把 Agent 能力的一个切面做成独立、可验证的模块。纯 Python 标准库、零第三方依赖、Windows 上 PATH 里的 Python 3.13 直接可跑。如果你在搭自己的 Agent 系统，希望这层实现能帮你把「看起来很神秘」的部分拆清楚。

---

MIT License © 2026 myzhgjb
