---
title: "并行编码 Agent 如何避免互相覆盖？隔离工作区调度器实战"
date: 2027-01-01
tags: [AI Agent, 并行调度, 工作区隔离, Python]
categories: 41-agent-harness-and-state
---

## 导语

把一个复杂任务拆给多个编码 Agent 并行执行，效率提升很明显，但协作风险也随之而来：两个 Agent 同时改 `src/api.py`，后合并者无声覆盖前者；某个 Agent 越出自己声明的目录范围改动配置；未经人工确认的改动直接进入主线。这些都不是「提示词写得不够好」能解决的，需要调度层提供硬隔离。

`isolated-worktree-dispatch` 用纯标准库实现一套内存虚拟工作区调度器：任务声明独占路径，租约保证互斥，变更在隔离副本上应用并生成 unified diff，经审查批准后才合入基线，且能检测基线版本漂移并执行回滚。

## 参考项目与出处

- **superset-sh/superset**：https://github.com/superset-sh/superset 。开源并行编码 Agent 桌面端，每个任务分配独立 Git worktree 与分支，避免 Agent 互相覆盖，并在同一窗口审查 diff、开 PR。
- YC 公司页（Paradev / Superset 说明）：https://www.ycombinator.com/companies/paradev

本项目借鉴「每任务独立工作区 + 审查后合并」的模式，用内存文件表与版本号重写为可单测的调度核心。

## 核心架构

**ChangeOp / TaskSpec**：变更动作仅支持 `write` 与 `delete`，路径禁止绝对路径与 `..`。任务必须声明独占路径元组，提交时逐条检查每个操作的路径是否落在声明范围内，越界写入直接抛 `ValueError`，连调度队列都进不去。

**Lease 与冲突检测**：`dispatch()` 先调用 `release_expired()` 回收超时租约，再检查待调度路径与现有租约的交集；有交集则任务进入 `blocked`，`detail` 明确写出冲突的任务 ID 与文件路径，不分配工作区。

**隔离副本与 diff**：从基线浅拷贝出 `worktrees[task_id]`，在此副本上应用变更，并用 `difflib.unified_diff` 生成 `ChangeSet`。基线在审查合并之前完全不变，`T-01` 的 diff 可以直接打印给审查者看。

**审查、合并、回滚**：`review()` 只接受 approve/reject，拒绝立即释放租约并丢弃工作区；`merge()` 对比每个改动路径在提交时冻结的 `submit_versions` 与当前 `base_version`，若基线已被其他任务更新则为 `merge_conflict`；`rollback()` 用合并前 `before` 快照恢复基线并递增版本号。

## 关键实现要点

合并冲突检测的关键在于「冻结提交时刻的基线版本」：

```python
baseline = self.submit_versions.get(task_id, {})
stale = [p for p in touched
         if self.base_version.get(p, 0) > baseline.get(p, 0)]
if stale:
    state.status = "merge_conflict"
    state.detail = "基线已被其他任务更新: " + ", ".join(sorted(stale))
    return state
```

这里选择按路径版本号做乐观并发检查，而不是实现完整三路合并：对于 Agent 生成的代码变更，静默自动合并往往比报错更危险，宁可把冲突暴露给人工审查。租约 TTL 则防止某个 Agent 崩溃后永久占住路径，超时后自动释放并把任务退回 `queued`。

## 运行效果

执行 `python src/worktree_dispatch.py`，实测输出节选：

```
=== 并行调度与租约冲突 ===
  T-01 -> proposed: 隔离工作区已生成 1 个文件变更
  T-02 -> blocked: 路径冲突: T-01:src/api.py
  T-03 -> proposed: 隔离工作区已生成 2 个文件变更
=== 变更集 diff（T-01）===
[src/api.py]
--- a/src/api.py
+++ b/src/api.py
@@ -1,2 +1,2 @@
 def handler():
-    return 'ok'
+    return 'ok-v2'
合并后 src/api.py: "def handler():\n    return 'ok-v2'"
T-03 审查拒绝后租约数: 0
```

![隔离调度运行输出](assets/isolated-worktree-dispatch/01-demo-output.png)

`python -m unittest discover -s tests` 共 13 项测试全部通过，覆盖路径越界、非法路径、重复提交、隔离性、diff 生成、冲突阻塞、不相交路径并行、审查拒绝释放租约、合并冲突、删除操作与回滚、租约超时。

![单元测试结果](assets/isolated-worktree-dispatch/02-unittest-result.png)

## 与参考项目的差距

superset 是完整桌面应用，实际调用 git worktree、分支管理与 PR 接口，并支持远程工作区、调度触发与移动端；本项目只用内存字典模拟文件与版本，不产生真实磁盘文件，也没有三路内容合并与文件系统级权限隔离。优势是零依赖、无副作用，租约、冲突、审查与回滚的状态机可在毫秒级单测中完整验证，适合作为真实调度器的策略原型。

## 设计取舍与边界条件

按路径版本号做乐观并发检查，而不是引入完整三路内容合并，是一个偏保守但有意的选择：Agent 生成的代码变更对上下文极其敏感，静默合并两段都能单独通过测试却互相冲突的补丁，比直接报 `merge_conflict` 危险得多。因此本项目宁可让冲突显式停在审查队列里。租约机制同样偏向可用性：TTL 到期自动释放，防止某个 Agent 进程崩溃后永久锁死目录；但如果任务执行时间确实超过 TTL，就可能出现两个工作区同时操作同一路径，真实部署时应当配合心跳续租而不是单纯拉长 TTL。边界条件上有几处约束：路径禁止绝对路径与 `..`，只做字符串层面的归一化，尚不能抵御符号链接绕过；`ChangeSet.before` 用 `setdefault` 记录每个路径首次改动前的基线，保证同一任务内多次写同一文件仍能正确回滚；`rollback()` 只支持已合并任务，且回滚本身会递增基线版本，从而让随后尝试合入的旧任务被版本检查拦截，避免「回滚之后又被旧补丁覆盖」。

## 源码仓库链接

https://github.com/myzhgjb/isolated-worktree-dispatch

## 小结

并行 Agent 的安全边界必须落在调度层，而不是指望每个 Agent 自觉。独占路径声明、租约互斥、隔离副本、人工审查与版本化合并，这五步把「同时改代码」从赌博变成可审计的流程。
