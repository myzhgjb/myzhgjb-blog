---
title: "看清 Agent 在干什么：一个可离线的链路追踪采集器"
date: 2026-12-16
tags:
  - Agent
  - 可观测性
  - 链路追踪
  - Python
categories:
  - agent-control-plane
---

## 导语：黑盒运行的代价

Agent 一次运行会触发规划、多次检索、LLM 生成、工具调用。用户只看到最终答案，开发者却不知道哪一步慢、哪一步错了。分布式追踪用 span 树还原整个执行过程，是排查问题的利器。`trace-span-collector` 是这套机制的零依赖实现：记录嵌套 span、自动计时、统计 p50/p95/错误率、渲染瀑布图，全部在内存里完成，不需要后端。

## 参考项目与出处

- **VoltAgent/voltagent**（https://github.com/VoltAgent/voltagent）——Hacker News 上展示的 observability-first TypeScript agent 框架。
- **langchain-ai/langsmith-sdk**（https://github.com/langchain-ai/langsmith-sdk）——LLM 应用 tracing 与评估平台的 SDK。
- **open-telemetry/opentelemetry-python**（https://github.com/open-telemetry/opentelemetry-python）——OpenTelemetry 的 Python 实现，span/trace 标准模型。

来源为 Hacker News 的 Show HN 帖、GitHub。我借鉴 OpenTelemetry 的心智模型，但完全独立重写，不依赖任何第三方包。

## 核心架构

`Span` 是一段有起止的执行区间，字段包括 name、trace_id、span_id、parent_id、start/end、status、tags、events。`TraceContext` 用 `threading.local` 维护当前活跃的 span 栈——这是关键设计，线程局部存储让并发执行的多个 trace 不会互相串扰。`SpanCollector` 是主入口，提供上下文管理器 `span()`，进入时自动挂到父 span 下，退出时自动计时，异常时自动标记 ERROR 并记录错误文本。

查询侧有 `get_trace`、`children_of`、`roots`，能还原任意 trace 的 span 树。分析侧有 `stats()`（按名聚合 count/avg/p50/p95/error_rate）、`slowest()`、`errors()`、`critical_path_ms()`。可视化是 `render_waterfall()`，用缩进表示层级、长度表示耗时，直接打印出 ASCII 瀑布图。

## 关键实现要点

上下文管理器是这里最优雅的部分。调用方只需要 `with collector.span("llm_call") as s:`，不用手动开始和结束，异常路径也能正确收尾：

```python
@contextlib.contextmanager
def span(self, name, tags=None, trace_id=None):
    s = self.start_span(name, tags, trace_id)
    try:
        yield s
    except Exception as exc:
        self.end_span(s, SpanStatus.ERROR, f"{type(exc).__name__}: {exc}")
        raise
    else:
        self.end_span(s)
```

p95 的实现用最近邻秩而不是线性插值：`idx = round((n-1) * q)`，取排序后的那个值。统计上不够精确，但实现简单、无依赖，对本地调试够用。

瀑布图的坐标映射也值得一看：先把所有 span 的 start 减掉最小值做归一化，再按整个 trace 的时间跨度缩放到固定字符宽度，每个 span 打印 `start_x` 个空格 + 若干标记符。层级用缩进体现，时间用长度体现，一图看懂并发关系。

## 运行效果

demo 模拟一次 agent 运行：根 span `agent.run` 下有三个子 span（plan、retrieve、llm.complete），retrieve 下又有三个检索子 span，最后一个工具调用故意抛异常被标记为 ERROR。实测输出 8 个 span 的瀑布图，`agent.run` 和 `tool.broken` 显示为 E（错误），retrieve 的三个子 span 时间条错落排列，直观展示了嵌套与并发。统计部分给出每个 span 的耗时分布，错误 span 的定位也一目了然。

![demo 实跑输出](../../assets/trace-span-collector/01-demo.png)

16 项单测覆盖嵌套 span、兄弟 span、异常标记、上下文栈正确弹出、事件记录、统计聚合、百分位、慢 span、trace 查询、瀑布图、关键路径等。

![unittest 验证](../../assets/trace-span-collector/02-tests.png)

## 与参考项目的差距

OpenTelemetry 支持跨进程上下文传播、采样和 OTLP 导出，本项目只做单进程内存采集。LangSmith 有远程后端、UI 和 LLM 评估能力，本项目只有 ASCII 图和 JSON 导出。没有采样策略，高频调用下内存会增长；也没有 span link、baggage 等高级语义。未来可加文件导出、采样器、跨进程 trace 传播与 Web 框架中间件。

## 源码仓库链接

https://github.com/myzhgjb/trace-span-collector

## 小结

可观测性不是大厂的专利。用上下文管理器 + 线程局部栈 + 内存采集，300 行代码就能搭出一个能用的追踪系统。它可能不够生产级，但作为理解 span/trace 模型、排查本地 Agent 运行问题的工具，非常趁手。
