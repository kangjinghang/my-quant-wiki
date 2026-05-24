---
type: concept
title: 社交媒体另类数据
created: 2023-11-05
updated: 2023-11-05
tags: [另类数据, 社交媒体, 行为金融, 选股因子]
related: [xue-qiu-ping-tai, xue-qiu-da-v-yong-hu-xuan-gu-xing-wei-alpha, cong-ming-qian-yin-zi, gao-pin-shu-ju-di-pin-yin-zi, fen-xi-shi-guan-zhu-du-yin-zi]
sources: ["[202311051813]雪球大V用户的选股行为alpha开源金工.md"]
---
# 社交媒体另类数据

## 定义

社交媒体另类数据是指从股票投资社交平台（如[[xue-qiu-ping-tai|雪球]]）获取的用户行为数据，包括自选股操作、模拟组合调仓、发帖文本等信息。这类数据区别于传统行情数据（如高频交易数据）和专业机构数据（如分析师预测），反映的是"民间投资者"群体的投资行为和观点。

## 与传统另类数据的对比

| 维度 | 传统另类数据 | 社交媒体另类数据 |
|------|-------------|----------------|
| 数据来源 | 高频行情、北向资金等 | 社交平台用户行为 |
| 行为主体 | 机构/专业投资者 | 散户/民间大V |
| 代表研究 | [[cong-ming-qian-yin-zi|聪明钱因子]]、[[bei-xiang-zi-jin|北向资金]] | [[xue-qiu-da-v-yong-hu-xuan-gu-xing-wei-alpha|雪球大V用户选股行为Alpha]] |
| 信号频率 | 日内/日度 | 日度/月度 |
| 信息含量来源 | 交易行为中的机构痕迹 | 社交影响力与选股能力的关联 |

## 在本维基中的研究谱系

开源金工团队在"从交易行为中提取Alpha"的范式下，数据来源呈现清晰的扩展路径：
1. **高频行情数据** → [[cong-ming-qian-yin-zi|聪明钱因子]]、[[apm-yin-zi-mo-xing|APM因子模型]]
2. **订单流数据** → [[zhu-dong-mai-mai-yin-zi|主动买卖因子]]
3. **机构资金数据** → [[bei-xiang-zi-jin-hang-ye-lun-dong|北向资金行业轮动]]
4. **社交媒体数据** → [[xue-qiu-da-v-yong-hu-xuan-gu-xing-wei-alpha|雪球大V用户选股行为Alpha]]（本研究）

## 研究意义

社交媒体另类数据为量化投资开辟了新的Alpha来源：
- **与传统因子低相关**：用户行为信号与量价因子、基本面因子相关性较低，具有分散化价值
- **覆盖群体不同**：补充了传统"专业分析师"视角之外的"民间智慧"维度
- **前瞻性**：自选股加入行为具有前瞻性信息含量，领先于实际交易