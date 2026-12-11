---
title: "给 Agent 工具调用装上门禁：参数校验、危险扫描与不可篡改审计链"
date: 2026-12-11
tags:
  - Agent
  - 工具调用
  - 安全
  - Python
categories:
  - agent-reliability-engineering
---

# 给 Agent 工具调用装上门禁：参数校验、危险扫描与不可篡改审计链

Agent 要调用外部工具——读文件、查数据库、执行 shell——最危险的不是模型笨，而是参数失控。模型可能传错类型、越过范围，甚至在被提示词注入后生成路径穿越、命令注入的恶意参数。tool-sandbox 解决的就是这个问题：在工具真正执行之前，用声明式 schema 校验每个参数，用可配置策略拦截危险输入，把每次调用写进一条只追加的审计链。全程不依赖大模型，结果确定、可复现、可审计。

## 参考项目与出处

参考 **huggingface/smolagents**（https://github.com/huggingface/smolagents），Hugging Face 出品的轻量代码型 Agent 框架。它的 CodeAgent 让模型以 Python 代码形式调用工具，并且官方明确警告：`LocalPythonExecutor` 不是安全沙箱，生产环境必须配合 E2B、Modal、Docker 等真正的隔离执行环境。我从它身上汲取的核心理念是——**工具调用必须被放在明确的安全边界内**。出处：GitHub Trending / Hacker News 上的 Agent 框架讨论，以及 smolagents 官方 README 的 Security 章节。这个项目完全重写为零依赖的门禁组件，不复用其任何代码。

## 核心架构

整个执行器是一条六步流水线：

```
Agent 请求 → 工具存在性检查 → 策略裁决 → 参数校验 → 危险扫描 → 受控执行 → 审计
```

**ParameterSpec** 是参数的声明式规格，一个参数一个 `check()` 方法，逐条返回违反的约束。类型检查里有个容易踩的坑：`bool` 是 `int` 的子类，所以校验 `int` 类型时必须显式排除 `True/False`，否则 `limit=True` 会被当成合法整数放行。

**SecurityPolicy** 管两件事：白名单 + 风险门禁。工具按 LOW/MEDIUM/HIGH 三级风险声明，策略设定拒绝阈值；同时对所有字符串参数跑一组正则，识别 `../` 路径穿越、`; rm -rf` 之类 shell 注入、`/etc/passwd` 敏感路径、`eval(` 危险函数调用。

**SandboxExecutor** 把上面串起来，产出三态裁决：ALLOW / DENY / REVIEW。参数校验失败归 REVIEW（可人工复核），策略拒绝归 DENY，语义清晰。handler 抛异常时转成结果返回，不让单个工具把整个 Agent 循环带崩。

## 关键实现要点

审计链的设计有个刻意取舍：参数只存哈希，不存明文。

```python
@staticmethod
def _hash_args(args):
    raw = json.dumps(args, sort_keys=True, ensure_ascii=False, default=str)
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()[:16]
```

因为工具参数里可能有密码、token，把原文写进日志本身就是泄露风险。存 SHA-256 摘要既能验证「这次调用的参数是否和上次一致」，又不泄露内容。AuditRecord 带递增的 seq 序号，便于发现记录被删改。

危险扫描的正则集合是 best-effort，不是真正的安全边界。我在 README 里明确写了这一点：这是模式匹配，能被绕过，生产环境仍需 OS 级沙箱。把工具的边界讲清楚，比假装安全更重要。

## 运行效果

注册 3 个工具（web_search / read_file / run_command），跑 6 组场景：

```
[OK] web_search -> allow: 执行成功
      返回: 搜索 'agent 沙箱' 的前 3 条结果
[BLOCK] web_search -> review: 参数校验失败
      · limit: 999 超过上限 20
[BLOCK] read_file -> deny: 危险参数被拦截: path: 命中危险特征 ..\/|..\\
[BLOCK] run_command -> deny: 工具 run_command 风险等级 high 被门禁拒绝
--- 审计链摘要 ---
记录数: 6, 裁决分布: {'allow': 1, 'review': 1, 'deny': 4}
```

![demo 运行输出](../../assets/tool-sandbox/01-demo-output.png)

单元测试 27 项全部通过，覆盖参数类型、范围、枚举、危险扫描、熔断式拒绝、审计链不存明文等场景。

![测试结果](../../assets/tool-sandbox/02-test-result.png)

## 与参考项目的差距

smolagents 是完整 Agent 框架，支持代码即动作、多模型接入、Hub 工具共享和真实云沙箱。本项目刻意做减法：不含 LLM 调用层（假设上层已经产出工具名和参数）、不做进程级隔离（只做 best-effort 模式匹配）、风险等级静态声明。适合做教学样例或轻量门禁模块，不适合直接充当面对不可信输入的安全边界。

## 源码仓库链接

https://github.com/myzhgjb/tool-sandbox

## 小结

Agent 的可靠性工程里，门禁是最容易被跳过、也最不该跳过的一环。参数校验 + 危险扫描 + 不可篡改审计，三件事都不性感，但缺一件都可能让 Agent 从「有用」变成「危险」。这个项目把这三件事压缩进 300 行标准库代码，跑通即用。

**许可证**：MIT License.
