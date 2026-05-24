---
type: concept
title: 长端动量因子
created: 2023-11-21
updated: 2023-11-21
tags: ["交易行为因子", "动量因子", "开源金工", "机构行为识别", "券商金股", "量价因子", "振幅切割", "因子切割论", "因子", "动量", "市场微观结构"]
related: ["cong-ming-qian-yin-zi", "li-xiang-zhen-fu-yin-zi", "jin-gu-jia-liang-hua-zeng-qiang-kuang-jia", "kai-yuan-zheng-quan-jin-gong-tuan-dui", "da-dan-zi-jin-liu-qiang-du", "xin-jin-jin-gu-yu-zhong-fu-jin-gu", "quan-shang-jin-gu", "fen-yu-you-hua", "zhen-fu-qie-ge", "yin-zi-qie-ge-lun", "w-shi-qie-ge", "dong-liang-xiao-ying", "fan-zhuan-yin-zi-de-wei-guan-jie-gou", "hu-shen-300-zhi-shu", "zhong-zheng-500-zhi-shu", "zhong-zheng-1000-zhi-shu", "jia-zhi-zeng-qiang-plus-zu-he"]
sources: ["[202104261539", "[202109010745", "[202211271136", "[202311211843"]基本面量化价值Plus组合构建与多策略融合实践开源金工.md"]
---
# 长端动量因子

## 定义

长端动量因子是通过剔除A股高振幅交易日的涨跌幅数据后，有效捕捉到的动量效应。该因子由[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工团队]]在《A股市场如何构造动量因子》报告中首次提出。

## A股动量效应的困境

在A股市场中，传统动量效应难以捕捉。无论是长端涨跌幅还是短端涨跌幅，在A股均呈现显著的[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转效应]]。这与成熟市场普遍存在的动量效应形成鲜明对比。

## 构建方法：振幅切割

核心创新在于"振幅切割"——按交易日振幅对涨跌幅数据进行筛选：

- **高振幅交易日**：投资者过度反应的概率更高，反转效应更强，直接导致长端涨跌幅总体呈现反转效应
- **剔除高振幅日**：去掉过度反应的涨跌数据，"去伪存真"，保留真实的价格趋势信息
- **剩余交易日涨跌幅**：反映更真实的动量效应

## 选股效果

在优质低估股票池内，长端动量因子具备良好的分组能力：
- 三分组多空对冲年化收益：8.01%
- 信息比率（IR）：1.46

该因子在四大合成因子中信息比率最高，对组合贡献显著。

## 应用

长端动量因子是[[jia-zhi-zeng-qiang-plus-zu-he|价值增强Plus组合]]的四大核心因子之一，用于捕捉低估值股票中的股价强趋势。其逻辑对应"组合收益=估值提升+盈利+分红"框架中的估值提升维度——具备动量的低估值股票更可能迎来估值修复。

## 与反转效应的关系

本因子与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|A股反转效应]]并不矛盾。反转效应是A股市场整体的主导特征，但通过振幅切割剔除过度反应成分后，在剩余数据中可以提取出有效的动量信号。这是对市场微观结构进一步精细化利用的体现。