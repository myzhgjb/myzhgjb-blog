---
title: "多个 Agent 同时改一份状态：归因事务、乐观锁与按 Agent 撤销"
date: 2026-12-22
tags:
  - Agent
  - 多智能体
  - 状态管理
  - Python
categories:
  - agent-trace-and-guardrails
---

## 导语

单 Agent 跑流程时，状态乱了还能靠日志排查；一旦 planner、coder、reviewer 几个角色同时写同一份工作区，问题就变成了两件事：第一，某个字段到底是谁改的？第二，后写入者覆盖了前一个结果，能不能干净地退回去？Y Combinator 2026 的项目 Tilo 把「多 Agent 共享工作区 + 每个变更都有归因 + 可撤销」作为核心设计，我据此用纯标准库实现了 `shared-state-undo-log`：所有写入走事务，记录逆操作与最后写入者，支持乐观并发冲突检测、撤销/重做，以及按 Agent 一键回滚。

## 参考项目与出处

- **Tilo**（Y Combinator 2026 Developer Tools，为 Agent 设计的 Linux 工作区：typed actions、多 Agent 共享实时状态、变更归因与可撤销、不可逆操作需授权）：https://www.ycombinator.com/companies/industry/developer-tools
- **ag2ai/ag2**（原 AutoGen 社区续作，v1 Network 与 typed channels 多 Agent 协作）：https://github.com/ag2ai/ag2
- **Agent Relay**（跨终端 Agent 直接通信与共享可搜索会话历史）：https://www.ycombinator.com/companies/industry/open-source

参考的是「共享状态 + 归因 + 可逆」这个架构方向，实现完全独立编写。

## 核心架构

核心实现在 `src/state_undo_log.py`（311 行），分为四层。

**Change** 记录单个键的 `before / after / op`（支持 `set / delete / append / patch`），`inverse()` 直接生成逆操作。**Transaction** 包一层业务语义：`tx_id`、`agent_id`、`action`、UTC 时间戳、变更列表、状态（active/committed/aborted/undone）与备注。

**SharedWorkspace** 维护四份相互关联的数据：`state`（当前值）、`versions`（每键修订号）、`owner`（最后写入者）、`transactions`（事务账本）。写入必须先 `begin` 再 `stage_*`，最后 `commit`；`abort` 直接丢弃暂存变更。

并发控制上做了一个重要取舍：**只在调用方显式传入 `expected_version` 时才在 stage 阶段立即抛 `ConflictError`**；未声明版本时允许不同 Agent 正常协作写入同一结构，而是在 commit 阶段用每个 Change 的 `before` 基线与当前值比对，若期间被其他 Agent 改写则拒绝提交。这样既支持严格的 CAS 场景，又不会把「reviewer 往 checklist 里追加一项」这种常规协作误判成冲突。

**撤销引擎**维护 `undo_stack` 与 `redo_stack`：撤销时逆序应用每个 Change 的逆操作并递增版本号，重做时正序恢复；`undo_agent(agent_id)` 则按时间逆序批量撤销指定 Agent 的全部已提交事务。`snapshot / audit_log / export_json` 提供状态快照与可落盘审计。

## 关键实现要点

把 `MISSING` 定义为模块级哨兵对象，用来区分「键不存在」和「键的值是 None」，这样删除操作的逆操作才能准确恢复原状。审计序列化时不能直接用 `dataclasses.asdict`，否则哨兵对象会让 `json.dumps` 抛 `TypeError`，需要显式转换成 `None`：

```python
def to_record(self) -> dict[str, Any]:
    def plain(v: Any) -> Any:
        return None if v is MISSING else copy.deepcopy(v)
    return {"tx_id": self.tx_id, "agent_id": self.agent_id,
            "changes": [{"key": c.key, "before": plain(c.before),
                         "after": plain(c.after), "op": c.op}
                        for c in self.changes]}
```

另一个细节是深拷贝：stage 时把 `before/after` 都拷贝一份，避免调用方后续改动原字典污染事务基线。

在撤销引擎的实现上，我没有选择「定期全量快照」而是选择「逐变更逆操作」。全量快照实现简单，但工作区一大，每次事务都要复制整份状态，内存和时间开销都随规模线性增长；逆操作只记录被改动的键，撤销成本与本次事务的变更数成正比。代价是逆操作必须严格逆序执行，且对 `append` 这类操作要按列表整体恢复而非简单删除末项——因此 Change 直接保存操作前后的完整值，宁可多占一点单键内存，也要保证复合操作可精确回滚。撤销或重做后依然递增版本号，是为了让基于 `expected_version` 的并发校验不会误用撤销前的旧版本。

## 运行效果

运行 `python src/state_undo_log.py`，实测输出：

```
当前状态: {"goal": "发布 5 个开源项目", "checklist": ["实现核心模块", "补充单元测试"],
           "config": {"deadline": "today", "budget": 5}}
捕获并发冲突: 键 config 版本冲突: 期望 0, 实际 1 (最后写入者 planner)
撤销事务 tx-0003 后 checklist: ['实现核心模块']
重做事务 tx-0003 后 checklist: ['实现核心模块', '补充单元测试']
按 Agent 撤销 coder: ['tx-0002'] -> checklist=[]
汇总: {'keys': 3, 'transactions': 4, 'committed': 2, 'undone': 1,
       'by_agent': {'planner': 1, 'reviewer': 1}, 'changes': 4}
```

`python -m unittest discover -s tests` 共 20 项断言全部通过，覆盖事务生命周期、append/patch/delete、显式版本冲突、提交期冲突、撤销重做、按 Agent 回滚与审计导出。

![真实运行输出](../../assets/shared-state-undo-log/01-demo-output.png)

![unittest 测试结果](../../assets/shared-state-undo-log/02-unittest-result.png)

## 与参考项目的差距

Tilo 把状态与界面分离、支持多 Agent 并发读写同一桌面并生成 UI，本项目只是进程内的通用 Python 状态层：没有跨进程锁、WAL 持久化或 CRDT 合并，事务隔离相当于读已提交加乐观锁；也不支持文件级 diff、二进制资产回滚与网络同步。之所以做这么薄，是为了让「归因—逆操作—冲突判定」这三条核心机制能在一个文件里读明白并完整单测，后续要接文件系统或数据库时只需替换底层存储。

## 源码仓库链接

https://github.com/myzhgjb/shared-state-undo-log

## 小结

多 Agent 协作里，可追溯比「绝对不冲突」更现实。每个写入都带身份、版本和逆操作，出现误改时按事务或按 Agent 精确回滚，比事后翻聊天记录找谁动了哪一行可靠得多。
