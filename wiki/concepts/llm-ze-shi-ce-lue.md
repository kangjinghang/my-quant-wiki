---
type: concept
title: LLM择时策略
created: 2024-04-29
updated: 2024-04-29
tags: [择时, LLM, 上证综指, 多空策略, 新闻文本]
related: [llm-hang-ye-lun-dong-ce-lue, rag-jian-suo-zeng-qiang-sheng-cheng, shang-zheng-zong-zhi, hang-ye-lun-dong]
sources: ["[202404291611]中信建投金工及基金研究逐鹿Alpha专题报告二十基于数亿新闻上下文的本地.md"]
---
# LLM择时策略

利用大型语言模型分析周频新闻与市场状态，预测[[shang-zheng-zong-zhi|上证综指]]下周涨跌方向的多空择时策略。

## 策略机制
1. 构建模拟资深分析师的[[agent-dai-li|Agent代理]]
2. 向Agent提供过去一周市场关键新闻及历史表现
3. Agent预测未来一周市场走势
4. 按预测信号进行多空操作
5. 周频调仓

## 模型对比
测试了四个模型的择时能力：
- qwen:14b
- Mixtral 8x7B（本地部署）
- GPT-3.5-Turbo
- **GPT-4-Turbo-Preview**（表现最优）

> 注：Gemma、Llama2等模型未能按要求输出有效结果。

## 参数设置
- temperature = 0（降低输出随机性）
- top_k = 1（确保输出唯一性）

## 关键局限
- 报告展示了净值曲线但**未披露具体量化指标**（年化收益、夏普比率、最大回撤等）
- 最优模型为云端GPT-4，与"本地化RAG"主题存在张力
- 回测仅基于2023年后数据，样本外期间较短
- 模型运行存在随机性（报告自身风险提示）

## 与现有择时方法的比较
维基已收录的[[jia-liang-gong-zhen-zhi-biao|价量共振指标]]择时方法基于技术指标，LLM择时则提供了基于语义理解的全新路径，两者方法论互补。