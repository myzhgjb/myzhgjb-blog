---
title: "事件与定时双驱动的 Agent 调度器：去重、退避与崩溃恢复怎么做"
date: 2027-01-02
tags: [agent, python, scheduler, event-driven, 标准库]
categories: [42-agent-runtime-primitives]
---

# 事件与定时双驱动的 Agent 调度器：去重、退避与崩溃恢复怎么做

## 导语

一个长驻运行的 Agent 很少只被用户一句话唤醒。它既要按计划做心跳同步、定时巡检，又要随时响应告警、Webhook、人工插话这类实时事件。把两类信号写进同一个朴素 `while True` 循环，很快就会遇到四个工程问题：高优先级告警被低优先级定时任务堵住；同一事件重复投递造成重复执行；上游临时失败后任务直接消失；进程崩溃时正在跑的任务无从交代。

`event-trigger-scheduler` 就是为补齐这一层而写的独立调度内核：纯 Python 标准库、零第三方依赖，用外部注入的确定性整数 tick 驱动，让定时计划与实时事件共用一套任务状态机、去重表和恢复日志。

## 参考项目与出处

- **future-agi/omega**（TypeScript 长驻自改进 Agent 框架，支持定时计划、实时事件、崩溃存活与团队协同）：https://github.com/future-agi/omega
- 出处：GitHub.Locker `agent-framework` 榜单（2026-12-31，记录其单日 +426 stars 的增速）：https://github.locker/topics/agent-framework

Omega 解决的是完整框架层面的长驻运行；本项目只把其中「双源触发 + 可恢复调度」抽出来重写为 422 行可单测的 Python 内核，不照抄其代码。

## 核心架构

调度器由四类对象组成：

1. **TaskSpec / TaskRecord**：统一描述 `cron / event / manual` 三种来源的任务，字段包含 handler、payload、priority、due_tick、max_retries、dedup_key，以及 `pending → running → done/dead` 的状态与尝试次数、结果或错误。
2. **CronRule**：声明 interval、起始 tick 与 handler，每次 `tick()` 会把所有 `next_due <= now` 的计划物化为任务，再推进 `next_due`，避免长间隔下漏跑。
3. **EventRule + RuntimeEvent**：按 `event_type` 订阅，限制单 tick 最大消费条数 `limit_per_tick`，并用 `consumed` 集合记录「某条规则已消费某事件」，防止恢复后重放。
4. **EventTriggerScheduler**：唯一调度入口，负责物化、排序、并发派发、异常捕获与审计日志。

## 关键实现要点

派发顺序直接决定优先级是否可信。候选任务先按 `(-priority, due_tick, seq)` 排序，再只取 `max_concurrency - running` 个空位：

```python
candidates = [t for t in self.tasks.values()
              if t.status == "pending" and t.task.due_tick <= self.tick_now]
candidates.sort(key=lambda t: (-t.task.priority, t.task.due_tick,
                               int(t.task.task_id.split("-")[-1])))
for rec in candidates[:slots]:
    rec.status = "running"
    rec.attempts += 1
    try:
        rec.result = str(self.handlers[rec.task.handler](rec.task.payload))
        rec.status = "done"
    except Exception as exc:
        ...
```

失败重试采用「线性增长退避」`retry_due_tick = tick_now + retry_backoff * attempts`，超过 `max_retries` 才进入 dead letter；这样第 1 次失败等 1 tick、第 2 次等 2 tick，既不会业务抖动时疯狂重试，也不会让瞬时故障变成永久死信。

幂等去重由 `_dedup_active(key)` 保证：只要同 key 存在未终态任务，后续提交直接记为 `dedup_reject` 审计而不入队。这里刻意不使用内置 `hash()`，去重键由 `source:rule:业务ID` 显式构造，跨进程重启依然稳定。

崩溃恢复是本项目的核心取舍。`persist_snapshot()` 写出 tick、事件游标、cron 进度、事件消费表与全部任务；`restore()` 重建后将所有 `running` 重置为 `pending`，配合去重键形成「至少一次执行」语义：宁可恢复后重跑一个可能已完成的在途任务，也不能静默丢失。快照与 JSONL 审计分离，前者管状态，后者管追溯。

## 运行效果

执行 `python src/event_trigger.py` 的真实结果节选：

```
=== event-trigger-scheduler · 真实运行 ===
tick=0 派发=['kb-heartbeat'] 状态=0待办/1完成
tick=1 派发=['alert-triage'] 状态=0待办/2完成
tick=2 派发=['alert-triage', 'alert-triage'] 状态=2待办/4完成
    t-3 manual-repair    manual p=7 done    尝试=3 重试成功@第3次
    t-4 broken-job       manual p=4 dead    尝试=2 ValueError: 目标服务永久下线
崩溃恢复: tick=6 待办=1 完成=6 审计行=29
```

演示里同时覆盖了定时心跳、重复告警去重、限流消费、手动任务两次失败后第三次成功、永久失败进死信以及崩溃恢复。15 项 unittest 全部通过。

![真实运行输出](../assets/event-trigger-scheduler/01-demo-output.png)

![单元测试结果](../assets/event-trigger-scheduler/02-unittest-result.png)

### 设计取舍与边界条件

有几处取舍值得说明。第一，时钟采用外部注入的整数 tick 而不是系统时间：真实进程里可以由轮询循环或消息队列驱动推进，单测里则能精确构造「事件先到、时钟后走」的顺序，彻底消除时间竞态。第二，`emit_event()` 允许指定事件发生的 tick，适配器只消费 `e.tick <= now` 且未被当前规则消费的事件，因此进程重启后堆积的离线事件仍能被补齐，不会因时间窗口错过。第三，去重键只在任务处于非终态时生效：一旦任务完成或进死信，同键可再次提交，这适合「巡检允许周期性重跑、但在途不允许重复」的场景。第四，`running` 恢复为 `pending` 是至少一次语义，要求下游 handler 自身具备幂等性；如果业务不能接受重跑，应改用外部事务或恰好一次协议，而不是把恢复逻辑改得更复杂。第五，异常捕获覆盖所有 `Exception`，逐个记录 `type(exc).__name__` 与消息，避免一个坏任务把整个调度线程带崩。

## 与参考项目的差距

Omega 是完整的 TypeScript 自改进 Agent 框架，带持久化、团队协作、模型循环和可观测界面；本项目只有调度内核，不调用 LLM、没有分布式锁、时钟由调用方显式推进而非墙钟并发。优势是零依赖、每个分支（限流、去重、重试、死信、恢复）都可在毫秒级单测中复现，适合作为上层 Agent runtime 的可替换组件。

## 源码仓库链接

https://github.com/myzhgjb/event-trigger-scheduler

## 小结

把「什么时候跑、谁先跑、失败了怎么办、崩了怎么接」从 Agent 业务逻辑里剥离出来，是长驻系统从 demo 走向可用的第一步。这个 422 行的调度器没有精巧算法，靠的是确定性的优先级排序、显式去重键和至少一次恢复语义；这些朴素约束，恰恰是生产环境最需要的边界。
