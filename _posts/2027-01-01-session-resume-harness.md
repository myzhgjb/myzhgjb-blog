---
title: "断线后怎么安全恢复 Agent 会话？session-resume-harness 实战"
date: 2027-01-01
tags: [AI Agent, 会话恢复, 幂等, 哈希链]
categories: 41-agent-harness-and-state
---

## 导语

长会话 Agent 在真实环境里几乎必然会遇到中断：供应商连接每隔一段时间自动关闭、网络抖动、用户从手机切回桌面。粗暴地「重新跑一遍」会带来三类事故：相同工具被调用两次造成重复副作用、对话与中间结果丢失、以及调用者借重连过程夹带新的系统指令。

`session-resume-harness` 把会话建模成一条哈希链事件账本：逐条记录「说了什么 / 调用了哪些工具 / 返回了什么」，用重连令牌与指令摘要保护规则完整性，用幂等键消除重放副作用，恢复时只增量重放客户端未见过的事件。纯 Python 标准库实现。

## 参考项目与出处

- **HarnessRouter/RealtimeHarness**：https://github.com/HarnessRouter/RealtimeHarness 。Apache 2.0 开源实时语音 Agent 框架，强调「语音只是另一块积木」，断线后 20 秒内回到同一通话，通话中逐条记录发言、工具调用与返回，且来电者不能通过对话添加工具或修改指令。
- YC Launch 页面：https://www.ycombinator.com/launches/aai-realtime-harness-assemble-voice-agents-like-lego-bricks

本项目不处理音频，而是把其中的会话恢复与指令防篡改机制抽象成可独立测试的本地框架。

## 核心架构

**Event 哈希链**：每个事件包含 `seq / kind / payload / prev_hash / digest`，`digest` 由规范化 JSON 计算 SHA-256 前 16 位。`verify_chain()` 从创世标记 `GENESIS` 开始逐条重算，任何历史字段被改写都会被发现。这里刻意不用内置 `hash()`，保证跨进程摘要稳定。

**Session 与指令封存**：`start()` 为每个会话生成会话 ID 和重连令牌，并把可信系统指令封存为 `instruction_digest`。`say()` 和 `call_tool()` 若收到 `instruction_override` 且与封存指令不一致，就写入 `instruction.tamper_blocked` 事件并拒绝执行，同时保留留证。

**幂等工具调用**：`call_tool()` 以 `idempotency_key` 查账本；命中时直接返回缓存结果并追加 `tool.dedup_hit`，即使会话处于 `interrupted` 状态也不会触发新的工具执行。这一点很关键：断线期间重试包最常到达，必须允许安全去重。

**恢复与快照**：`interrupt()` 写 `connection.drop`；`resume()` 依次核验令牌、哈希链与指令摘要，返回 `seen_seq` 之后的增量事件，以及包含目标、工具白名单、待重试项与最近工具状态的恢复计划。`snapshot()/restore()` 支持落盘迁移。

## 关键实现要点

恢复时的校验顺序体现了「先验证再放行」的原则：

```python
sess = self._verify(sid, token)
if not self.verify_chain(sid):
    raise ValueError("事件哈希链完整性校验失败")
if digest_of(sess.instructions) != sess.instruction_digest:
    raise ValueError("系统指令摘要不匹配")
sess.state = "active"
self._append(sess, "session.resume", {"seen_seq": seen_seq})
```

幂等检查被特意放在「会话是否 active」判断之前：新工具调用在中断时必须被拒绝，但已执行过的重复请求可以直接返回缓存结果，这两件事语义不同。工具执行异常也被捕获为 `tool.result(status="error")`，不会打断哈希链，方便后续按恢复计划重试。

## 运行效果

执行 `python src/session_resume.py`，实测输出节选：

```
会话: ses-f84a02576790f463 | 系统指令摘要: 8ea5fd6704fdd8c6
工具 search_docs -> ok: docs[改约规则]: 找到 2 条规则
连接中断，状态: interrupted | 事件数: 7
中断期间重复幂等键 -> replayed（未产生新工具执行）
重连成功: 从 seq=4 增量重放 5 条
恢复计划: {"goal": "把周四 10 点预约改到周五 14 点", "allowed_tools": ["search_docs", "book_slot", "send_notice"], ...}
重连后执行改约 -> ok: booking[周五 14:00]: 已确认
重复幂等键 -> replayed: original_seq=10
统计: {"sessions": 1, "events": 13, ..., "chain_ok": true}
```

![会话恢复运行输出](assets/session-resume-harness/01-demo-output.png)

`python -m unittest discover -s tests` 共 14 项测试全部通过，覆盖摘要稳定性、创世链、事件篡改检测、令牌错误、指令注入拦截、幂等去重、熔断式中断、增量重放、损坏链拒绝恢复与快照往返。

![单元测试结果](assets/session-resume-harness/02-unittest-result.png)

## 与参考项目的差距

RealtimeHarness 是面向生产电话场景的完整系统，包含实时音频模型适配、WebSocket/WebRTC、MCP 工具服务、通话桥接与统一 Harness 协议；本项目只有本地事件账本与恢复状态机，工具处理器是内存函数，快照导出为 JSON。优势是恢复语义完整且可确定性单测，没有音频与网络依赖，可以直接嵌入任何文本 Agent 作为可靠性层。

## 设计取舍与边界条件

选择哈希链而不是给每条事件单独算摘要，是为了让「删掉中间某条事件」也能被检测出来：单条摘要只能证明内容未被改写，链式摘要还能证明顺序与完整性。代价是恢复时必须从头校验整条链，会话极长时会产生线性开销，生产环境可定期做检查点快照来摊销。重连令牌在 `start()` 时由服务端密钥派生，不随事件暴露给其他主体；这里没有实现令牌过期与轮换，因为本地会话没有长期在线的认证服务，但在多租户部署中必须补上。边界条件上，`call_tool()` 允许在中断状态下命中幂等缓存，却拒绝发起任何新工具调用，这条区分依赖幂等键由客户端在断线重连时保持不变；如果客户端每次重试都生成新键，去重就失效了，因此幂等键应由业务层按「意图 + 参数」稳定生成。此外 `say()` 收到 `instruction_override` 时写留证事件而不抛异常，是为了让攻击尝试进入审计流；`resume()` 遇到损坏链则直接拒绝恢复，避免带着不可信历史继续行动。

## 源码仓库链接

https://github.com/myzhgjb/session-resume-harness

## 小结

恢复不是「从头再跑」，而是「证明没变过、只补没见过的」。哈希链负责证明历史没被改，指令摘要负责证明规则没被换，幂等键负责证明副作用不会重复——三件事合起来，断线才不再是事故。
