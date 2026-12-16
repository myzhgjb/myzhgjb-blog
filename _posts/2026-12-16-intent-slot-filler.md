---
title: "让 Agent 听懂一句话：意图识别与槽位填充的零依赖实现"
date: 2026-12-16
tags:
  - Agent
  - 意图识别
  - 槽位填充
  - Python
categories:
  - agent-control-plane
---

## 导语：一句话背后要补齐多少东西

用户对 Agent 说「帮我订一张北京到上海 12 月 25 号的机票」，看起来是一句话，但要真正执行，得先回答两个问题：他想做什么（意图分类），以及执行需要哪些参数（槽位填充）。缺了出发城市就得追问，城市名还得归一化成标准值。这就是对话 Agent 的入口链路。`intent-slot-filler` 是我对这条链路的独立重写：纯 Python 标准库、确定性、可离线运行。

## 参考项目与出处

- **awslabs/agent-squad**（https://github.com/awslabs/agent-squad）——AWS 的多智能体编排方案，内置智能意图分类，把查询路由到正确的 agent。
- **HKUDS/AutoAgent**（https://github.com/HKUDS/AutoAgent）——用自然语言构建 agent，支持 function-calling 与 ReAct 流水线。
- **Upsonic/Upsonic**（https://github.com/Upsonic/Upsonic）——Hacker News 上展示的 client-server 架构 agent 框架。

来源渠道包括 Hacker News、CSDN AI Agent 社区与腾讯云开发者社区。我没有照抄任何代码，只借鉴「意图分类 + 参数结构化」这个心智模型，用规则化的方式独立实现。

## 核心架构

整个引擎分四层。第一层是 `SlotSpec`，声明一个槽位的类型（string/int/float/bool/enum/date）、是否必填、提示话术、别名映射、范围与校验器。第二层是 `IntentSpec`，把一个意图表示为关键词集合 + 槽位列表 + 优先级。第三层是 `IntentSlotFiller` 主引擎，负责分类、抽取、校验与追问。第四层是 `Conversation`，保存多轮会话里已收集的槽位值。

分类用中英文混合分词（英文单词/数字整块，中文按单字），计算每个意图关键词的覆盖率，再按优先级加权归一化。关键设计是：如果所有关键词都没命中，直接返回全 0 分，判定为未知意图——否则优先级加成会让「什么都没听懂」也被归一化成 100% 置信度，这是我在测试里踩到的真实 bug。

## 关键实现要点

槽位抽取支持六类来源：锚点正则、别名、枚举命中、「键=值」结构、数值、日期。这里有个坑值得单独讲：抽取用的正则和校验用的正则不能是同一个。比如「从X到Y」的锚点正则 `([\u4e00-\u9fff]{2,4})\s*(?:到|飞往)` 抽出来的值是「北京」，但如果拿这个带锚点的正则去校验「北京」本身，一定匹配失败。所以我刻意把字段拆成 `extract_pattern`（抽取）和 `pattern`（校验），各司其职。

候选择优也有讲究。`Conversation.put()` 按置信度决定覆盖：高置信度的候选覆盖低置信度的，相同置信度则先到优先。这样多轮对话里用户先随口说的和低置信抽取的，不会被后面更明确的值之外的东西干扰。

```python
def put(self, name, value, confidence=1.0):
    seq = self._seq.next()
    old = self.values.get(name)
    if old is None or confidence > old[1]:
        self.values[name] = (value, confidence, seq)
```

## 运行效果

跑 demo 能看到三种典型场景。完整信息的一句话直接填充成功，四个槽位（from/to/date/seat）全部抽到；只说「查一下天气」会进入追问态，明确指出缺 `city`；多轮场景下「提醒我开会 → 时间是明天 → 内容是项目评审」三轮后补全闭环。批量统计给出完成率与平均置信度。

![demo 实跑输出](../../assets/intent-slot-filler/01-demo.png)

单测共 18 项断言，覆盖类型转换、枚举/范围校验、别名归一化、分类、追问、多轮补全、统计与 schema 导出。

![unittest 验证](../../assets/intent-slot-filler/02-tests.png)

## 与参考项目的差距

agent-squad 是完整的多智能体编排框架，意图分类只是其中一个模块；本项目只做意图 + 槽位这一环。分类基于关键词而非向量或 LLM，遇到同义改写、隐式意图会失效，需要人工补关键词与别名。抽取规则依赖领域配置，跨领域要重新声明 SlotSpec。未来可以考虑接入同义词词林、相对时间解析（如「后天」）和 LLM function-calling。

## 源码仓库链接

https://github.com/myzhgjb/intent-slot-filler

## 小结

意图识别与槽位填充是 Agent 从「听懂」到「能做」的第一道门。这个项目的价值不在于多先进，而在于把关键词分类、六路抽取、类型校验、多轮追问这条链路用零依赖代码完整跑通。每一步都可解释、可测试，适合作为理解对话 Agent 入口机制的起点。
