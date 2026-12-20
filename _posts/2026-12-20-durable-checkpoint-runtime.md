---
title: "长任务 Agent 跑到一半挂了怎么办：持久化检查点与幂等恢复实战"
date: 2026-12-20
tags:
  - Agent
  - 长任务
  - 检查点
  - Python
categories:
  - agent-adaptive-systems
---

## 导语

短任务 Agent 跑失败重来一次无所谓，但长任务不一样——一个跑了半小时、调用了一堆外部系统的任务，中途崩了从头再来，轻则浪费资源，重则重复副作用（比如重复扣款、重复发邮件）。今天这个项目解决的就是长任务的可靠性：把任务拆成幂等步骤，每步执行后写检查点，中断后从检查点恢复，跳过已完成步骤，避免重复执行。

## 参考项目与出处

参考了几个真实项目：

- **cayu**（durable runtime for long-horizon agents）：https://github.com/cayu-dev/cayu —— 为长程 Agent 设计的持久化运行时。
- **hi harness**（主动工作 Personal Agent，稀土掘金）：https://juejin.cn/post/7716799648997589018 —— 长期跟进、事件驱动。
- **prime-agent**（Continual Harness 持久化状态，稀土掘金）：https://juejin.cn/post/7683062233580814346 —— 跨会话的持久化状态层。

我抽取"步骤—检查点—恢复—重试"主线，用纯标准库重写。

## 核心架构

代码在 `src/checkpoint_runtime.py`（375 行），分六块：

**Step** 是幂等步骤：唯一 name（幂等键）、执行函数、重试预算。

**Checkpoint** 保存已完成步骤列表、状态快照、游标、执行日志、状态摘要（状态 JSON 的 MD5 前 10 位）。`StepLog` 记录每步的 status（ok/retry/failed/skipped）、尝试次数、时间。

**CheckpointStore** 把检查点序列化成 JSON 文件。

**DurableRuntime** 是核心。`run(initial_state, fail_at)` 执行任务，`fail_at` 可模拟某步骤中断；每步成功后立即写检查点。`resume()` 从检查点恢复——这里有个关键设计：恢复时把游标重置为 0，从头遍历，遇到已完成步骤就按幂等键跳过，而不是直接从游标位置继续。这样能明确记录"跳过"事件，也更能容忍检查点游标和实际状态不一致的情况。

**MetricsCollector** 从日志汇总每步调用次数、重试次数、平均耗时。**CheckpointChain** 维护检查点历史链，支持回滚到任意历史版本。

## 关键实现要点

恢复逻辑是核心，我贴一下：

```python
def run(self, initial_state=None, fail_at=None):
    if self.store.exists():
        self.cp = self.store.load()
    else:
        self.cp = Checkpoint(run_id=self.run_id, state=dict(initial_state or {}))
    while self.cp.cursor < len(self.steps):
        step = self.steps[self.cp.cursor]
        if step.name in self.cp.completed:
            self._log(step.name, "skipped", 0, "恢复时跳过")
            self.cp.cursor += 1
            self.store.save(self.cp)
            continue
        if fail_at == step.name:
            self._log(step.name, "failed", 1, "模拟中断")
            self.store.save(self.cp)
            raise RuntimeError_(f"步骤 {step.name} 模拟中断，检查点已保存")
        # ... 执行 + 重试 + 保存检查点
```

`resume()` 先把游标归零再存回，然后调 `run()`：

```python
def resume(self):
    self.cp = self.store.load()
    self.cp.cursor = 0
    self.store.save(self.cp)
    return self.run()
```

这里踩过一个坑：我第一版 resume 直接调 run()，而 run() 会重新 load 检查点，游标还是中断时的值，导致"跳过已完成步骤"的分支根本没机会执行，demo 里跳过记录数是 0。归零游标后，跳过逻辑才真正生效。

幂等性靠什么保证？靠 `step.name` 唯一 + `completed` 列表。同一名字的步骤只会被执行一次，恢复时看到名字在 completed 里就跳过。这要求业务方把步骤设计成幂等的（比如用"设置状态"而不是"累加状态"）——这是运行时无法替业务保证的，我在 README 里也写明了。

## 运行效果

跑 `python src/checkpoint_runtime.py`，实测：

```
[1] 状态: {'origin': 'demo', 'fetched': ['a','b','c'], 'transformed': ['A','B','C'], 'saved': True, 'count': 3}
[3] 捕获中断: 步骤 transform 模拟中断，检查点已保存
    中断时已完成: ['fetch'] cursor=1
[4] 续跑后状态: ... count=3
    跳过记录数: 1 ['恢复时跳过']
[6] 重试预算: 实际调用次数: 3 (第3次成功)
[8] 检查点链回滚: 版本数: 2 / 回滚 v0 状态: {'v': 1}
```

中断在 transform，恢复后 fetch 被跳过（跳过记录数 1），transform 和 save_result 补跑完，最终状态完整。重试预算也对：一个前两次失败第三次成功的步骤，实际调用了 3 次。18 项 unittest 全过。

运行截图：

![持久化检查点运行时运行输出]({{ site.baseurl }}/assets/durable-checkpoint-runtime/01-demo-output.png)

![持久化检查点运行时测试结果]({{ site.baseurl }}/assets/durable-checkpoint-runtime/02-unittest-result.png)

## 与参考项目的差距

cayu 是生产级 durable runtime，有分布式事务日志和跨进程恢复；hi harness 有事件驱动和主动调度；prime-agent 的 Continual Harness 接真实 LLM。我这个是教学版：检查点是本地 JSON 文件，步骤是内存函数（无法跨进程恢复），没有事件驱动调度。胜在恢复、幂等、回滚逻辑透明，单文件可复现。

## 更多设计取舍

为什么每个步骤成功就立刻写检查点，而不是批量写？因为检查点的意义就是在任意时刻崩溃都能恢复到最近的正确状态。批量写意味着崩溃点可能落在两个检查点之间，那段工作白做。每步写盘的 IO 开销确实更高，但长任务里一步的代价通常远大于一次文件写入——尤其是步骤里涉及外部 API 调用时。可靠性优先于这点性能。

状态摘要（MD5）为什么单独存？它是恢复后的"一致性校验锁"。恢复时把加载的状态重新算一遍摘要，和检查点里记录的摘要比对，不一致就说明文件损坏或被篡改。分布式系统里这类校验叫 checksum，我这里用最轻量的 MD5 前 10 位，够检测意外损坏（不是为了防恶意攻击——防攻击要用 HMAC）。

检查点链为什么单独做，而不是复用 CheckpointStore？两者职责不同：Store 是"当前检查点"的单槽位，服务运行时恢复；Chain 是"历史版本序列"，服务审计和回滚。混在一起会让 Store 接口变复杂。拆开之后，运行时只依赖 Store，Chain 作为可选的观测/回滚工具独立演进——这是关注点分离。

## 小结

长任务的可靠性不靠"永不失败"，而靠"失败了能接着来"。幂等步骤是基础，检查点是手段，恢复跳过是目的。把这套机制做独立，任何需要跑长流程的 Agent 都能直接复用——前提是你的步骤本身是幂等的。
