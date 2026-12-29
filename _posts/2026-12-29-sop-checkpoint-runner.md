---
title: "让 Agent 按 SOP 交付：sop-checkpoint-runner 检查点引擎实战"
date: 2026-12-29
tags: [AI Agent, 工作流编排, 人工审批, 检查点, Python]
categories: [agent-policy-and-resilience]
---

## 导语

「这次靠谱、下次翻车」是编程 Agent 进入团队交付时最常见的问题：跳过计划、忘跑测试、自己审自己、中途停了没人知道。本项目把交付流程沉淀为可复用的 SOP 状态机，把 Agent、脚本、人工闸门和子流程串起来，支持暂停恢复、打回到指定步骤、从任意节点重跑，并保留每个节点的产物与轨迹。

## 参考项目与出处

- **Tencent/LoopForge**：https://github.com/Tencent/LoopForge —— 自托管编程 Agent 交付工作台，LOOP 由 Agent、Script、Human-gate 与子 LOOP 节点构成，支持条件路由、审批闸门、暂停/恢复/从任意节点重跑。中文解析见稀土掘金：https://aicoding.juejin.cn/post/7708372402200444955
- **conductor-oss/conductor**：https://github.com/conductor-oss/conductor —— 持久化工作流执行与容错重试引擎。

## 核心架构

- **NodeSpec / SOP**：节点包含类型（`agent / script / human_gate / subflow`）、动作、成功与失败后继、条件表达式、重试次数与审批人；`validate()` 检查入口缺失、悬空边和自环，避免运行时才发现流程断链。
- **eval_condition**：安全条件求值，只解析单条 `变量 运算符 字面量`，支持 `== / != / > / < / >= / <= / contains`，不使用 `eval`。
- **Checkpoint / CheckpointStore**：保存当前节点、上下文、节点产物、轨迹、人工决策与待办闸门；JSONL 追加快照，`load(node_id)` 可从任意节点恢复。
- **SopRunner**：`run` 推进流程，`approve` 放行闸门，`reject` 打回指定步骤并清理下游产物，`rerun_from` 从任意节点重跑，`register_handler` 可把模拟节点替换成真实 Agent 或脚本。

## 关键实现要点

人工闸门不是「等一下」这么简单，它必须形成一个可恢复的检查点。执行到 `HUMAN_GATE` 时写入待办并把状态置为 `WAITING_HUMAN`，`approve` 依据闸门的后继边继续推进，而 `reject` 要把下游产物全部失效，避免旧产物被误当成新版本的证据：

```python
def reject(self, target_node=None, reason="需要返工"):
    gate_id = self.checkpoint.pending_gate
    idx = self.order.index(gate_id)
    target = target_node or (order[idx - 1] if idx > 0 else self.sop.entry)
    self.checkpoint.decisions.append({"gate": gate_id, "action": "reject", "target": target, "reason": reason})
    self.checkpoint.pending_gate = None
    self.rerun_from(target, keep_current_result=True)
    return self.checkpoint
```

`rerun_from` 的清理范围按节点顺序确定，同时清空 `CheckpointStore` 中对应快照，防止恢复时读到过期轨迹。条件路由则完全走显式解析：

```python
for op in ("==", "!=", ">=", "<=", "contains", ">", "<"):
    if op in expr:
        left, right = expr.split(op, 1)
        value = context.get(left.strip())
        rhs = json.loads(right.strip().strip("'\""))
        ...
```

## 运行效果

实测命令：`python src/sop_runner.py`，`python -m unittest discover -s tests`（16 项全过）。

![SOP 引擎真实运行输出](../assets/sop-checkpoint-runner/01-demo-output.png)

![SOP 引擎单元测试结果](../assets/sop-checkpoint-runner/02-unittest-result.png)

实测 5 节点需求交付 SOP 先停在 `gate` 闸门（`plan`、`test` 已完成，等待 `tech-lead`）；补齐 `risk = 0` 后审批放行，流程走完 `review` 与 `release` 子流程，产出 `tag, changelog, notify` 三个步骤；随后从 `test` 重跑清掉 `gate / review / release` 产物并再次停在闸门；人工驳回并打回 `plan` 的决策被写入 `decisions` 列表，与产物日志分离留存。

## 设计取舍与边界条件

**为什么不用 `eval` 解析条件**。流程条件常常来自配置文件甚至用户输入，直接用 `eval("risk == 0")` 等于把代码执行权交给了流程定义方。当前实现只识别固定运算符集合，左侧当作上下文键名查表，右侧尝试 `json.loads` 解析字面量，失败再按字符串处理；任何复杂表达式都返回 False，宁可执行得保守，也不引入任意代码执行面。

**产物与人工决策分离存储**。节点产物放在 `artifacts[node_id]`，人工审批与驳回单独进入 `decisions` 列表。这个划分在实测的驳回场景中很关键：`reject` 打回 `plan` 会清理下游所有节点产物（包括闸门本身），如果审批意见只写在闸门产物里，重跑后证据就消失了；独立决策列表保证「为什么返工」始终可追溯。

**从任意节点重跑的语义**。重跑不是简单把指针拨回去，而是同时失效下游产物与检查点快照，否则新一次运行读到旧快照会误判完成状态。`rerun_from` 按 `order` 列表定位索引，删除该节点及之后的所有 `artifacts` 与 `store.snapshots`，再从该节点重新驱动 `run`；实测从 `test` 重跑后 `artifact_count` 回到 3，闸门重新进入 `waiting_human`，没有残留的 `review / release` 产物。

**失败边与防死循环**。脚本节点失败时按 `next_fail` 路由，默认 SOP 里指向 `plan` 以便重新规划；`run(max_steps=40)` 提供步数上限，避免条件配置失误导致流程在两个节点之间无限震荡。真实部署还应在编排层加超时与并发上限，这里用步数上界保持实现简洁。

**边界与局限**。当前 SOP 是线性节点字典，没有并行分支与 join 节点；`CheckpointStore` 的 JSONL 是追加写，没有并发锁与原子提交；脚本节点返回确定性模拟产物而非真实沙箱执行。把这些边界接上真实 handler 和持久化后端，就是下一步的工程化方向。

## 与参考项目的差距

LoopForge 带 Docker 沙箱、10 种编程 CLI 适配器、工作区并发上限与 Web 平台，本项目只是单进程状态机加 JSONL 快照，脚本节点返回确定性模拟产物而非真实执行容器任务，也没有并行分支和定时调度。优势是流程语义（闸门、打回、任意节点重跑、条件路由）独立可测，可注入自定义 handler 直接对接真实工具。

## 源码仓库链接

https://github.com/myzhgjb/sop-checkpoint-runner

## 小结

把交付过程固化成 SOP 的价值，不在于限制模型发挥，而在于让「测试通过 → 人工确认 → 评审发布」每一步都有产物、有检查点、可回退。这个 367 行内核把这套机制收敛成清晰的状态机，是进一步接真实沙箱与多 Agent 角色的可靠底座。
