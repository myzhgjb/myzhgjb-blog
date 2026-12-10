---
title: "把 ReAct 循环拆到骨头里：一个可注入的最小引擎"
date: 2026-12-10
tags:
  - Agent
  - ReAct
  - 工具调用
  - Python
categories:
  - agent-orchestration
---

# 把 ReAct 循环拆到骨头里：一个可注入的最小引擎

ReAct（Thought → Action → Observation）是 Agent 的核心循环，但很多实现把它和大模型、MCP、工具生态揉在一起，反而不看清骨架。今天这个项目只实现循环本身：工具和策略都可注入，轨迹可导出回放，内置步数上限和重复动作检测。

## 参考项目与出处

参考 **MiniMax-AI/Mini-Agent**（https://github.com/MiniMax-AI/Mini-Agent），MiniMax 官方 2000 行 Python 极简 Agent，实现 ReAct 循环 + MCP + Skill + 内置 Bash/文件/WebFetch 工具。它是完整可对话 Agent，我只实现 ReAct 循环这一层，策略与工具全部注入，便于单测与教学。

## 核心架构

**Tool 注册**：name / description / handler 三字段。invoke() 把 handler 异常统一转成 ERROR: 前缀，不中断循环。

**ReActRunner.run**：每步调 policy 得到 Thought/Action/Argument。action=final 结束；未注册工具记 ok=False 继续；同动作超 max_repeat 触发 repeat_limit；达 max_steps 触发 max_steps。

**Trace 轨迹**：每步记录 index / thought / action / argument / observation / ok。render() 人类可读，to_dict() 导出 JSON，replay() 只输出关键动作。

**parse_action**：从「Thought: xxx / Action: tool(arg)」风格文本解析结构化动作，兼容中英文冒号。

**TraceStats**：统计成功率、工具使用分布、平均观察长度，输出结构化报告。

**ToolRegistry**：批量注册工具、生成描述、检查存在性、一键转 Runner。

## 关键实现要点

```python
for i in range(1, self.max_steps + 1):
    decision = self._policy(question, descs, list(trace.steps))
    action = str(decision.get("action", "")).strip()
    if action == "final":
        trace.final_answer = str(decision.get("argument", ""))
        trace.stopped_by = "final"
        return trace
    if action not in self._tools:
        trace.steps.append(Step(i, thought, action, argument, f"未知工具: {action}", False))
        continue
    action_counts[action] = action_counts.get(action, 0) + 1
    if action_counts[action] > self.max_repeat:
        trace.stopped_by = "repeat_limit"
        return trace
    obs = self._tools[action].invoke(argument)
    trace.steps.append(Step(i, thought, action, argument, obs, not obs.startswith("ERROR:")))
```

重复动作检测放在工具调用之前、计数之后，是刻意为之：如果放在观察之后，一个疯狂调同工具但每次报错的循环会先消耗完 max_steps 才停，浪费预算。提前拦截让「卡死」快速暴露。max_repeat 默认 2，意味着同一工具最多调用两次。

## 运行效果

实测 33 项单元测试全部通过。`--demo` 对问题「2+3*4」执行两步：calculator 算出 14，lookup 查到 agent 定义，最终答案「14；补充：能自主决策的执行体」，停止原因 final。轨迹同时以文本、回放列表、JSON 三种形式展示。

![单元测试截图](assets/react-loop-runner/01-tests.png)

![运行演示截图](assets/react-loop-runner/02-demo.png)

上面两张图是本地真实运行截图：第一张是 unittest 输出，第二张是 `--demo` 演示输出。

## 与参考项目的差距

Mini-Agent 有真实 LLM 驱动策略、MCP 协议、Skill 系统与丰富内置工具；本项目策略为函数注入、工具为本地函数，无大模型、无 MCP、无异步，仅覆盖循环骨架与轨迹管理，是理解 ReAct 的最小骨架。

## 源码仓库

https://github.com/myzhgjb/react-loop-runner

## 小结

这个项目把 Agent 能力的一个切面做成独立、可验证的模块。纯 Python 标准库、零第三方依赖、Windows 上 PATH 里的 Python 3.13 直接可跑。如果你在搭自己的 Agent 系统，希望这层实现能帮你把「看起来很神秘」的部分拆清楚。

---

MIT License © 2026 myzhgjb
