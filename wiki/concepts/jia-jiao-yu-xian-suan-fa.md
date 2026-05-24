---
type: concept
title: 夹角余弦算法（策略识别）
created: 2021-07-25
updated: 2021-07-25
tags: [余弦相似度, 策略识别, 量化方法, Python, 向量匹配]
related: [zhuan-zhai-ji-jin-ce-lve-shi-bie-kuang-jia, ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia, zhuan-zhai-ji-jin-gui-yin-fen-xi]
sources: ["[202107251425]中金固收半年回顾余弦与固收基金策略识别.md"]
---
# 夹角余弦算法（策略识别）

## 定义

将基金净值周涨跌幅与各策略净值周涨跌幅视为多维空间向量，计算向量夹角余弦值。公式为：

$$\cos(\theta) = \frac{x \cdot y}{\sqrt{|x| \cdot |y|}}$$

值域为[-1, 1]，越接近1表示策略与基金表现越相似，越接近-1表示越反向。

## 核心优势

1. **克服仓位差异**：通过向量方向匹配而非绝对值对比，天然消除不同基金仓位高低的影响
2. **高效批量处理**：可一次性计算基金池与策略族的全量相似度矩阵
3. **计算简洁**：核心算法仅需数行Python代码即可实现

## Python实现

```python
def cosAB(srsA, srsB):
    # 基础算法，A与B向量的夹角余弦
    return (srsA.fillna(0) * srsB.fillna(0)).sum() / \
    pd.np.sqrt(srsA.apply(lambda x: x**2).sum() * srsB.apply(lambda x: x**2).sum())

def cosFundVsStrategy(dfNav, dfRet, names=None):
    # dfNav为基金净值，dfRet为策略净值组，批量处理得到cos矩阵
    names = dfRet.columns if names is None else names
    dfCos = pd.DataFrame(index=dfNav.columns, columns=dfRet.columns)
    for fund in dfNav.columns:
        for stg in dfRet.columns:
            dfCos.loc[fund, stg] = cosAB(dfRet[stg].pct_change(), dfNav[fund].pct_change())
    return dfCos
```

## 应用场景

该方法在[[zhong-jin-gu-shou|中金固收]]的[[zhuan-zhai-ji-jin-ce-lve-shi-bie-kuang-jia|转债基金策略识别框架]]中作为核心匹配算法使用。通过将广谱策略族的净值曲线与绩优基金净值曲线做余弦相似度匹配，识别基金实际采用的策略路径。

## 局限性

- 对**复合策略产品**识别能力有限：当基金采用多种策略叠加（如杠铃型策略）时，各策略暴露值都不低，难以明确判断主策略
- **策略边界模糊**：相似策略（如低溢价率与趋势优先）本身相关度高，匹配结果可能存在交叉
- **股票持仓干扰**：部分产品的策略暴露可能来自股票持仓而非转债持仓，模型未做股债分离处理