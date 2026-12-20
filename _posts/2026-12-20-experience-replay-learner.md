---
title: "让 Agent 不再从零开始：用经验回放把历史轨迹变成策略规则"
date: 2026-12-20
tags:
  - Agent
  - 记忆学习
  - 置信度
  - Python
categories:
  - agent-adaptive-systems
---

## 导语

很多 Agent 有个通病：每次会话都像第一次见面。上周花了十几轮才摸清"这个用户生气时要先安抚再转人工"，这周换个会话又从头试错。人靠经验成长，Agent 却常常把经验丢在会话结束的那一刻。今天这个项目解决的就是这件事——把历史执行轨迹里"在什么上下文下做了什么、结果好坏"沉淀成可复用的策略规则，下次遇到相似场景直接给出带置信度的建议。

## 参考项目与出处

这个想法不是凭空来的。我参考了几个真实开源项目：

- **hindsight**（Agent Memory That Learns）：https://github.com/vectorize-io/hindsight —— 强调记忆要"越用越懂你"。
- **prime-agent**（会自我改进的 RLM 编码智能体，稀土掘金介绍）：https://juejin.cn/post/7683062233580814346 —— 从会话轨迹里提炼可优化的状态。
- **AutoGenetic Memory**（华为 openJiuwen 自主生长记忆，机器之心）：https://www.topnews.cn/news/145FDEE644BF4B77 —— 让记忆从"存下来"变成"长出来"。

我没有复制任何一行代码，而是把"轨迹→规则→置信度→检索"这条主线抽出来，用纯标准库重写成一个能单文件跑通的小项目。

## 核心架构

整个系统分四层，代码在 `src/replay_learner.py`（394 行）：

**第一层是数据模型。** `Step` 记录一步：`context`（上下文）、`action`（动作）、`success`（成败）、`timestamp`。`Trajectory` 把多步串成一段轨迹，自动生成 `trajectory_id`，保证每条经验可追溯来源。

**第二层是规则。** `Rule` 保存 `(上下文键, 动作)` 的成功/失败计数。它的置信度用拉普拉斯平滑：`(success + α) / (total + 2α)`。这个选择很关键——如果直接算成功率，一次成功就是 100% 置信度，小样本会严重过拟合；平滑后一次成功只有 0.67（α=1），随着证据累积才逐渐逼近真实成功率。

**第三层是回放池 `ReplayBuffer`。** 它按归一化上下文键聚合规则，提供四个能力：检索（token 重合度 × 衰减置信度排序）、冲突消解（同上下文多动作取衰减置信度最高者）、时间衰减（半衰期机制，越久没更新的规则权重越低）、剪枝（删掉样本不足或置信度太低的规则）。上下文归一化用正则 `[a-z0-9]+|[\u4e00-\u9fff]`，中文按单字切分，所以中英文都能检索。

**第四层是门面 `ExperienceLearner`。** `learn()` 批量吸收轨迹，`advise()` 输出 `PolicyAdvice`——包含建议动作、置信度、证据数、备选动作。陌生上下文会返回 `explore`，不会硬编一个答案。

## 关键实现要点

最值得说的是冲突消解。一开始我用精确匹配 `normalize_context(context)` 去找同键规则，结果 demo 里"用户很生气要求退款"这种自然语言永远匹配不上训练时的"用户 情绪 愤怒 要求 退款"。修法是先用相似度检索定位最相关的键，再在这个键下做动作裁决：

```python
def resolve_conflicts(self, context, now=None):
    ranked = self.retrieve(context, top_k=1, now=now)
    if not ranked:
        return None
    target_key = ranked[0].key
    candidates = [r for (k, _), r in self.rules.items() if k == target_key]
    return max(candidates, key=lambda r: (
        r.decayed_confidence(now, self.half_life, self.alpha), r.updated))
```

另一个坑是时间衰减。demo 里我一开始用了真实时间戳当"当前时间"，而轨迹时间是 2023 年，半衰期 30 天，衰减直接把置信度打到 0。后来把演示基准时间设成贴近轨迹时间，输出才合理。这提醒我：任何带时间衰减的系统，测试时钟和训练时钟必须在同一量纲。

## 运行效果

跑 `python src/replay_learner.py`，实测输出：

```
[1] 吸收轨迹数: 3
[2] 回放池统计: {'trajectories': 3, 'rules': 6, 'actions': 6, 'avg_confidence': 0.5361}
[4] 策略建议:
    上下文[用户很生气要求退款] → 建议[优先安抚并升级人工] 置信度=0.800 证据=3
    上下文[系统报500数据库超时] → 建议[回滚最近部署] 置信度=0.667 证据=1
    上下文[完全陌生的上下文] → 建议[explore] 置信度=0.000 证据=0
[7] 剪枝后统计: 剪掉规则数=4 剩余=2
```

可以看到：三个证据支撑的"安抚升级"拿到 0.8 置信度，一个证据的"回滚部署"只有 0.667，陌生输入诚实地返回 explore。19 项 unittest 全过。

运行截图（真实输出，微软雅黑渲染）：

![经验回放学习器运行输出]({{ site.baseurl }}/assets/experience-replay-learner/01-demo-output.png)

![经验回放学习器测试结果]({{ site.baseurl }}/assets/experience-replay-learner/02-unittest-result.png)

## 与参考项目的差距

hindsight 用的是向量检索和图记忆，prime-agent 接真实 LLM 做轨迹反思，AutoGenetic Memory 有分层记忆和群体共享。我这个是教学级实现：检索靠 token 重合度，置信度靠统计平滑，没有向量库、没有 LLM 调用、没有跨平台共享。胜在零依赖、逻辑透明、单文件可复现——适合先理解原理，再去看那些重型框架。

## 源码仓库链接

https://github.com/myzhgjb/experience-replay-learner

## 小结

Agent 的经验沉淀不用一上来就上向量数据库。把"上下文-动作-成败"三元组统计好，配一个平滑置信度和时间衰减，就能解决大部分"每次都从零开始"的问题。真正的难点不在算法，而在怎么定义上下文、怎么判断成败——这部分需要结合业务仔细设计。
