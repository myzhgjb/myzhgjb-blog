---
title: "挡住 51.6% 的工具幻觉调用：一个 Agent 工具调用守卫"
date: 2026-12-14
tags:
  - Agent
  - 工具调用
  - 安全
  - Python
categories:
  - agent-governance
---

## 导语：Agent 会编造不存在的工具

稀土掘金发布的《AI Agent 开发者调研报告（2026 年 11 月）》里有个数字很刺眼：**51.6% 的受访者提到"工具幻觉调用"——Agent 编造不存在的工具或接口**。模型在生成函数调用时，可能把 `search_web` 写成 `search_webb`，或者给 `read_file` 传一个它想象出来的 `filename` 参数。如果这些调用直接打到执行层，要么报错崩溃，要么被某种宽松解析误执行。

`tool-hallucination-guard` 就是一个工具调用守卫：维护工具注册表和参数 schema，对每次调用做校验，拦住幻觉，给出拼写建议，并留存审计日志。

## 参考项目与出处

这个项目的参考不是某个开源库，而是调研报告里这个真实痛点——[《AI Agent 开发者调研报告(2026年11月)》](https://juejin.cn/post/7717844350726471720)（稀土掘金）。报告把"信息取回不准、工具调用不对"列为执行质量的共同障碍。我用纯标准库实现了一个聚焦"调用校验"的守卫，把这类问题挡在执行之前。

## 核心架构

代码在 `src/tool_guard.py`（300 行），五块：

1. **ToolSpec / ParamSpec**：工具与参数规格。参数类型 `str/int/float/bool/list`，`matches()` 做类型校验（特别注意 `bool` 是 `int` 的子类，int 校验要明确排除 bool）。
2. **ToolRegistry**：工具注册表，工具名归一化；`nearest()` 用 Levenshtein 编辑距离给出最近的工具名。
3. **ToolGuard**：校验 → 拦截或执行 → 审计；`call()` 只把 schema 声明的参数传给 handler。
4. **GuardPolicy**：策略开关——严格类型、容忍额外参数、建议数量、dry-run（只校验不执行）。
5. **风险分级**：不存在/未知参数 = high，类型错误 = medium，合法 = low；支持批量 dry-run 校验。

## 关键实现要点

编辑距离是纯标准库 DP 实现的，用来给拼错的工具名建议：

```python
def levenshtein(a, b):
    prev = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        cur = [i]
        for j, cb in enumerate(b, 1):
            cur.append(min(cur[j-1]+1, prev[j]+1,
                           prev[j-1] + (0 if ca == cb else 1)))
        prev = cur
    return prev[-1]
```

一个真实的坑：当策略放宽 `allow_extra_args=True` 时，校验通过了，但把额外参数直接传给 handler 会触发 `TypeError`（handler 的签名只认 schema 里的参数）。所以执行前必须过滤：

```python
safe_args = {k: v for k, v in args.items() if k in tool.param_map()}
result.output = tool.handler(**safe_args)
```

设计取舍上，守卫只做"拦截 + 建议"，绝不替 Agent 猜一个相似工具并执行——那会造成二次幻觉。宁可拒绝让上层重试，也不自作主张。类型校验默认严格，`GuardPolicy` 可切换到宽松调试模式；`dry_run=True` 时只校验不执行，方便在生产前做流量回放。

## 运行效果

19 项单元测试全过，`--demo` 真实输出：

```text
[1] 合法调用
  [True] search_web -> 搜索 'AI agent' 命中 5 条结果
[2] 幻觉调用：工具不存在
  [False] 工具 'search_webb' 不存在（疑似幻觉调用）
         建议：你是否想调用：search_web、read_file
[3] 幻觉调用：编造的参数
  [False] 未知参数 'filename'，是否应为 'path'？
[4] 类型错误：limit 传了字符串
  [False] 参数 'limit' 类型错误，期望 int
[6] 风险分级
  search_web: low / search_webb: high / calculate: high
[8] 统计
  总调用=5 放行=1 拦截=4 幻觉=1 拦截率=80%
```

![单元测试结果](../assets/tool-hallucination-guard/01-tests.png)

![运行演示](../assets/tool-hallucination-guard/02-demo.png)

## 与参考项目的差距

本报告描述的是行业普遍问题，生产级方案通常结合 JSON Schema 校验、函数调用严格模式、以及基于 LLM 的重试引导。本项目是确定性 schema 校验，不做语义级意图识别，也不接真实 LLM 输出解析。定位为"守卫机制"的可运行教学样本——先把校验、建议、审计这条链跑通，再谈语义。

## 源码仓库链接

https://github.com/myzhgjb/tool-hallucination-guard

## 小结

工具幻觉不是靠"提示词写得更好"就能根治的，它需要一层确定性的执行前校验。工具注册表、参数 schema、编辑距离建议、风险分级、审计日志——这些都不复杂，但组合起来能把一大类幻觉调用挡在门外。记住那条原则：守卫只拦和建议，不替 Agent 执行。

**许可**：MIT License。
