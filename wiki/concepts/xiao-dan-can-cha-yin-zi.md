---
type: concept
title: 小单残差因子
created: 2022-08-11
updated: 2022-08-11
tags: [量化因子, 开源金工独家因子, 订单流因子]
related: [li-xiang-zhen-fu-yin-zi, fen-xi-shi-yu-qi-yin-zi, quan-shang-xing-ye-jin-gu, zhu-dong-mai-mai-yin-zi, kai-yuan-zheng-quan-jin-gong-tuan-dui]
sources: ["[202208111630]券商行业金股组合的alpha挖掘开源金工.md"]
---
# 小单残差因子

## 定义

小单残差因子是[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]长期跟踪的独家量化因子之一。该因子从市场微观结构的订单流数据中提取，捕捉小单交易行为中蕴含的预测信息。

## 因子表现

在[[quan-shang-xing-ye-jin-gu|券商行业金股]]样本池中的测试结果：

- **IC均值：** -0.026
- **2分组多空对冲年化收益率：** 11.2%

IC为负值表明小单残差越高的股票未来预期收益越低，这与[[fan-zhuan-yin-zi-de-wei-guan-jie-gou|反转因子的微观结构]]研究中"大单成交是反转之力微观来源"的发现相呼应——小单的对面即为大单（聪明钱），小单残差可作为散户行为的代理指标。

## 与其他因子的关系

小单残差因子与[[zhu-dong-mai-mai-yin-zi|主动买卖因子]]同属订单流因子体系，但从不同维度提取信息。它也与团队早期关于[[zhu-bi-cheng-jiao-jin-e-fen-bu|逐笔成交金额分布]]的研究有关联，揭示了A股小额成交占主导的市场微观结构特征。

## 应用场景

与[[fen-xi-shi-yu-qi-yin-zi|分析师预期因子]]、[[li-xiang-zhen-fu-yin-zi|理想振幅因子]]共同用于券商行业金股组合的因子优选增强策略，三个因子合成后年化收益率提升至24.8%。

## 关联方法论

该因子的构建体现了[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]的[[yin-zi-qie-ge-lun|因子切割论]]思想——通过对订单流按规模维度进行切分，提取不同层级交易行为中的差异化预测信号。