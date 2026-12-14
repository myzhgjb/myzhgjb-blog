---
title: "让 Agent 学会'等一等'：可挂起的输入请求代理与时间线回放"
date: 2026-12-14
tags:
  - Agent
  - Human-in-the-loop
  - 人机协作
  - Python
categories:
  - agent-governance
---

## 导语：有些决定必须问人

自主 Agent 跑着跑着，经常撞到"必须问人才能继续"的时刻：报表导出成什么格式？这个高风险操作要不要确认？覆盖了原文件怎么办？如果这时 Agent 自己猜一个，轻则返工，重则闯祸。

`input-request-broker` 实现的是一个可挂起的输入请求代理：Agent 执行到某步抛出 `InputRequest`（问题 + 选项 + 超时），执行立刻挂起；外部注入答复后校验合法性，从断点恢复继续，全程有时间线可回放。

## 参考项目与出处

灵感来自 Hacker News 上的 [OpenSink: The Control and Memory Layer for AI Agents](https://news.ycombinator.com/item?id=46959703)。它列出的核心能力里，Input Requests 最打动我——"Agent 请求人工输入、等待答复、然后继续执行"，用极低代价就能搭出 human-in-the-loop。此外会话时间线（Sessions，结构化记录一次运行做了什么）也是很好的可观测性设计。我用标准库重写，聚焦"挂起—答复—恢复"这条主线。

## 核心架构

代码在 `src/input_broker.py`（317 行），四块：

1. **InputRequest**：一次提问，状态机 `pending → answered / timed_out / cancelled`，带选项、超时、时间戳。
2. **RequestBroker**：请求的创建、答复、超时批量清理、合法性预览、取消、状态汇总。
3. **SessionTimeline**：会话事件时间线，`log / replay / count` 支撑可观测。
4. **Step / SuspendableRunner**：可挂起执行器，用程序计数器 `pc` 逐步推进，遇到请求挂起，答复后跳过该步继续。

## 关键实现要点

核心是执行器的挂起/恢复循环。用 `pc` 记断点，遇到 `InputRequest` 就返回 `WAITING`，其余步骤正常推进：

```python
while self.pc < len(self.steps):
    result = step.run(self.ctx)
    if isinstance(result, InputRequest):
        self.awaiting = result
        self.status = RunStatus.WAITING
        return self.status
    self.outputs.append(str(result))
    self.pc += 1
self.status = RunStatus.DONE
```

恢复时先答复、再把断点 +1 跳过抛出请求的那步，然后继续跑：

```python
ok, msg = self.broker.reply(self.awaiting.id, answer)
if not ok:
    return False, self.status, msg
self.ctx["last_answer"] = msg
self.awaiting = None
self.pc += 1
status = self.run()
```

设计取舍上，我要求答复必须命中选项序号或选项文本（`reply()` 里做了校验），不接受自由文本——因为自由文本会重新引入歧义，违背"问清楚再继续"的初衷。超时请求用 `is_expired()` 基于时间差判断，批量 `expire_pending()` 自动熔断，避免无限等待。`validate_answer()` 提供"只校验不写入"的预览，方便 UI 前置校验。

## 运行效果

18 项单元测试全过，`--demo` 真实输出：

```text
[1] 首次执行（遇到输入请求会挂起）
  状态=waiting  进度=33%
  [b293e131] 报表导出为哪种格式？  选项：1.pdf / 2.csv / 3.markdown
[2] 注入人工答复并恢复
  答复成功=True  选中的格式=csv
  恢复后状态=done  进度=100%
[3] 执行输出
  已获取销售数据：3 月 120 万，4 月 150 万
  已按 csv 格式生成报表
[4] 会话时间线回放
  01. [step] 获取数据 -> 已获取销售数据：3 月 120 万，4 月 150 万
  02. [request] 抛出输入请求：报表导出为哪种格式？
  03. [suspend] 在步骤 2/3 挂起等待输入
  04. [answer] 收到答复：csv
  05. [step] 生成报表 -> 已按 csv 格式生成报表
```

![单元测试结果](../assets/input-request-broker/01-tests.png)

![运行演示](../assets/input-request-broker/02-demo.png)

## 与参考项目的差距

OpenSink 是跨平台服务，有真实的前后端等待机制、配置热更新、多平台 Agent 接入。本项目是单进程库：答复由代码注入而非真实 UI，超时用时间差模拟，无网络与持久化。定位为"human-in-the-loop 挂起恢复机制"的最小可运行参考，适合先理解模式再接真实交互层。

## 源码仓库链接

https://github.com/myzhgjb/input-request-broker

## 小结

好的 Agent 不是永远自己决策，而是知道什么时候该停下来问人。用状态机表达请求的生命周期、用程序计数器实现断点恢复、用时间线记录全过程，三件事加起来就是一个清晰可靠的 human-in-the-loop 骨架。超时熔断和答复合法性校验，则补上了生产化最需要的两个安全阀。

**许可**：MIT License。
