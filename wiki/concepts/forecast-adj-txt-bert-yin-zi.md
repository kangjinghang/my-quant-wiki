---
type: concept
title: forecast_adj_txt_bert因子
created: 2022-12-19
updated: 2022-12-19
tags: [选股因子, 文本因子, FinBERT, Alpha因子]
related: [wen-ben-fadt-xuan-gu, finbert-mo-xing, log-odds-yin-zi-he-cheng, gun-dong-xun-lian, barra-feng-ge-yin-zi]
sources: ["[202212190800]华泰金工再探文本FADT选股.md"]
---
# forecast_adj_txt_bert因子

[[hua-tai-jin-gong|华泰金工]]在[[wen-ben-fadt-xuan-gu|文本FADT选股]]框架中构建的升级版文本选股因子，以[[finbert-mo-xing|FinBERT]]编码向量替代词频向量作为特征输入，通过XGBoost预测后以[[log-odds-yin-zi-he-cheng|log-odds差值]]合成因子值。

## 因子构建流程

1. **特征提取：** 将分析师盈利预测调整场景下的研报文本输入微调后的FinBERT，提取[[cls-ceng-bian-ma|CLS层768维向量]]
2. **模型训练：** 以研报发布前后两日个股相对[[zhong-zheng-500-zhi-shu|中证500]]超额收益为标签（分三档：上涨/震荡/下跌），使用XGBoost进行[[gun-dong-xun-lian|滚动训练]]
3. **因子合成：** 对XGBoost输出的三个类别概率计算log-odds差值：$\log(P_{上涨}/P_{震荡}) - \log(P_{下跌}/P_{震荡})$，作为单篇研报的文本得分
4. **截面聚合：** 个股过去一个季度全部相关研报文本得分取均值，得到月末截面因子值

## 回测表现（2009-2022年）

- **多头第一层年化收益：** 27.50%（原版词频向量22.87%，提升约5Pct）
- **相对中证500超额：** 19.19%（原版14.75%）
- **分层特征：** 多头端表现突出，第2-10层区分度相对有限，暗示模型主要捕捉情绪最极端的股票

## 与Barra因子相关性

- 与**动量因子**正相关，历史均值约0.3
- 与**BP因子**负相关，历史均值约-0.3
- 与其余风格因子整体相关性偏低
- Alpha特异性强，可作为独立Alpha源

## 稳健性验证

通过五组扩展测试论证过拟合概率低：
1. 文本截断vs分段：均有效，分段更稳健
2. 微调vs不微调：微调必要，不微调无明显提升
3. CLS vs 全连接层编码：均有效，全连接层分层更均匀
4. CLS+词频结合：无额外提升，CLS已涵盖绝大部分信息
5. 仅FinBERT微调：效果明显削弱，两阶段架构不可省略
