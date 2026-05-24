---
type: concept
title: CLS层编码
created: 2022-12-19
updated: 2022-12-19
tags: [NLP, BERT, 特征提取, 文本表征]
related: [bert-mo-xing, finbert-mo-xing, wen-ben-fadt-xuan-gu]
sources: ["[202212190800]华泰金工再探文本FADT选股.md"]
---
# CLS层编码

**CLS层编码** 是[[bert-mo-xing|BERT]]系列模型中用于表征整段文本语义的向量提取方法。BERT在输入序列开头插入特殊的[CLS]（Classification）token，该token对应的最后一层Transformer输出向量即为整段文本的综合语义表征。

## 技术细节

- **维度：** 768维（标准BERT-base配置）
- **位置：** 序列第一个token位置
- **含义：** 通过多层自注意力机制，[CLS]向量已经聚合了输入序列所有token的信息

## 在FADT选股中的作用

在[[wen-ben-fadt-xuan-gu|文本FADT选股]]框架中，CLS层编码是核心的特征提取环节：

1. 将预处理后的研报文本输入微调后的[[finbert-mo-xing|FinBERT]]
2. 提取[CLS]对应的768维输出向量
3. 该向量替代原版词频向量，作为XGBoost的输入特征

## 为何需要微调

未经微调的BERT的CLS向量**不能**很好地表征文本语义，因为BERT预训练时的MLM和NSP任务并非为文本表征而设计。通过在特定场景（如金融情感分类）上微调，CLS向量才能获得有意义的语义编码能力。实验验证：微调后分类准确率95%+ vs 不微调仅约80%。

## 替代方案

报告同时测试了使用CLS层后面的**全连接层**作为编码，发现：
- 全连接层编码也可用于文本编码，因子仍有提升
- 全连接层编码的分层效果更均匀（第二层表现也较好）
- 但CLS层编码的多头收益提升更为显著
