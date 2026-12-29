---
title: "工具输出 11337 字节只回 459 字节：context-spill-index 溢出索引实战"
date: 2026-12-29
tags: [AI Agent, 上下文工程, SQLite, BM25, Python]
categories: [agent-policy-and-resilience]
---

## 导语

编码 Agent 读日志、跑测试、抓接口，每个工具结果都整段塞进上下文，几千 token 很快就被噪声占满。本项目解决的是「工具输出卸载」：超阈值全文不进上下文，落入本机 SQLite 倒排索引，只回传句柄、首尾摘要和检索提示，需要细节时再按需取回几行。

## 参考项目与出处

- **mksglu/context-mode**：https://github.com/mksglu/context-mode —— 通过 PreToolUse/PostToolUse 钩子拦截大输出，全文写入本机 `~/.context-mode/context.db`，用 SQLite FTS5 + BM25/RRF 检索，并提供 Code Mode 与 ≤2KB 压缩状态块。
- **cocoindex-io/cocomem**：https://github.com/cocoindex-io/cocomem —— 直接索引各编码 Agent 的会话日志，不在写入时决定「记什么」，把取舍推迟到查询时。
- **akitaonrails/ai-memory**：https://github.com/akitaonrails/ai-memory —— 会话结束编译成 Markdown wiki，按访问频率加权留存。

## 核心架构

- **SpillConfig / tokenize**：内联阈值（默认 4096 字节）、摘要长度与状态块预算；正则 `[a-z0-9]+|[\u4e00-\u9fff]` 中英统一切分，中文按单字索引，避免英文正则漏掉中文关键词。
- **SpillStore**：SQLite 三表 `records / postings / vocab`，写入时构建词频与文档频率，查询时按 BM25 打分。
- **按需取回三件套**：`search(query)` 返回得分最高的命中行；`select_lines(handle, pattern)` 做 Code Mode 式确定性筛选，只把命中行回上下文；`extract_field(handle, key)` 从卸载的 JSON 里只取一个字段。
- **resume / stats**：生成不超过预算的会话压缩状态块，保留 `ctx_get:<id>` 指针；统计记录数、UTF-8 字节数与词表规模。

## 关键实现要点

BM25 排序用标准库 sqlite3 即可完成，不必引入外部检索引擎。关键是查询时按文档长度归一化，否则长日志会天然占优：

```python
idf = math.log(1 + (n - df + 0.5) / (df + 0.5))
dl = len(post["raw"]) / avg_len
norm = tf * (k1 + 1) / (tf + k1 * (1 - b + b * dl))
scores[rid] = scores.get(rid, 0.0) + idf * norm
```

`ingest` 是上下文账本的入口：小输出原样返回，大输出入库后只回摘要与句柄，并显式给出下一步检索提示。这样模型不会「看不见」被卸载的数据，而是知道该用哪个工具取回哪一段：

```python
if raw_bytes <= self.config.max_inline_bytes:
    return IngestResult(False, "", raw, raw_bytes, raw_bytes, 0)
...
handle = f"ctx_get:{record_id}"
context_text = (
    f"[{handle} tool={tool} bytes={raw_bytes} lines={len(raw.splitlines())}]\n"
    f"{summary}\n"
    f"提示: 用 search(关键词) / select_lines(正则) / extract_field(字段) 按需取回..."
)
```

统计原始字节时用 `LENGTH(CAST(raw AS BLOB))` 而不是 `LENGTH(raw)`，因为 SQLite 的 `LENGTH(text)` 返回字符数，对中文日志会低估真实占用。

## 运行效果

实测命令：`python src/spill_index.py`，`python -m unittest discover -s tests`（14 项全过）。

![溢出索引真实运行输出](../assets/context-spill-index/01-demo-output.png)

![溢出索引单元测试结果](../assets/context-spill-index/02-unittest-result.png)

实测 162 行、11337 字节的测试日志被压缩为 459 字节回传（节省 95.95%），`search("连接超时 worker-4")` 直接命中 3 条 ERROR 行；`select_lines` 只回传 3 行原文；会话压缩状态块仅 184 字节，仍保留 `ctx_get:1` 与元数据；400 条记录的 JSON 响应可通过 `extract_field` 直接取到 `service = agent-gateway`。

## 设计取舍与边界条件

**阈值 trade-off**。内联阈值设成 4096 字节，是因为小于这个尺寸的输出通常本身就是结论（例如一段配置、一条错误栈），再走句柄反而多一次工具往返；超过阈值后，摘要控制在 360 字符，保证回传不随原始日志线性膨胀。实测 11337 字节只回 459 字节，节省 95.95%，但摘要保留首尾各行与总行数，模型仍能判断「这是什么、有多长、要不要展开」。

**为什么自维护倒排表而不是直接上 FTS5**。SQLite 的 FTS5 在不同 Python 构建环境下不一定启用，且默认分词器对中文单字不友好。用标准库 `re` 做 `[a-z0-9]+|[\u4e00-\u9fff]` 切分，再把词频、文档频率与 BM25 参数控制在 30 行代码里，能保证 Windows 与 Linux 行为完全一致；代价是检索吞吐远不如 FTS5 的 C 实现，面对 tens of thousands 条记录需要换索引引擎。

**按需取回优于预摘要**。写入时就用模型总结一遍全文，会把未来才需要的信息提前丢掉，而且每次工具调用都多一次模型开销。本项目改为「写入只建索引、查询才决定看哪几行」：`select_lines` 用确定性正则筛出命中行，`extract_field` 直接从 JSON 取值，两者都不消耗模型推理，结果可复现、可单测。这与 cocomem 主张的「把决定推迟到查询时」是一致的。

**状态块与预算硬约束**。`resume` 会按 `state_budget_bytes` 对 UTF-8 字节硬截断，避免多轮压缩后状态块自己变成新的上下文负担；截断按字节切片后解码时忽略尾部残字节，保证输出始终是合法字符串，不会出现乱码导致后续解析失败。

**边界与局限**。句柄格式 `ctx_get:<id>` 只在单个 SQLite 库内有效，没有跨会话签名与权限隔离；`select_lines` 的正则由调用方提供，若把不受信任的模型输出直接当正则使用，可能出现灾难性回溯，生产环境应限制复杂度或改用简单子串匹配。

## 与参考项目的差距

context-mode 已接入 11 款主流编码 Agent 的钩子，支持 FTS5 双表、RRF 融合、Code Mode 沙箱执行与统计报表；本项目只提供可独立调用的库，未实现宿主钩子，也不执行模型编写的代码，中文切分为单字而非分词器。优势是零外部依赖、BM25 与压缩率都可以直接断言，适合嵌入自己的工具层做上下文治理。

## 源码仓库链接

https://github.com/myzhgjb/context-spill-index

## 小结

上下文治理不是把历史一刀切掉，而是把「全文」与「上下文视图」分离：全文留在本地索引，视图保持几百字节，再配上检索与指针续接。这个 347 行项目验证了这条路径的基本收益，在真实 Agent 中只需替换宿主钩子即可落地。
