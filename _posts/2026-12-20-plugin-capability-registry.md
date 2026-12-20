---
title: "一切皆插件：给 Agent 做一个能力注册表，顺手解决依赖和契约"
date: 2026-12-20
tags:
  - Agent
  - 插件化
  - 依赖解析
  - Python
categories:
  - agent-adaptive-systems
---

## 导语

"Everything is a Plugin" 是当下 Agent 框架的主流设计：工具不是写死在代码里，而是作为插件声明自己能提供什么能力，运行时按需发现、按需加载。听起来简单，真做起来会撞上三个问题：两个插件提供同一个能力时选谁？插件之间有依赖，加载顺序怎么定？调用方传错参数怎么在执行前拦住？今天这个项目就把这三件事做成一个独立的能力注册表。

## 参考项目与出处

参考了几个真实项目：

- **deepseek-harness**（Everything is a Plugin）：https://github.com/deepseek-ai/deepseek-harness —— 把一切都做成插件的 harness 设计。
- **HarnessRouter**（统一 agent harness 接口，UHP 开放标准）：https://github.com/HarnessRouter/harnessrouter —— 统一接口、会话、流式、失败处理。
- **AgenticX**（MCP Hub + 安全沙箱）：https://github.com/DemonDamon/AgenticX —— 生产级多智能体平台。

我抽取"能力声明—注册—路由—校验—调用"这条主线，用纯标准库重写，没有引用任何原始代码。

## 核心架构

代码在 `src/capability_registry.py`（331 行），分五块：

**Capability** 是能力声明：名称、输入字段契约、风险等级（low/medium/high）。它的 `matches()` 方法检查传入数据缺哪些字段。

**Plugin** 是插件清单：版本、提供的能力列表 `provides`、依赖的能力列表 `requires`、优先级、handler 函数、是否启用。

**CapabilityRegistry** 是核心。注册时重建能力索引 `cap_index: {能力名: [插件名]}`；`resolve(capability)` 按"启用 + 优先级 + 版本"选出插件；`providers()` 列出所有候选按优先级排序。

**校验模块** 有三个函数：`missing_dependencies()` 查缺失依赖，`detect_conflicts()` 查能力冲突（只把优先级相同的多个 provider 判为真冲突，否则 resolve 能裁决），`topological_order()` 做依赖拓扑排序并检测循环依赖。

**调用门禁** `invoke()`：先按能力路由选插件，再校验输入契约，缺字段直接抛 `RegistryError`，通过后才调用 handler。

## 关键实现要点

拓扑排序用 DFS 三色标记法，遇到灰色节点（正在访问）就是环：

```python
def visit(node):
    state = visited.get(node, 0)
    if state == 1:
        raise RegistryError(f"检测到循环依赖，涉及插件 {node}")
    if state == 2:
        return
    visited[node] = 1
    for dep in sorted(dep_edges[node]):
        visit(dep)
    visited[node] = 2
    order.append(node)
```

版本比较不能按字符串比，`1.10.0` 会小于 `1.2.0`。`parse_version()` 把每段取数字转成元组，这样 `1.10.0 > 1.2.0` 才正确。注册时同名插件保留高版本，低版本覆盖会被拒绝。

一个设计取舍：冲突检测没有把所有"多 provider"都当错误，因为实际场景里高优先级的就是想覆盖低优先级的（比如 `search-http` 优先级 5 覆盖 `search-cache` 优先级 2）。只有优先级打平时才告警——这才需要人来裁决。

## 运行效果

跑 `python src/capability_registry.py`，实测：

```
[1] 已注册插件数: 4
[2] 能力索引: ['shell.exec', 'text.summarize', 'web.search']
[3] 能力路由:
    web.search -> search-http
    text.summarize -> summarizer
    shell.exec -> None
[4] 契约门禁拦截: 输入契约不满足，缺少字段: ['query']
[5] 拓扑加载顺序: ['search-cache', 'search-http', 'shell-exec', 'summarizer']
[6] 循环依赖检测: 已拦截: 检测到循环依赖，涉及插件 a
```

禁用的 `shell.exec` 不会被路由选中；传错参数被契约门禁拦在执行前；构造的循环依赖被拓扑排序抓出来。21 项 unittest 全过。

运行截图：

![插件能力注册表运行输出]({{ site.baseurl }}/assets/plugin-capability-registry/01-demo-output.png)

![插件能力注册表测试结果]({{ site.baseurl }}/assets/plugin-capability-registry/02-unittest-result.png)

## 与参考项目的差距

deepseek-harness 和 HarnessRouter 是完整的运行时，处理真实进程隔离、流式、失败恢复、MCP 协议；AgenticX 还有沙箱和 IM 网关。我这个是纯标准库的教学版：handler 就是内存函数，没有真实沙箱、没有插件热加载、没有签名验证。胜在依赖拓扑和契约门禁这两块逻辑足够清晰，适合理解插件化框架的内部机制。

## 源码仓库链接

https://github.com/myzhgjb/plugin-capability-registry

## 更多设计取舍

注册时为什么拒绝低版本覆盖高版本？因为插件热更新场景下，"装了个旧版把新版冲掉"是典型事故。我用 `parse_version` 逐一比较数字段，只有严格更高的版本才能覆盖同名插件，重复安装或降级都会被 `RegistryError` 拦下。这让注册表的行为可预测——你永远知道当前生效的是装过的最高版本。

输入契约为什么只校验字段存在、不校验类型？这是有意留白。真正的类型校验会牵扯 schema 体系（JSON Schema / Pydantic），而本项目的定位是"执行前门禁"，只解决"调用方漏传参数"这类最常见的问题。字段存在性校验零依赖、零歧义，够用。如果需要更严格的类型约束，可以在 handler 里自己做，或在 Capability 上扩展 validator 字段——架构上留了口子。

能力冲突的检测范围也做了收敛。一开始我把"多个插件提供同一能力"全判为冲突，结果 demo 里 `search-http` 和 `search-cache` 同时提供 `web.search` 直接报错，无法演示优先级路由。改成"只有优先级打平才算真冲突"后，高优先级覆盖低优先级成为正常行为，这才是插件系统想要的默认语义。

## 小结

插件化的核心价值不在"能插"，而在"插进来之后怎么管"。能力索引解决发现，优先级解决路由，拓扑排序解决加载顺序，契约门禁解决调用安全。这四件事想清楚，一个够用的注册表就成型了。
