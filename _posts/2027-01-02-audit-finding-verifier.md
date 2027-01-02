---
title: "别让 Agent 的安全报告只剩噪音：四阶段发现复核管线"
date: 2027-01-02
tags: [agent, security, audit, python, 误报过滤]
categories: [42-agent-runtime-primitives]
---

# 别让 Agent 的安全报告只剩噪音：四阶段发现复核管线

## 导语

用 Agent 做代码安全审计，最棘手的往往不是「找不到问题」，而是报告里混进大量似是而非的条目：证据行号差一行、引用的字符串与真实源码不符、把注释里的 `eval(...)` 当成可执行入口、PoC 触发条件和规则关注的 sink 毫无关系。下游若直接消费这些发现，人工复核成本会迅速吞掉自动化带来的收益。

`audit-finding-verifier` 实现的不是扫描器，而是放在扫描器与工单系统之间的一道独立复核门禁：对每条发现做 schema、证据、复现条件、严重级别四阶段核验，给出确认/待定/拒绝结论与明确误报归因，输出机器可读 JSON 报告。全程离线、不执行任何攻击载荷。

## 参考项目与出处

- **cloudflare/security-audit-skill**（面向编码 Agent 的多阶段安全审计技能，强调独立验证与机器可读发现输出）：https://github.com/cloudflare/security-audit-skill
- 出处：TolsAI AI Agent 分类榜（2027-01-02 更新）：https://www.tolsai.com/zh/rankings/category?category=ai-agent&page=1

参考项目侧重「怎么组织审计流程并产出发现」，本项目重写的是「拿到发现后怎么独立验证」，二者是上下游关系。

## 核心架构

- **SourceFile**：虚拟源码快照，按行号读取内容，让验证完全脱离真实文件系统，便于构造确定性的回归用例。
- **DetectionRule**：声明正则模式、基准严重级、是否需要 PoC、关键 sink token、注释抑制开关；注册时编译正则，非法表达式立即报错。
- **Finding**：上游发现载荷，含 ID、标题、严重级、文件、行号、规则 ID、证据片段与 PoC 元数据。
- **AuditVerifier**：四阶段短路裁决，记录每阶段日志、置信分与 `fp_reason`，并可导出完整报告。

## 关键实现要点

四阶段顺序不能乱：先廉价校验、后昂贵判断，任何一步失败都立即返回带归因的拒绝结论。

1. **schema**：严重级、行号、标题、规则注册与目标文件是否存在；
2. **evidence**：行号必须在文件范围内，声明的证据片段必须真的出现在该行，且该行命中规则正则；若该行是注释（`#` / `//` / `/*`）且规则开启了抑制，直接判 `comment_only`；位于 `tests/` 或含 `test_`、`fixture`、`mock` 的路径会扣 10 分；
3. **reproduce**：对 `requires_poc=True` 的高危规则，PoC 必须提供 `trigger`，且 `trigger` 文本要覆盖规则的 `sink_token`；如果上游标注 `reachable=False`，额外扣 25 分；
4. **calibrate**：`reachable=False` 降两级，测试夹具降一级，有效 PoC 且非测试文件升一级；最终按 70 / 40 分阈值分成 `confirmed / uncertain / rejected`。

置信分设计为 `schema 20 + evidence 30 + PoC 30/15/30 + calibrate 10`。注意「静态证据充分但规则无需动态 PoC」走 30 分支——硬编码密钥这类发现不该因为没有 PoC 就被打成待定；「高危规则有 PoC 要求却没给 trigger」则停在 reproduce 阶段并给出 `poc_missing`。

```python
if rule.requires_poc and not trigger:
    return self._finish(f, stage, "uncertain", score + 10,
                        reasons + ["高危规则要求提供触发条件 PoC"], "poc_missing")
if trigger and expected and expected.lower() not in trigger.lower():
    return self._finish(f, stage, "rejected", score,
                        reasons + ["PoC 触发条件未覆盖规则的关键 sink"], "poc_mismatch")
```

## 运行效果

执行 `python src/finding_verifier.py --demo` 的真实结果节选：

```
=== audit-finding-verifier · 真实运行 ===
--- 四阶段复核明细 ---
  F-1 confirmed 分数= 90 级别=high->critical 终止阶段=calibrate ...
  F-3 confirmed 分数= 80 级别=critical->critical 终止阶段=calibrate ...
  F-4 rejected  分数= 50 级别=high->high    终止阶段=evidence  comment_only
  F-5 rejected  分数= 20 级别=high->high    终止阶段=evidence  evidence_mismatch
  F-6 confirmed 分数= 70 级别=high->medium  终止阶段=calibrate ...
复核摘要: {"findings": 6, "rules": 3, "files": 2, "confirmed": 4, "uncertain": 0, "rejected": 2, "false_positive_rate": 0.333}
```

6 条上游发现里，2 条明确误报被拦下，测试夹具里的 `eval` 严重级从 high 校准到 medium，而带有效 PoC 的真实风险从 high 升到 critical。17 项 unittest 全部通过。

![真实运行输出](../assets/audit-finding-verifier/01-demo-output.png)

![单元测试结果](../assets/audit-finding-verifier/02-unittest-result.png)

### 设计取舍与边界条件

把复核器做成完全离线的状态机，是刻意换取确定性与可单测性：同一批源码快照、规则与发现，无论跑多少次都得到完全一致的分数和归因，不依赖网络、沙箱或模型心情。由此也带来几个明确边界。首先，`SourceFile` 是调用方提供的文本快照，复核器不负责保证快照与磁盘真实文件同步；接入生产时应先对仓库做一致性哈希或签出固定 commit，再构造快照，避免审计的是旧代码。其次，`requires_poc` 的 PoC 检查只做静态字段一致性（trigger 是否覆盖 sink），绝不会执行 trigger 文本；因此 `confirmed` 的准确含义是「证据链自洽且具备可复核的触发声明」，不等于动态漏洞已复现。再次，注释抑制只识别 `#`、`//`、`/*` 开头的行，对多行块注释中间行、字符串里的伪代码或模板字符串没有完整 AST 级判断，这部分仍需结合语言解析器增强。最后，置信分阈值 70/40 是经验值，不同团队的误报容忍度不同，可以通过构造 `AuditVerifier(min_confirmed_score=..., min_uncertain_score=...)` 调整，而不必改动阶段逻辑。

## 与参考项目的差距

cloudflare/security-audit-skill 是完整的多阶段审计技能，包含发现生成、上下文收集与报告组织；本项目只处理「已有发现的独立复核」，不做代码扫描、不发起网络或沙箱动态执行。复现阶段只验证 PoC 声明与规则 sink 的静态一致性，因此 `confirmed` 表示「证据链自洽」，不等于动态可利用性已证明。优势是零依赖、判定路径与误报原因完全可追溯，适合作为进入人工工单前的确定性门禁。

## 源码仓库链接

https://github.com/myzhgjb/audit-finding-verifier

## 小结

安全 Agent 的价值不取决于它能报出多少条 finding，而取决于报出来的有多少经得起复核。把「证据核对、误报归因、严重级校准」写成独立且可单测的管线，能让自动化审计从制造噪音变成真正可消费的工单来源。
