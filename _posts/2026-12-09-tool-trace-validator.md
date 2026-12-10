---
title: "用确定性规则堵住 Agent 的"虚假完成"：轨迹校验器实战"
date: 2026-12-09
tags:
  - Agent
  - SFT
  - 工具调用
  - Python
categories:
  - agent-mechanisms
---

# 用确定性规则堵住 Agent 的"虚假完成"：轨迹校验器实战

训练工具调用 Agent 时，一批「看起来对」的轨迹其实是毒数据：模型说"我已完成任务"，
但根本没调用过任何工具；或者结果里引用了一个不存在的调用编号。
这类噪声直接进 SFT，模型就学会了浮夸。今天这个项目专门做轨迹质量闸门。

## 参考项目与出处

参考 **Tadpole**（https://www.reddit.com/r/LocalLLaMA/comments/1xi8yav/i_posttrained_qwen34b_as_a_toolusing_agent_and/）：
Reddit 用户把 Qwen3-4B 后训练成工具调用 Agent，关键做法是用「验证过的轨迹」做 SFT，
把虚假完成声明从 420 次运行中的 31 次降到 1 次。报道见
https://news.micker.com.cn/items/g8yt39jz4hn0xpyor7sy81qk9
Tadpole 含模型后训练和 LoRA 发布，我只重写它的数据校验环节。

## 核心架构

`ToolRegistry` 先注册工具签名（名称、必填参数、参数类型）；`Trace` 表示一条轨迹（若干 `ToolCall` + 最终答复）。

`validate()` 检查八类问题：

- `DUP_CALL_ID` 重复调用编号
- `UNKNOWN_TOOL` 幻觉工具名（未在注册表）
- `MISSING_ARG` / `BAD_TYPE` 参数缺失或类型错
- `EMPTY_RESULT` 状态 ok 但结果为空（warning）
- `FALSE_COMPLETION` 声称完成但没有任何成功调用
- `DANGLING_REF` 最终答复引用了不存在的 Cxx
- `FAILED_REF` 引用了失败调用（warning）

`replay()` 做确定性重放：按调用顺序积累 `artifacts{CallId: Result}`，
检查某个结果里引用的更早调用是否存在产物——这类「数据依赖缺口」光看单条调用发现不了。
最后 `validate_and_replay()` 给出 `accepted_for_sft` 布尔值，直接接数据流水线。

## 关键实现要点

虚假完成检测依赖一条规则：**完成声明必须有成功工具调用支撑**：

```python
COMPLETION_RE = re.compile(
    r"(已完成|已经完成|任务完成|处理完毕|搞定|done|completed|finished|successfully)",
    re.IGNORECASE)

if COMPLETION_RE.search(trace.final_answer) and not successful_calls:
    rep.issues.append(Issue("FALSE_COMPLETION", "error", "final",
                            "声称完成但无成功工具调用"))
```

类型校验里有个小细节：`bool` 在 Python 里是 `int` 的子类，所以检查 `int` 时必须显式排除 bool，
否则 `precision=True` 会蒙混过关。这是写 schema 校验器最常见的坑之一。

错误和测试分级：只有 error 影响 `valid`，warning 只提示。这样空结果、引用失败调用这类
「不一定错」的情况不会一刀切地丢掉数据。

## 运行效果

```
[T1] valid=True checks=1 errors=0 warnings=0
[T2] valid=False errors=1
  - FALSE_COMPLETION 声称完成但无成功工具调用
[T3] valid=False errors=2 warnings=1
  - MISSING_ARG / EMPTY_RESULT / DANGLING_REF
{"total": 4, "valid": 1, "pass_rate": 0.25}
Ran 23 tests ... OK
```

4 条测试轨迹里只有 1 条干净，3 条各有各的问题——这正是真实采集数据的典型比例。
截图见 `assets/tool-trace-validator/`。

## 与参考项目的差距

Tadpole 做的是完整后训练，我这个只做数据闸门；它不判断语义正确性（答案到底对不对），
只查结构性缺陷。定位是 SFT 前的机械过滤——先把明显脏的数据挡掉，语义质量交给下游评估。

## 源码仓库链接

https://github.com/myzhgjb/tool-trace-validator

## 小结

316 行、23 项测试，把「验证过的轨迹」这句话落成了可执行的规则。
如果你正在攒工具调用数据集，先跑一遍这个校验器，可能比多采一倍数据更有用。
