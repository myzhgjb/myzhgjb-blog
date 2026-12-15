---
title: "工具调用不该串行跑：一个带并行与重试的 DAG 编排器"
date: 2026-12-15
tags:
  - Agent
  - 工具调用
  - DAG
  - Python
categories:
  - agent-cognition-kit
---

## 导语：依赖没理清，并行就是灾难

Agent 调工具常有依赖：摘要要先抓资料，评分要基于摘要，渲染要等评分。全串行跑，慢；无脑并行跑，下游拿到空入参。正确做法是把调用关系建模成有向无环图（DAG），拓扑排序后同层并行、层间串行。`tool-dag-orchestrator` 就是这套调度的零依赖实现，还带失败重试和全链路事件日志。

## 参考项目与出处

- **ModelEngine-Group/nexent**（https://github.com/ModelEngine-Group/nexent）——零代码平台，强调统一工具、技能、编排与约束控制平面。
- **openai/swarm**（https://github.com/openai/swarm）——OpenAI 的轻量多智能体编排实验框架，主打 handoff。
- **docker/compose-for-agents**（https://github.com/docker/compose-for-agents）——用 Docker Compose 编排 agent 运行时和工具。

## 核心架构

`src/tool_dag.py`（345 行）的层次：

**注册层** `Tool`（名称 + 函数 + 描述）和 `Node`（id + 工具名 + 参数 + depends + retry）。参数支持 `${dep_id}` 占位符引用上游输出。

**校验层** `validate()` 检查工具存在、依赖存在；`topological_layers()` 用 Kahn 算法分层，同时检测环。

**执行层** `resolve_params()` 递归替换占位符；`_execute_node()` 单节点执行 + 重试 + 计时；`run()` 按层用 `ThreadPoolExecutor` 并行，`stop_on_failure` 可短路。

**观测层** `Event` 事件日志、`summary()` 成功率与耗时、`to_json()` 全量导出。

## 关键实现要点

Kahn 分层是并行的基础，代码不复杂但很关键：

```python
def topological_layers(self):
    indeg = {nid: len(node.depends) for nid, node in self.nodes.items()}
    dependents = defaultdict(list)
    for nid, node in self.nodes.items():
        for dep in node.depends:
            dependents[dep].append(nid)
    ready = [nid for nid, d in indeg.items() if d == 0]
    layers = []
    processed = 0
    while ready:
        layer = sorted(ready)          # 排序保证确定性
        layers.append(layer)
        next_ready = []
        for nid in layer:
            processed += 1
            for child in dependents.get(nid, []):
                indeg[child] -= 1
                if indeg[child] == 0:
                    next_ready.append(child)
        ready = next_ready
    if processed != len(self.nodes):
        raise DAGError("cycle detected in DAG")
    return layers
```

层内节点互不依赖，直接丢进线程池；层间严格串行，保证上游输出就绪。`sorted(ready)` 是为了可复现——并行完成顺序不确定，但层的组成必须确定。

第二个要点是**占位符解析后的类型问题**。`resolve_params` 把所有输出 `str()` 化替换进模板，所以下游拿到的是字符串。demo 里 `tool_render` 必须对 score 做 `float()` 转回数值，否则 `f"{score:.2f}"` 会抛异常：

```python
def tool_render(params):
    score = float(params.get("score", 0))   # 占位符替换后是字符串
    return f"报告(评分{score:.2f}): {params.get('summary','')}"
```

这是个真实踩坑，我第一版就是在这里崩的。更彻底的方案是支持结构化对象直传，目前用字符串化换来了简单和通用。

## 运行效果

![Demo 实跑输出](../../assets/tool-dag-orchestrator/01-demo.png)

真实运行 `python src/tool_dag.py`：4 个节点被分成 4 层（fetch → sum → score → render），全部执行成功，耗时以毫秒计。`${n_fetch}`、`${n_sum}`、`${n_score}` 依次把上游输出注入下游，最终渲染出带评分的报告。事件日志清楚记录每层调度和每个节点成功。

![unittest 验证](../../assets/tool-dag-orchestrator/02-tests.png)

13 项单元测试通过，覆盖拓扑顺序、同层并行、环检测、缺失依赖、未知工具、嵌套占位符、重试成功、失败短路、执行摘要、JSON 导出等。

## 与参考项目的差距

nexent 是完整低代码平台，有约束 DSL、反馈回路和可视化控制平面；我只做 DAG 调度内核，没有 UI 和约束系统。swarm 侧重 agent 间 handoff，我侧重工具级依赖编排，两者互补。占位符统一字符串化，数值下游要手动转型；失败短路是粗粒度的——一个节点挂了就停掉所有后续层，即使有独立分支可以继续执行。后续可加动态 DAG（运行时增删节点）、部分容错（跳过失败分支继续独立分支）、结构化输出传参、断点续跑。

## 源码仓库链接

https://github.com/myzhgjb/tool-dag-orchestrator

## 小结

DAG 编排的核心洞察是：**并行不是「同时启动一切」，而是「在依赖允许的范围内最大化并行」**。拓扑分层恰好给出了这个边界——层内随便并行，层间必须等待。加上重试和短路，一个几十行的调度内核就能覆盖 Agent 工具编排的大部分场景。这个项目也再次印证：把依赖关系显式建模成图，比在代码里藏一堆 if-else 判断要清晰得多，也可靠得多。

MIT 许可。
