---
title: "默认拒绝、进程树继承：default-deny-fence 围栏策略实战"
date: 2026-12-29
tags: [AI Agent, 安全沙箱, 默认拒绝, 进程树, Python]
categories: [agent-policy-and-resilience]
---

## 导语

让 Agent 在宿主机器上直接执行 Shell 与文件工具，最大风险不是单条命令判断失误，而是它能派生子进程、换个路径或域名绕过逐次工具检查。本项目实现一个默认拒绝的文件与网络围栏策略求值器：策略绑定整个进程树，子进程自动继承，拦截尝试进入脱敏违规账本。

## 参考项目与出处

- **anthropics/sandbox-runtime**：https://github.com/anthropics/sandbox-runtime —— OS 层默认拒绝沙箱（macOS Seatbelt、Linux bubblewrap、Windows 专用用户 + WFP），限制施加于整个进程树；文件读默认允许并支持 `denyRead / allowRead`，写默认拒绝且 `denyWrite` 优先，网络默认全拒仅放行域名白名单。
- **nolabs-ai/nono**：https://github.com/nolabs-ai/nono —— 内核强制的 Agent runtime security，覆盖 Agent 本体、工具、凭据与 skills。

## 核心架构

- **FencePolicy**：`denyRead / allowRead / allowWrite / denyWrite / allowedDomains / deniedDomains / allowUnixSockets / allowHttpOnly`，路径支持 `~` 展开、目录前缀与 glob，域名支持 `*.example.com` 与 `host:port`。
- **路径与域名匹配**：`normalize_path` 统一分隔符并判定越出根目录；`match_path` 按「路径段数 ×10 − 通配符数」选最具体规则；`match_domain` 中精确匹配与端口约束优先于后缀通配。
- **Fence**：读默认允许、`allowRead` 覆盖 `denyRead`；写默认拒绝、`denyWrite` 覆盖 `allowWrite`；网络默认全拒、黑名单优先于白名单；`allow_http_only` 可阻断非 HTTP 的原始 TCP 外联。
- **ProcessTreeFence**：`spawn` 建立父子关系并继承策略 ID，`evaluate` 累积决策与违规账本，`redact_command` 脱敏命令行中的 token 与密钥。

## 关键实现要点

读写两套相反的默认与优先级，是这套模型最容易写反的地方。读是「先拒后放」，写是「先放后拒」：

```python
def check_read(self, path):
    deny = match_path(path, self.policy.deny_read, self.policy.root)
    if deny:
        allow = match_path(path, self.policy.allow_read, self.policy.root)
        if allow and _specificity(allow) >= _specificity(deny):
            return FenceDecision(True, ..., f"allowRead:{allow}", "allowRead 覆盖 denyRead")
        return FenceDecision(False, ..., f"denyRead:{deny}", "命中读取黑名单")
    return FenceDecision(True, ..., "read.default", "读默认允许")

def check_write(self, path):
    if match_path(path, self.policy.deny_write, self.policy.root):
        return FenceDecision(False, ..., "denyWrite 优先于 allowWrite")
    allow = match_path(path, self.policy.allow_write, self.policy.root)
    ...
    return FenceDecision(False, ..., "write.default", "写默认拒绝")
```

违规账本必须脱敏，否则记录「Agent 试图带着密钥外联」反而把密钥写进日志：

```python
def redact_command(command: str) -> str:
    return re.sub(r"(?i)(--token[=\s]+|Authorization:\s*|sk-[A-Za-z0-9]{6,})\S*", "<redacted>", command)
```

## 运行效果

实测命令：`python src/fence.py`，`python -m unittest discover -s tests`（18 项全过）。

![默认拒绝围栏真实运行输出](../assets/default-deny-fence/01-demo-output.png)

![默认拒绝围栏单元测试结果](../assets/default-deny-fence/02-unittest-result.png)

实测 4 个进程、13 次检查：放行 5 次、拦截 8 次；`README.md` 走 `read.default`，`.ssh/id_rsa` 命中 `denyRead:.ssh`，`secrets/public-note.txt` 因 `allowRead` 更具体而放行，`data/readonly/report.json` 被 `denyWrite` 拦下，`../escape.txt` 因路径越界被拦；`https://api.github.com/repos` 放行，`https://evil.example.com/collect` 与 `tcp://api.github.com:22` 均被拦；子进程 103 与父进程 102 继承同一策略 `strict-dev`，`--token sk-ABCD123456` 在账本中已变成 `<redacted>`。

## 设计取舍与边界条件

**路径越界优先于一切白名单**。`normalize_path` 用 `os.path.normpath` 规范化后，通过 `os.path.commonpath` 判定目标是否仍在 `root` 内；`../escape.txt` 与 `~/.ssh/id_rsa` 在实测中都以 `path.escape` 直接被拦，不再进入 `allowRead / allowWrite` 匹配。这一步必须先做，否则一条宽泛的 `allowRead: ["**"]` 可能把路径穿越也放行。

**具体度决定冲突结果**。读写两套相反优先级里，最微妙的是「黑名单宽、白名单窄」。例如 `denyRead` 有 `secrets/*`，而 `allowRead` 有 `secrets/public-note.txt`；我们按 `_specificity` 计算路径段数并减去通配符数，只有当 `allowRead` 的具体度不低于 `denyRead` 时才覆盖它。实测 `secrets/private.txt` 被 `denyRead:secrets/*` 拦下，`secrets/public-note.txt` 则被 `allowRead` 放行，符合最小例外的直觉。

**网络默认全拒与 HTTP-only 开关**。DNS 解析后的 IP、端口与协议都会参与决策：`*.pypi.org:443` 在 443 端口放行、80 端口拒绝；`allow_http_only=True` 时即使域名在白名单里，`tcp://api.github.com:22` 也会被 `net.http_only` 拦下。这样即便 Agent 试图用非 HTTP 协议外传数据，白名单也不会变成通用出网通道。

**进程树继承而非逐次判断**。策略通过 `spawn(pid, parent, command)` 绑定到进程树，子进程 103 由 102 派生后自动继承 `strict-dev`；`descendants(100)` 能直接列出全部受控后代。这个模型的价值在于：即使 Agent 通过 bash 再起一层子命令，围栏范围也不会漏掉它，与逐次工具调用旁路判断有本质区别。

**违规账本的脱敏与计数**。`evaluate` 每次决策都会追加到 `decisions`，只有拒绝才写入 `violations`，并记录 `pid`、继承的 `fence_id`、脱敏后的命令行、目标与命中规则。`report()` 汇总进程数、检查数、放行/拦截数与根进程后代数量，便于在自动化测试里断言「策略生效且没有漏判」；`redact_command` 同时覆盖 `--token`、`Authorization:` 与 `sk-` 前缀密钥，实测命令行里的 `sk-ABCD123456` 被完整替换。

**边界与局限**。本实现只做策略求值与账本记录，不调用 Seatbelt、bubblewrap 或 WFP，因此无法在内核层阻止真实进程读写；域名匹配基于目标字符串而非解析后的 IP，存在 DNS 重绑定风险；Windows 与 POSIX 的路径语义差异也只做了 `normpath` 统一。生产落地应把 `Fence.evaluate` 作为前置决策层，再由 OS 级沙箱执行强制。

## 与参考项目的差距

sandbox-runtime 通过 Seatbelt、bubblewrap 和 Windows Filtering Platform 在内核/系统层强制隔离，本项目仅做策略判定与进程树模型，无法阻止已启动进程真正打开文件，也不能代理真实 HTTP 流量；通配与域名规则是简化子集。优势是跨平台零依赖、优先级语义与脱敏账本可完整单测，适合作为策略层原型或接入真实 OS 沙箱前的规则验证器。

## 源码仓库链接

https://github.com/myzhgjb/default-deny-fence

## 小结

沙箱设计的第一原则是「默认不给」，第二原则是「边界跟着进程树走」，第三原则是「违规要留证但不能泄密」。这个 363 行项目把三条原则收敛成可执行的策略引擎，为后续接 OS 级原语打好了规则基础。
