---
title: "给 Agent 的工具输出做瘦身：关键错误不能丢，密钥不能漏"
date: 2027-01-02
tags: [agent, python, token-optimization, 工具调用, 标准库]
categories: [42-agent-runtime-primitives]
---

# 给 Agent 的工具输出做瘦身：关键错误不能丢，密钥不能漏

## 导语

Agent 调一次 `pytest`、一次 `git diff` 或一次 API，返回的文本常常是几千行。直接塞进模型上下文有两个代价：一是 token 账单迅速膨胀，二是真正的 `Traceback` 被埋在重复的 INFO/DEBUG 噪声里，模型反而抓不住故障点。更危险的是日志里偶尔夹着 `token=...`、`Bearer ...`，原样转发等于把凭据写进对话历史。

`tool-output-condenser` 把「工具返回 → 模型输入」做成一段确定性压缩管道，在压掉噪声的同时硬性保留错误行、脱敏密钥，并输出可核验的压缩率与 token 估算。全部使用 Python 标准库实现。

## 参考项目与出处

- **rtk-ai/rtk**（Rust 单文件 CLI 代理，在 Agent 读取常见开发命令输出前压缩，官方称在常见开发命令上减少 60-90% token）：https://github.com/rtk-ai/rtk
- 出处：HotRepo 中文榜「2026 年 GitHub 最火的新项目」中的省 token 专题：https://hotrepo.ai/zh/2026

rtk 是进程级代理、用 Rust 写成；本项目重写的是可嵌入 Python Agent 框架的纯函数式压缩管线，侧重策略可配置与结果可单测。

## 核心架构

- **CondenseProfile**：按工具类型声明处理策略，内置 `generic / log / diff / json / terse` 五档，字段包括 `max_lines`、`keep_head`、`keep_tail`、`fold_repeats`、`strip_ansi`、`redact`、`keep_pattern`、`drop_pattern`、`max_chars`，也支持从 JSON 文件加载自定义档位。
- **ToolOutputCondenser**：主处理链为 JSON 结构展开（仅 json 档）→ ANSI 转义清理 → 正则脱敏 → DEBUG/TRACE 行过滤 → 连续重复行折叠 → 首尾窗口 + 关键行选择 → 字符预算硬截断。
- **CondenseResult**：记录原始行数/保留行数、折叠组数、脱敏次数、关键行保留数、字符与 token 前后对比、压缩率，便于接入成本看板。

## 关键实现要点

最关键的设计是「窗口选择时关键行优先」。先取头部与尾部各若干行，中间配额不再顺序截取，而是优先挑出匹配 `keep_pattern`（error / exception / traceback / failed / 错误 / 失败 / 拒绝）的行，并按原始顺序放回：

```python
critical = [(i, ln) for i, ln in enumerate(pool) if crit_re and crit_re.search(ln)]
if critical:
    picked = [ln for _, ln in critical[:core_n]]
    picked.sort(key=lambda ln: [i for i, x in critical[:core_n] if x == ln][0])
else:
    picked = pool[:core_n] if core_n else []
selected = head + picked + tail
```

这样即使错误出现在第 400 行，也不会被 `max_lines=14` 裁掉。

连续重复行折叠成一条带计数的标记 `... [连续重复 x4，已折叠 3 行]`，既压掉重复噪声，又保留「重复了几次」这个诊断信号。脱敏使用有序正则：先匹配 `token|password|secret|api_key` 键值对，再匹配裸 `sk-...` 与 `Bearer ...`，避免同一串被重复计数；`terse` 档与 `budget_chars` 参数提供字符预算硬截断，作为最后一道防线。

token 估算采用保守启发式：ASCII 按 0.25 token/字符，非 ASCII 按 1 token/字符。它不代替具体模型的 tokenizer，但足以在批处理里比较不同 profile 的相对收益。

## 运行效果

执行 `python src/output_condenser.py` 的真实输出节选：

```
--- build-log [log] 压缩率=18.8% 折叠=1 脱敏=1 关键行=3
[INFO] 开始编译模块
[WARN] deprecated api
ERROR: unittest 失败: test_policy
Traceback (most recent call last):
  ... [连续重复 x4，已折叠 3 行]
API token=[REDACTED]
--- git-diff [diff] 压缩率=49.0% 折叠=0 脱敏=0 关键行=4
批量汇总: {"tools": 3, "tokens_before": 248, "tokens_after": 174, "saved_ratio": 0.2984, "redactions": 1, "critical_kept": 10}
预算硬截断: chars=116 tokens=40 truncated=True
```

三类输出合计 token 从 248 降到 174（节省 29.8%），8 行关键错误与 diff 头全部保留，密钥被替换为 `[REDACTED]`。16 项 unittest 全部通过。

![真实运行输出](../assets/tool-output-condenser/01-demo-output.png)

![单元测试结果](../assets/tool-output-condenser/02-unittest-result.png)

### 设计取舍与边界条件

压缩顺序不是随意排的：必须先脱敏再折叠与裁剪，否则一段包含密钥的重复日志可能在窗口选择阶段被留下原文，也可能把 `[REDACTED]` 之后的文本当作普通行计数。四个边界条件也需要在接入时想清楚。其一，`json` 档只在输入能被 `json.loads` 解析时才展开，展开失败会安静退回按行处理，因此它不会把非 JSON 错误输出搞坏，但也无法从截断的半截 JSON 里恢复结构。其二，关键行保护只在窗口配额 `core_n` 内生效，如果 `max_lines` 设得极小（例如 2）而首尾已经占满配额，额外关键行就没有位置；需要强保护时应调大 `keep_head + keep_tail` 或提高 `max_lines`。其三，token 估算是启发式，中文与代码符号的实际分词会随模型变化，报告数值适合做相对比较而非精确计费。其四，字符预算硬截断是最后手段，会直接切掉可能尚未结束的错误栈，所以正常情况下应优先调 profile 的行窗口而不是依赖 `budget_chars`。

## 与参考项目的差距

rtk 能拦截真实 CLI 命令的 stdout/stderr，用 Rust 实现低开销代理，面向多种 Agent 客户端；本项目是 Python 库级别的压缩函数，不接管进程 I/O，也不做语义摘要或向量化去重。对超长单行内容（例如压缩后的单行 JSON），只能依赖 JSON 展开或字符预算硬截断。优势是零依赖、profile 可按工具定制、脱敏与错误保留由单测硬保证，不会因为「省 token」而悄悄丢掉异常栈。

## 源码仓库链接

https://github.com/myzhgjb/tool-output-condenser

## 小结

省 token 的前提是不能把故障诊断信息一起省掉。把压缩做成有明确优先级的管道——先保安全（脱敏）、再保信号（关键行）、最后才压体积——比追求极限压缩比更实用。这个 316 行的小模块可以直接放在任何工具调用包装层里，用最低成本换来更干净的上下文。
