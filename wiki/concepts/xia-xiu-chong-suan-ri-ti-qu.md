---
type: concept
title: 下修重算日提取
created: 2025-02-16
updated: 2025-02-16
tags: [大模型, 可转债, NLP, 下修条款]
related: [da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong, xia-xiu-gai-lv, ke-zhuan-zhai]
sources: ["[202502161422]转债DeepSeek前后的差别.md"]
---
# 下修重算日提取

## 定义

利用大语言模型从上市公司"不下修公告"中自动提取转股价[[xia-xiu-gai-lv|下修条款]]的重新起算日期，是[[da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong|大模型在转债研究中的应用]]的第一个成熟场景。

## 问题背景

当上市公司触发下修条款但不执行时，部分公告会给出未来一段时间内再次触发时的处理承诺，例如"未来6个月再次触发下修条款条件，亦不执行下修"。此时需要一个"重新起算日"（如公告中的"从2025年3月1日重新计数"中的20250301）。

**传统方案的困境**：公告表述极其多样化，正则表达式方案失误颇多，难以覆盖所有表述变体。

## 大模型解决方案

通过prompt工程，让大模型返回结构化JSON：
- `res`：yyyymmdd格式的日期，若到期前均不执行则返回"Never"
- `source`：原文中包含结果的依据原文截取

技术参数：
- temperature设为0（确保确定性输出）
- 返回JSON格式
- 使用OpenAI兼容API接口

## 模型选择

[[tui-li-mo-xing-yu-fei-tui-li-mo-xing|非推理模型]]（如DeepSeek-V3）即可准确完成此任务，无需推理能力。这是一个典型的"规范性"任务——明确知道需要提取什么信息。