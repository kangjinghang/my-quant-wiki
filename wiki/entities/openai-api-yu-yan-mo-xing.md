---
type: entity
title: OpenAI API / 语言模型
created: 2024-04-21
updated: 2024-04-21
tags: [工具, AI, 语言模型, 金融研究]
related: [ai-yu-yan-mo-xing-nian-bao-fen-xi, ti-shi-ci-gong-cheng-jin-rong-yan-jiu, python-bian-cheng-yu-yan]
sources: ["[202404211430]中金可转债AI语言模型视角下的业绩期.md"]
---
# OpenAI API / 语言模型

大语言模型（LLM）的通用编程接口，本文中用于从上市公司年报PDF中批量提取关键业务、财务及前瞻信息。

## 技术特征

- **接口兼容性**：多数国内外语言模型API可使用通用接口（OpenAI库），可调用多种模型
- **模型选择**：根据文本长度和任务复杂度选择不同模型
- **参数设置**：temperature设为0.3以保证输出稳定性
- **实现语言**：通过[[python-bian-cheng-yu-yan|Python]]的OpenAI库进行API调用

## 在转债研究中的应用

中金固收团队在2024年首次将其系统性地应用于可转债年报分析，实现了：
- 单券年报信息提取不超过20秒
- 540支转债年报3小时内全部处理完毕
- 信息降维：将冗长年报压缩为结构化关键信息字符串
- [[nian-bao-xin-xi-pi-liang-biao-qian-hua|批量标签化]]：对提取结果按业绩增长原因进行二次分类

## 局限性

- 对不规则PDF文件的提取效果可能存在波动
- 准确率未经严格人工标注对比验证
- 提取结果为客观信息，不含研究员主观判断，需后续人工分析
