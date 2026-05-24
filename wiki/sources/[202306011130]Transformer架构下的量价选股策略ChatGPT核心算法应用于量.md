---
type: source
title: "Transformer架构下的量价选股策略：ChatGPT核心算法应用于量化投资"
created: 2023-06-01
updated: 2023-06-01
tags: [深度学习, Transformer, 量价选股, 广发金工, 神经网络]
related: [guang-fa-jin-rong-gong-cheng-yan-jiu, transformer-jia-gou, zi-zhu-yi-li-ji-zhi, liang-jie-shen-du-xue-xi-xuan-gu]
sources: ["[202306011130]Transformer架构下的量价选股策略ChatGPT核心算法应用于量.md"]
authors: [张超]
year: 2023
url: ""
venue: 广发金融工程研究
---
# Transformer架构下的量价选股策略：ChatGPT核心算法应用于量化投资

## 基本信息

- **作者**：[[zhang-chao|张超]]
- **发布机构**：[[guang-fa-jin-rong-gong-cheng-yan-jiu|广发金融工程研究]]
- **发布日期**：2023年6月1日

## 核心内容

本报告首次将ChatGPT背后的核心算法——[[transformer-jia-gou|Transformer架构]]系统性地应用于A股量价选股策略。报告以个股日涨跌幅和换手率作为面板数据输入，通过Transformer模型输出股票未来涨跌概率，构建分类选股模型。

### 模型架构

- **输入特征**：个股涨跌幅 + 换手率（纯量价数据，无基本面因子）
- **输出目标**：股票未来涨跌概率（分类问题）
- **核心机制**：利用[[zi-zhu-yi-li-ji-zhi|自注意力机制]]捕捉价量时序中的长距离依赖关系

### 策略表现

自2020年以来，基于Transformer预测的月度调仓策略在以下三个股票池中均取得了良好的相对收益与较强的回撤控制能力：

- [[zhong-zheng-500-zhi-shu|中证500指数]]
- [[hu-shen-300-zhi-shu|沪深300指数]]
- 全市场选股

### 相对传统神经网络的优势

报告总结了Transformer相比传统RNN/LSTM的四大优势：

1. **处理长期记忆**：自注意力机制可直接建模序列中任意距离的依赖关系
2. **接受变长输入序列**：架构设计天然支持不同长度的输入
3. **并行计算效率高**：摒弃递归结构，支持高度并行化训练
4. **预训练提升泛化能力**：可利用预训练-微调范式迁移知识

## 研究意义

本报告代表了国内券商金工团队将大规模预训练模型架构引入量化选股的前沿尝试，是[[liang-jie-shen-du-xue-xi-xuan-gu|量价深度学习选股]]研究范式的重要案例。

## 局限性

- 回测期自2020年起，时间跨度相对较短，可能未经历完整牛熊周期
- 报告为摘要版本，未详细披露年化收益率、信息比率、换手率等关键量化指标
- 输入特征仅限于涨跌幅和换手率，信息边界有限
- 属于黑盒模型，可解释性弱于传统因子体系
- 报告明确提示"市场结构及交易行为的改变可能使得策略失效"

## 与现有研究的关系

本报告的深度学习端到端方法论与维基中已有的研究形成方法论张力：[[hua-chuang-jin-gong|华创金工]]的[[jia-liang-gong-zhen-zhi-biao|价量共振指标]]和[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]的[[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]均属于可解释的线性/规则化因子体系，而本报告引入的Transformer是典型的非线性黑盒模型，代表了从"逻辑驱动"向"数据驱动"的范式差异。