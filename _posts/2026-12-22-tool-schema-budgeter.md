---
title: "把工具定义压进预算：Agent 工具 Schema 按需召回与文件读取防护"
date: 2026-12-22
tags:
  - Agent
  - 上下文工程
  - 工具调用
  - Python
categories:
  - agent-trace-and-guardrails
---

## 导语

本地小模型跑 Agent 时，最容易被忽略的开销不是回答，而是「开场白」：系统提示加上几十个工具的 JSON Schema，还没开始干活就吃掉三四千 token，在 32k 以下的上下文里近乎致命。Reddit r/LocalLLaMA 上关于极简 coding agent `kon` 的讨论正切中这一点——它的系统提示约 215 tokens、工具定义约 600 tokens，并且文件工具遵循 gitignore、做体积截断。今天实现的 `tool-schema-budgeter` 把这几条工程经验收拢成一个可按预算编译的工具注册表：倒排索引按需召回、常驻工具优先、token 超预算硬裁剪，并附带防越界、防膨胀的本地文件读取器。

## 参考项目与出处

- **kuutsav/kon**（r/LocalLLaMA「I created yet another coding agent, it's tiny and fun」）：https://github.com/kuutsav/kon 、https://www.reddit.com/r/LocalLLaMA/comments/1rblce7/i_created_yet_another_coding_agent_its_tiny_and/ —— 极小提示词、工具定义预算意识、遵循 gitignore 的文件工具与体积截断。
- **agno-agi/agno**：https://github.com/agno-agi/agno —— 轻量可组合的 Agent 与工具抽象。

我只借鉴「预算约束 + 按需加载 + 文件读取防护」的设计原则，用纯标准库独立实现。

## 核心架构

实现在 `src/schema_budgeter.py`（318 行），分六块。

**ToolSpec** 描述工具名、描述、JSON 参数定义、召回关键词与 `always_on` 标记，`token_cost()` 用中英混排估算函数计算 schema 的词元成本。估算逻辑是：英文词与数字约 1 token、汉字约 1.5 token、标点按 0.35 折算，零依赖且对预算裁剪足够保守。

**tokenize** 使用正则 `[a-z0-9]+|[\u4e00-\u9fff]`，英文按词、中文按单字切分，过滤「的、了、请、the」等停用词。这里特意没有做中文分词库依赖：单字召回虽然会引入少量噪声（「项目」会同时命中「项目 A」和「项目 B」），但配合排序足够把真正相关的工具顶到前面，且保证纯标准库可跑。

**ToolRegistry** 维护 `term -> {tool_name}` 倒排索引。`compile(query, extra_names)` 先给 `always_on` 工具占位，再按召回得分依次装入预算，装不下的记入 `dropped` 而不是静默截断，最后返回选中列表、实际 token、预算与完整 schema 文本；`stats()` 汇总编译轮次、平均 token 与溢出拒绝次数。

**BudgetPlanner** 按上下文上限、回答预留与安全系数规划每轮工具预算；**schema_diff** 比较相邻两轮工具集变化；**ToolCallLedger** 记录调用成功率和 token 消耗。

**GuardedFileReader** 是文件读取防护：先解析路径并检查是否越出项目根，再按忽略集合（`.git`、`__pycache__`、`.work`、`node_modules`、`.` 开头文件）拒绝，最后按 `max_bytes` 与 `max_lines` 双重截断。顺序不能反——早期版本先判断「以 `.` 开头」，结果 `../secret.txt` 被误报成 ignored 而不是 escape，越界拦截语义就丢了。

## 关键实现要点

预算编译的取舍是「宁可少给工具，绝不超过预算」：如果核心工具本身已经超过预算，宁可返回空选择并留下 dropped 记录，也不把超长 schema 塞进提示词。调用方可以通过 `extra_names` 强制指定本轮必用工具，但在严格预算下仍需满足上限。

```python
for spec, _ in ranked:
    if any(c.name == spec.name for c in chosen):
        continue
    cost = spec.token_cost()
    if used + cost <= self.max_tokens:
        chosen.append(spec)
        used += cost
    else:
        dropped.append(spec.name)
```

文件读取返回结构化字典而非直接抛异常，让 Agent 能根据 `reason`（`escape / ignored / missing`）自行决定下一步，而不是被一次异常打断整个循环。

路径校验也做过一轮修正：`is_ignored` 原本把所有以点号开头的路径片段都当成隐藏文件，结果 `../secret.txt` 里的 `..` 先被判为 ignored，越界检测反而没有机会触发，错误信息具有误导性。现在改为先做根目录越界解析，只有确认路径落在工作区内才应用忽略规则，并把 `..` 排除在隐藏片段之外。截断策略则是字节与行数双上限：先按 `max_bytes` 读原始字节再解码，防止单个超长行一次性吃掉全部上下文；再按 `max_lines` 切片并明确返回 `truncated` 标志，让 Agent 知道需要继续分页读取而不是误以为文件就这么多行。

## 运行效果

运行 `python src/schema_budgeter.py`，实测输出：

```
注册工具: 6  单轮预算: 260 tokens
查询: 运行单元测试验证修改
  选中: ['read_file', 'run_tests', 'write_file', 'grep_search']
  tokens=192/260  超预算丢弃: []
预算规划: 本轮工具预算 556 tokens / {'context_limit': 1024, 'response_reserve': 256, ...}
工具集差异: {'added': [], 'removed': ['git_diff'],
             'kept': ['grep_search', 'read_file', 'run_tests', 'write_file']}
忽略文件测试: {'ok': False, 'reason': 'ignored', 'path': '.gitignore'}
越界路径测试: {'ok': False, 'reason': 'escape', 'path': '../secret.txt', ...}
```

`python -m unittest discover -s tests` 共 17 项断言全过，覆盖 token 估算、中英切分、倒排召回、预算硬约束与溢出记录、截断读取、忽略规则、路径越界与预算规划。

![真实运行输出](../../assets/tool-schema-budgeter/01-demo-output.png)

![unittest 测试结果](../../assets/tool-schema-budgeter/02-unittest-result.png)

## 与参考项目的差距

kon 是完整的交互式 coding agent，工具定义直接面向真实模型协议；本项目只做工具 schema 的选择与编译层，不发起模型调用、不动态改写工具描述以压缩长度、也不解析真实的 `.gitignore` 文件（目前是内置忽略集合）。token 估算不是精确 tokenizer，中文按单字切分在长查询下召回精度有限。它的价值在于把「预算」从口头约束变成可断言、可测试的硬机制。

## 源码仓库链接

https://github.com/myzhgjb/tool-schema-budgeter

## 小结

上下文工程不是等模型变强，而是别把没用的东西塞进窗口。按查询召回工具、给预算划硬线、给文件读取加护栏，这三件事做扎实，小模型也能更稳地跑完一个完整的 Agent 回合。
