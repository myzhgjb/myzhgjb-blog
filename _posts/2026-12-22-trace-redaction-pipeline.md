---
title: "Agent 日志外发前先脱敏：轨迹归一化、令牌还原与 SHA-256 完整性链"
date: 2026-12-22
tags:
  - Agent
  - 轨迹脱敏
  - 数据安全
  - Python
categories:
  - agent-trace-and-guardrails
---

## 导语

把一个 Agent 的运行日志共享出去做复现或研究，听起来是件好事，但真实日志里往往夹着 API Key、手机号、邮箱、身份证号、本机路径，甚至数据库密码。更隐蔽的风险是：日志经过几轮转发后，接收方无法确认内容有没有被改过。今天实现的 `trace-redaction-pipeline` 解决的就是「外发前的最后一公里」——把异构 span 归一化，递归脱敏嵌套字段，生成稳定令牌并支持选择性还原，最后把导出记录串成 SHA-256 哈希链，任何一处篡改都能当场验出来。

## 参考项目与出处

- **commontraces.org**（Hacker News 2026-12-21，728 points，「Upload your agent logs to accelerate open-source LLM research」）：https://news.ycombinator.com/news 、https://commontraces.org —— 主张通过共享 Agent 执行轨迹加速开源研究。
- **openai/openai-agents-python**：https://github.com/openai/openai-agents-python —— 官方 Agent loop 与 tracing 设计，span 分层与工具调用记录的组织方式值得参考。

我抽取「轨迹归一化 → 敏感信息脱敏 → 可验证导出」这条主线，用纯 Python 标准库独立重写，不依赖上游任何代码。

## 核心架构

核心实现在 `src/trace_redaction.py`（366 行），分成六个职责清晰的组件。

**Span** 是统一数据模型，覆盖 `agent / llm / tool / retrieval / guardrail` 五类执行片段，带 `span_id`、`trace_id`、`parent_id`、耗时、错误和任意嵌套的 `payload` / `attributes`。

**TraceNormalizer** 负责把外部塞进来的异构字典补齐默认值并校验类型，同时修复两类常见脏数据：父节点指向自己，以及父节点不在本次轨迹中的孤儿 span。修复动作不会静默发生，而是写入 `warnings` 列表，方便调用方追踪数据质量。

**TokenVault** 是脱敏令牌保险箱。同一个敏感值在整条轨迹里映射到同一个 `<REDACTED:规则:哈希:序号>` 令牌，这样既阻断了明文，又保留了「这两处是同一个实体」的关联分析能力；必要时还可以用 `restore()` 做选择性还原。这里踩过一个很实际的坑：`TokenVault` 实现了 `__len__`，空实例在布尔上下文中是 falsy，所以构造 Redactor 时必须写 `vault if vault is not None else TokenVault()`，不能写 `vault or TokenVault()`，否则会悄悄新建一个空保险箱，导致脱敏统计永远为零。

**Redactor** 按 JWT、OpenAI Key、Bearer、私钥、中国身份证、邮箱、手机号、IPv4、Windows 路径、家目录、键值密码共 11 条规则，对字符串、字典、列表递归替换，并记录命中的字段路径（如 `$.payload.hits[0].email`）。

**IntegrityChain** 逐条计算 `SHA256(prev_hash | canonical_json)`，把记录串成哈希链；**TracePipeline** 则把归一化、脱敏、过滤、调用树重建、JSONL 导出与报告串成一条流水线。

## 关键实现要点

脱敏的核心取舍是「正则规则」而不是「语义识别」：正则确定性强、零依赖、可单测，误报漏报都可以通过增删规则直接控制；代价是面对变形文本不如 NER 灵活。递归替换时特意保留了 JSON 结构，方便下游按 schema 解析。

```python
def redact_value(self, value: Any, span_id: str, path: str = "$") -> Any:
    if isinstance(value, str):
        return self.redact_text(value, span_id, path)
    if isinstance(value, dict):
        return {k: self.redact_value(v, span_id, f"{path}.{k}") for k, v in value.items()}
    if isinstance(value, list):
        return [self.redact_value(v, span_id, f"{path}[{i}]") for i, v in enumerate(value)]
    return value
```

哈希链使用 `json.dumps(..., sort_keys=True, separators=(",", ":"))` 生成规范化正文，避免字段顺序差异造成误判；验证时从 `GENESIS` 逐个重算，返回被破坏的记录序号列表。

设计上还有两处刻意克制。第一，`report()` 每次都会先重新生成导出记录再汇总，保证「脱敏统计、哈希链条数、展示内容」来自同一份数据，不会出现报告显示 6 条记录而链上只有 0 条的不一致。第二，令牌里同时嵌入规则名、敏感值哈希前 8 位与自增序号：规则名便于审计「到底拦了哪类信息」，哈希片段让不同敏感值不会撞成同一个占位符，自增序号则保证日志按任意顺序重放时令牌分配稳定。`TokenVault` 只保存在内存、不落盘，是刻意的安全边界——还原能力留在本地进程内，外发的 JSONL 里只有占位符和哈希链，不包含还原映射。

## 运行效果

运行 `python src/trace_redaction.py`，实测输出：

```
Span 总数: 6  错误数: 1  总耗时: 3010ms
类型分布: {'agent': 1, 'guardrail': 1, 'llm': 1, 'retrieval': 1, 'tool': 2}
脱敏命中: {'CN_ID': 1, 'EMAIL': 3, 'IPV4': 1, 'OPENAI_KEY': 2, 'PASSWORD': 1,
           'PHONE_CN': 1, 'WIN_PATH': 1}  唯一敏感值: 10
哈希链记录: 6  校验: 通过
  [agent] s-root <- ROOT | {"goal": "整理客户联系人",
                            "operator": "<REDACTED:EMAIL:d78fecb3:1>"}
Span 树: {'s-root': ['s-llm', 's-tool', 's-guard'], 's-llm': ['s-ret'], ...}
```

`python -m unittest discover -s tests` 共 16 项断言全部通过，覆盖令牌稳定性、还原、嵌套脱敏、自定义规则、自引用/孤儿父节点修复、哈希链篡改检出与 JSONL 落盘。

![真实运行输出](../../assets/trace-redaction-pipeline/01-demo-output.png)

![unittest 测试结果](../../assets/trace-redaction-pipeline/02-unittest-result.png)

## 与参考项目的差距

commontraces.org 面向的是大规模社区数据集与服务端收集，本项目是纯本地前置门禁：脱敏靠正则而非语义模型，令牌保险箱只在内存中不加密持久化，导出为 JSONL 而非 OTLP 协议，也没有跨组织联邦分析能力。适合在把日志交给任何外部平台之前先跑一遍，把明文风险挡在机器内。

## 源码仓库链接

https://github.com/myzhgjb/trace-redaction-pipeline

## 小结

Agent 可观测性和数据合规不是二选一：归一化保留调用树与分析价值，令牌化保留实体关联，哈希链保留可验证性，三者叠加就能在不泄露明文的前提下安全共享轨迹。下一步可以考虑把规则表外置成配置文件，并补上 `.gitignore` 感知的路径白名单。
