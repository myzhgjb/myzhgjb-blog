---
title: "LLM 返回的 JSON 总是脏的：写一个保守的结构化输出校验器"
date: 2026-12-19
tags:
  - Agent
  - 结构化输出
  - 数据校验
  - Python
categories:
  - agent-evalops
---

## 导语：结构化输出的"最后一公里"最容易崩

让 LLM 返回 JSON 已经不稀奇，但让它返回**完全合规**的 JSON 仍然很难：数字写成字符串、必填字段漏了、多塞了个 `debug_info`。下游 `json.loads` 之后直接取字段，一个类型不对整条链路就断。

`output-contract-validator` 是输出的最后一道闸：用声明式契约校验，逐字段诊断，并做**保守自修复**——能安全转的类型转、有默认值补、未知字段剔，修完重新校验。纯标准库，不用 pydantic。

## 参考项目与出处

- pydantic/pydantic-ai（https://github.com/pydantic/pydantic-ai）：类型化 Agent 输出
- openai/openai-agents-python（https://github.com/openai/openai-agents-python）：结构化输出

出处来自 GitHub Trending AI Agents 榜单、Hacker News 的 Show HN 帖，以及国内 CSDN 上大量 Agent 结构化输出实践。本项目只借鉴"schema 约束 + 校验"理念，代码完全独立重写，不引入任何第三方校验库。

## 核心架构

- **Contract / FieldSpec**：字段契约，`type` 支持 string/integer/number/boolean/array/object，另可声明必填、默认值、枚举、数值范围、正则、数组元素类型。
- **ContractValidator**：校验器，先检未知字段，再逐字段查类型/枚举/范围/正则，产出 `ValidationResult`（issues + repaired + repair_log）。
- **ContractRegistry**：契约注册表，按名取用，`batch_validate` 返回通过率与失败下标。

## 关键实现要点

自修复的关键词是"保守"——只做有把握的转换，猜不出来就不动。`_coerce` 只处理几种安全模式：

```python
if spec.type == FieldType.INTEGER:
    if isinstance(value, str) and re.fullmatch(r"-?\d+", value.strip()):
        return True, int(value)
    if isinstance(value, float) and value.is_integer():
        return True, int(value)
if spec.type == FieldType.ARRAY and isinstance(value, str):
    parsed = json.loads(value)
    if isinstance(parsed, list):
        return True, parsed
```

校验操作在副本上进行，不污染原始数据；修复后递归重校一次，`valid` 反映的是修复后的真实状态：

```python
work = dict(data)
# ... 逐字段校验/修复 ...
recheck = self.validate(work, repair=False) if repair and work != data else None
valid = recheck.valid if recheck else (len(issues) == 0)
```

**设计取舍**：不做语义推断。比如无法把"大概 88"解析成数字——宁可报出来让上层重试，也不猜一个可能错的值。对下游系统来说，可预期的失败比静默的错误更安全。

## 运行效果

演示脏输入：`score="88"`（字符串）、`tags='["a","b"]'`（JSON 字符串）、多余 `debug_info`、缺 `success`。严格校验报 4 个问题判定 False；自修复后转成 `score=88.0`、`tags=["a","b"]`、补 `success=False`、剔除多余字段，判定 True。

![Demo 实跑输出](../../assets/output-contract-validator/01-demo.png)

26 项单元测试全部通过：

![unittest 验证](../../assets/output-contract-validator/02-tests.png)

## 与参考项目的差距

pydantic-ai / OpenAI structured outputs 与模型深度集成（JSON Schema 约束解码、失败重试提示回灌），本项目是后处理校验，不参与生成。不支持嵌套 object 递归契约、联合类型、`$ref`、条件约束，也没有校验耗时统计。

## 源码仓库

https://github.com/myzhgjb/output-contract-validator

## 小结

结构化输出的可靠性，一半靠模型，一半靠闸门。一个保守、可解释、不猜的校验器，能让脏数据止步于入口，而不是污染整个链路。
