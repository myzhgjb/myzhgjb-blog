---
title: "多个 API Key 不够用？写了个自动轮换+错误分类的调度器"
date: 2026-12-09
tags:
  - Agent
  - API
  - 限流
  - Python
categories:
  - agent-mechanisms
---

# 多个 API Key 不够用？写了个自动轮换+错误分类的调度器

批量跑 Agent 时最扫兴的不是模型笨，而是凌晨三点被 429 限流打断、
或者某个 key 悄悄额度耗尽。商业做法是把多个 key 池化、出错自动换。
今天这个项目就把这一层单独实现出来：轮询选 key、按错误码分类处理、指数退避、模型回退链，
而且密钥永不落日志、零遥测。

## 参考项目与出处

参考 Reddit r/LocalLLaMA 上的开源项目 **blank**（https://www.reddit.com/r/LocalLLaMA/comments/1xqv1d1/i_built_blank_an_opensource_localfirst_desktop/），
一个 MIT 协议的本地优先 agent harness，特点是池化多个 API key，在 401/402/403/429 时自动轮换并回退备用模型。
blank 是完整的桌面 + TUI 产品，我只抽离其中「key 调度」这一层做了独立重写。

## 核心架构

`KeyPool` 管理一组 `ApiKey`，每个 key 有 active / cooldown / retired 三态。核心方法：

- `pick()`：从 active key 里轮询选一个；
- `route(models, attempt)`：第 n 次尝试用模型链的第 n 个模型，实现回退；
- `report(status)`：按错误码分类处理；
- `snapshot()` / `export_state()`：输出脱敏状态。

错误处理是重点：401/403 视为鉴权失败，先冷却，连续 3 次永久退休；
402 是额度不足，直接退休；429 是限流，按 5s→10s→20s 指数退避，连续 5 次退休；
5xx 是瞬时错误，短冷却；2xx 重置失败计数。

一个刻意的设计：**时钟可注入**（`clock=lambda: ...`）。冷却时间这种逻辑如果写死 `time.time()`，
单测就得真的 sleep，慢且不稳。注入时钟后，测试里把时间往前推 100 秒就能验证恢复。

## 关键实现要点

错误分类和退避：

```python
@staticmethod
def classify(status, message=""):
    if status in (401, 403): return FailureKind.AUTH
    if status == 402:        return FailureKind.QUOTA
    if status == 429:        return FailureKind.RATE_LIMIT
    if status and 500 <= status <= 599: return FailureKind.TRANSIENT
    return FailureKind.OK if status and status < 400 else FailureKind.TRANSIENT

def _cooldown_for(self, kind, key_id):
    now = self.clock()
    if kind is FailureKind.AUTH: return now + self.policy.auth_cooldown
    if kind is FailureKind.RATE_LIMIT:
        n = self._rate_failures.get(key_id, 0)
        return now + self.policy.rate_limit_base * (2 ** min(n, 5))
    ...
```

脱敏也做得很硬：`snapshot()` 只输出 `sk-***23` 这种形式，`export_state()` 导出的 JSON
里搜不到任何完整密钥。敏感信息泄露往往不是被攻击，而是被日志顺手记下来的。

## 运行效果

```
初始: {"total": 3, "active": 3, "cooldown": 0, "retired": 0}
  路由#1: k1 -> gpt-frontier
  路由#2: k2 -> gpt-frontier
--- 错误分类 ---
  200: ok / 401: auth / 402: quota / 429: rate_limit / 500: transient
--- 429 指数退避 ---
  k1 冷却到: 10.0
  再次 429 冷却到: 20.0
Ran 24 tests ... OK
```

截图见 `assets/api-key-pool-rotator/`。

## 与参考项目的差距

blank 是完整 harness，还接 Ollama/vLLM 和十几个云 API；我这个模块不发任何真实 HTTP 请求，
只做「调用前用哪个 key、哪个模型」的决策，实际请求由调用方执行。也没有模型能力探测。

## 源码仓库链接

https://github.com/myzhgjb/api-key-pool-rotator

## 小结

340 行代码，24 项测试，把「多 key 调度」这件杂活变成了一个可注入、可审计、可单测的组件。
对正在批量跑 Agent 的人来说，这层比多写几个 prompt 有用得多。
