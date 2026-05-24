---
type: concept
title: 自然语言择券筛选
created: 2025-02-16
updated: 2025-02-16
tags: [大模型, 可转债, NLP, 择券]
related: [da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong, ke-zhuan-zhai, zhong-jin-gu-shou]
sources: ["[202502161422]转债DeepSeek前后的差别.md"]
---
# 自然语言择券筛选

## 定义

将用户口语化的择券需求通过大语言模型转化为结构化查询字典，实现自然语言到代码的自动翻译。是[[da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong|大模型在转债研究中的应用]]的第二个成熟场景。

## 工作方式

**输入**（自然语言）：用户口语化描述，例如"想要价格低于120元，小盘一些的，最好专精特新"

**输出**（结构化字典）：程序自动转化为查询条件，例如 `{Close: [0, 120], Outstanding: 30pct, 主题: [专精特新]}`

## 场景特征

- 属于"不要犯错、速度、成本优先"的规范性场景
- [[tui-li-mo-xing-yu-fei-tui-li-mo-xing|非推理模型]]完全胜任
- 不需要复杂的推理能力，关键在于准确理解语义并转化为结构化格式

## 应用价值

大幅降低了转债择券工具的使用门槛，投资者无需学习复杂的查询语法，用自然语言即可表达选券需求并获取结果。