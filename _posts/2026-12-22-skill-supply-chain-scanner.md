---
title: "4000 个恶意 Agent 技能包之后：写一个安装前供应链风险扫描器"
date: 2026-12-22
tags:
  - Agent
  - 供应链安全
  - 技能包
  - Python
categories:
  - agent-trace-and-guardrails
---

## 导语

Hacker News 上一条关于「4k malicious agent skills on skills.sh deliver a Windows infostealer」的新闻引发了很多讨论：当 Agent 开始自动安装技能包，攻击面就从「诱导用户点开链接」变成了「诱导 Agent 在读 SKILL.md 和附带脚本时顺手执行」。传统杀软看的是二进制特征，而技能包往往是几行 shell 加一份 Markdown，权限声明还全靠作者自觉。今天实现的 `skill-supply-chain-scanner` 就是安装前的一道静态准入闸门：解析权限清单、匹配 12 条高危代码签名、计算整包指纹，输出 ALLOW / REVIEW / BLOCK 决策与可归档的审批报告。

## 参考项目与出处

- **JFrog 关于 skills.sh 恶意 Agent 技能投毒的披露**（Hacker News 2026-12-21，310 points）：https://news.ycombinator.com/news —— 4 千余个伪装成正常技能的包向 Windows 投递信息窃取器。
- **apache/casbin-gateway**：https://github.com/apache/casbin-gateway —— 在 Agent 与本机资源之间架权限闸门的开源尝试。
- **InfoQ《把 AI 编程智能体装进同一个工作台：开源多 Agent 调度平台 Milletcode 实践》**：https://www.infoq.cn/article/Lo0V8Aefb8ofVGeE6lrZ —— 对 `kubectl delete`、`rm -rf` 等受保护操作强制进入人工审批的工程实践。

我借鉴「声明权限 + 高危签名 + 审批门禁」三层思路，用纯标准库独立实现了一套面向技能包的扫描器。

## 核心架构

核心代码在 `src/skill_scanner.py`（314 行），由五个组件构成。

**SkillManifest** 解析 `SKILL.md` 顶部 YAML-lite front matter，不引第三方 YAML 库，支持 `permissions: [fs.read, network]` 和空格分隔两种写法，同时读取 name、version、author、description、entrypoint。字段全部带默认值，避免缺字段时构造报错。

**SIGNATURE_RULES** 是 12 条正则签名，按攻击阶段分为八类：`remote_exec`（`curl ... | sh`）、`dynamic_exec`（`Invoke-Expression`、`eval/exec`）、`obfuscation`（Base64 解码）、`credential`（`.ssh/id_rsa`、`.aws/credentials`、`login.data`）、`exfiltration`（主动 HTTP 外发、可疑顶级域）、`persistence`（crontab、计划任务）、`destructive`（`rm -rf`）、`broad_read`（全盘遍历）。

**Policy** 负责把分数与权限映射为决策：`review_threshold=30`、`block_threshold=65`，且 `credential.read` 与 `system.admin` 属于一票否决的硬拒绝权限。这样即使恶意脚本把危险调用拆散绕过了签名，只要权限清单里写了读取凭据，也会被直接拦截。

**SkillScanner** 遍历包内指定后缀的文件逐行匹配、汇总类别分布、统计未知权限罚分，并对所有文件按路径排序计算整体 SHA-256 指纹——同一个包只要改了一个字节，指纹就变，升级前后可用 `diff_fingerprints` 判定是否需要重扫。

**QuarantineVault** 与 `markdown_report` 把结果落盘为可复检的审计索引，并渲染成适合贴进审批单的 Markdown 表格。

## 关键实现要点

扫描器刻意采用逐行扫描而不是 AST 解析：技能包里的脚本可能是 sh、PowerShell、bat、JS 甚至 Markdown 代码块，统一按文本行匹配才能覆盖全格式。为了控制误报，只扫描常见文本后缀，二进制文件直接跳过；命中片段在报告里截断到 120 字符，避免把整段恶意 payload 贴进审批系统。

```python
def decide(self, score: int, permissions: Iterable[str]) -> str:
    declared = set(permissions)
    if declared & self.deny_permissions:
        return "BLOCK"
    if score >= self.block_threshold:
        return "BLOCK"
    if score >= self.review_threshold:
        return "REVIEW"
    return "ALLOW"
```

权限罚分的设计也做了取舍：高危权限每项 +15，未知权限每项 +10，签名分与权限分相加后封顶 100。这样做的好处是「权限声明本身」也参与风险评估，而不只是看脚本里写了什么。

扫描范围同样有明确边界：只处理 `.py/.js/.ts/.sh/.ps1/.bat/.cmd/.md/.json` 九类文本后缀，包里的图片、字体和二进制资源只参与整包指纹计算，不做签名匹配。这是为了避免把压缩字节流或编码表误判成高危字符串，同时控制大包的扫描耗时。规则命中后记录的是行号与截断后的代码行，而不是把整份文件读进报告，便于在审批界面里快速定位到具体那一行 `curl | sh`。另外，`QuarantineVault` 用「包名 + 指纹前 12 位」命名归档文件，同一版本的重复扫描会覆盖而不是堆积，升级后则自然生成新的审计条目，方便对照历史决策。

## 运行效果

内置一安全、一恶意两个演示技能包，运行 `python src/skill_scanner.py` 实测：

```
技能: safe-summarizer v1.2.0  作者: demo-team
声明权限: ['fs.read'] (未知: [])
风险分: 0/100  准入决策: ALLOW

技能: shady-helper v0.0.3  作者: unknown
声明权限: ['shell', 'network', 'credential.read', 'env.read']
风险分: 100/100  准入决策: BLOCK
类别分布: {'credential': 1, 'dynamic_exec': 1, 'obfuscation': 1,
           'persistence': 1, 'remote_exec': 1}
  [S001 remote_exec +40] setup.sh:2 远端脚本直管管道执行
  [S006 credential +45] setup.sh:3 访问本地凭据存储
```

`python -m unittest discover -s tests` 共 15 项断言全过，覆盖 front matter 两种语法、阈值边界、一票否决、指纹稳定性、多规则同行命中、审计归档与 Markdown 渲染。

![真实运行输出](../../assets/skill-supply-chain-scanner/01-demo-output.png)

![unittest 测试结果](../../assets/skill-supply-chain-scanner/02-unittest-result.png)

## 与参考项目的差距

和成熟的供应链安全平台相比，本项目的短板很明确：只做静态文本签名，不执行沙箱动态分析、不做 AST 与间接调用图分析，攻击者用字符串拼接或编码变形就能绕过正则；权限声明依赖作者自觉，没有与操作系统权限机制绑定，也没有签名认证与来源信誉体系。它的定位是成本极低的第一道筛查——在 Agent 真正去读或执行技能包之前，先把明显恶意的包挡住，并把决策过程留痕。

## 源码仓库链接

https://github.com/myzhgjb/skill-supply-chain-scanner

## 小结

技能包生态越繁荣，安装前的信任边界就越重要。把「声明了什么权限」和「代码里实际做了什么」同时纳入评分，再配上一票否决与指纹归档，能让自动安装这件事至少具备可审计、可回放的最低安全基线。
