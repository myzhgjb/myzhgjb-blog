---
title: "Agent 要改自己的代码？先过风险评分、审批门禁和快照回滚这三关"
date: 2026-12-20
tags:
  - Agent
  - 自修改
  - 安全审查
  - Python
categories:
  - agent-adaptive-systems
---

## 导语

能自我改进是 Agent 的高级能力，但也是高危能力。如果 Agent 可以直接改自己的提示词、策略、甚至代码，一旦改错——比如把"拒绝危险操作"的策略删了——后果不可逆。所以真正做自我修改的系统，从来不是让 Agent 想改就改，而是要有一套审查门禁。今天这个项目就实现这样一套机制：补丁先评分，再过审批，应用前留快照，出问题能回滚。

## 参考项目与出处

参考了几个真实项目：

- **Ouroboros**（Agent runtime with reviewed self-modification）：https://github.com/kaushikb11/awesome-llm-agents —— 核心理念就是"经审查的自我修改"。
- **prime-agent**（/refine 可回滚增量更新，稀土掘金）：https://juejin.cn/post/7683062233580814346 —— 小而有据的更新，保留快照支持回滚。
- **CompoundingKernel**（多智能体优化 GPU 算子 + 12 道检查，机器之心）：https://www.jiqizhixin.com/articles/2026-12-01-12 —— 大规模自我改进中的验证与防作弊。

我抽取"补丁—评分—门禁—快照—回滚"主线，用纯标准库重写。

## 核心架构

代码在 `src/patch_reviewer.py`（309 行），五个模块：

**Patch** 是一条修改：目标 target、操作类型（SET/APPEND/DELETE）、新值、原因、是否伴随测试。构造时自动生成 patch_id。

**RiskScorer** 给补丁打 0-100 分，四因素叠加：操作类型（APPEND +5、SET +20、DELETE +35）、路径敏感度（命中 policy/permission/auth/secret/config/prompt 等关键词 +25）、改动幅度（>200 字符 +20、>50 +10）、伴随测试（-15）。分数映射成 low/medium/high 三档。

**ApprovalGate** 做决策：low 自动放行，high 必须提供正确审批 token 才放行，medium 需审批 token 或返回 require_approval。每次决策都写审计日志。

**Snapshot** 记录应用补丁前的完整状态。**SelfPatchReviewer** 是门面，管理状态、快照、应用、回滚。

**回滚** 很简单但很关键：`rollback(snapshot_id)` 把状态字典整个替换成快照里的副本。快照记录的是"应用前"状态——这个语义我在写测试时踩过坑，测试里误以为回滚到第一个快照能拿到第一次修改后的值，实际拿到的是修改前的初始值。

## 关键实现要点

评分函数里"伴随测试 -15"这个设计值得说：自我修改最大的风险是改完不知道对不对，如果一次修改同时附带了测试，可信度天然更高，降低风险分是合理的激励。这跟 CompoundingKernel 里"每个算子要过 12 道检查"是同一个思路——自我改进必须配验证。

```python
def score(self, patch):
    s = 0
    op_cost = {Operation.APPEND: 5, Operation.SET: 20, Operation.DELETE: 35}
    s += op_cost[patch.operation]
    if any(k in patch.target.lower() for k in self.sensitive):
        s += 25
    if patch.size() > 200:
        s += 20
    elif patch.size() > 50:
        s += 10
    if patch.with_tests:
        s -= 15
    s = max(0, min(100, s))
    level = "high" if s >= 55 else ("medium" if s >= 30 else "low")
    return RiskReport(patch.patch_id, s, level, factors)
```

审计日志不能省：每次决策记下 patch_id、分数、决策、是否提供 token、时间戳。出事之后能追溯"谁在什么时候放行了什么"。

## 运行效果

跑 `python src/patch_reviewer.py`，实测：

```
[2] 风险评分与门禁:
    补丁 05f31750 风险=15(low)    因素=操作append+5; 敏感路径+25; 伴随测试-15
    补丁 4346e53b 风险=45(medium) 因素=操作set+20; 敏感路径+25
    补丁 dde28968 风险=60(high)   因素=操作delete+35; 敏感路径+25
[3] 提交补丁:
    低风险: decision=allow
    高风险无token: decision=require_approval
    高风险带token: decision=allow
[5] 回滚 9d7cf674: True
[6] 审计日志条数: 3
```

低风险自动过、高风险没 token 被拦、带 token 才放行，回滚恢复初始状态。21 项 unittest 全过。

运行截图：

![自修改补丁审查运行输出]({{ site.baseurl }}/assets/self-patch-reviewer/01-demo-output.png)

![自修改补丁审查测试结果]({{ site.baseurl }}/assets/self-patch-reviewer/02-unittest-result.png)

## 与参考项目的差距

prime-agent 接真实 LLM 会话轨迹做增量优化，Ouroboros 是完整的 self-modifying runtime，CompoundingKernel 是上千智能体的生产系统。我这个是教学版：状态是内存字典、审批 token 是模拟值、没有真实文件 diff、没有签名校验和并发写冲突处理。胜在评分和回滚逻辑透明，能快速理解"审查门禁"到底审什么。

## 源码仓库链接

https://github.com/myzhgjb/self-patch-reviewer

## 更多设计取舍

为什么高风险必须显式 token，而不是用"布尔确认"？因为自我修改的风险决策需要不可抵赖的审计痕迹。一个 `HUMAN-APPROVED` token 在审计日志里留下 `token_supplied: true`，配合 patch_id、分数、时间戳，事后能精确还原"哪次放行是谁批的"。如果只是布尔值，日志里看不出审批凭证的来源。真实系统里这个 token 会换成带签名的人工审批单，本项目的模拟值只是把接口位置占住。

快照为什么存完整状态副本，而不是只存 diff？对教学级实现来说，完整副本的回滚逻辑最简单可靠——`self.state = dict(snap.state)` 一行搞定，不依赖 diff 的正确性。代价是内存占用随状态大小和快照数量线性增长。真实系统会用写时复制或增量快照优化，但那属于性能优化，不影响正确性。先把回滚做对，再考虑做快，这个顺序不能反。

DELETE 操作为什么风险分最高（+35）？因为它可能造成不可逆的信息丢失。APPEND 只是追加，最坏情况是多一段废话；SET 是覆盖，但旧值可能还在别处有备份；DELETE 是直接移除，如果没快照就彻底没了。风险评分的权重分配反映的正是这种"可逆性梯度"。

## 小结

自我修改不是"让 Agent 随便改"，而是"让每次修改都可评分、可追溯、可回滚"。风险评分决定要不要拦，审批门禁决定谁来放行，快照回滚决定出事能不能挽救。这三关缺一不可。
