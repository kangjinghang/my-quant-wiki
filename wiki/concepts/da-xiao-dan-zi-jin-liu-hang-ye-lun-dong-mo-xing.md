---
type: concept
title: 大小单资金流行业轮动模型
created: 2024-01-28
updated: 2024-01-28
tags: [行业轮动, 资金流, 大小单, 因子模型, 开源金工]
related: [zong-he-zi-jin-liu-yin-zi, zi-xia-er-shang-ju-he-shi-xiao-xian-xiang, gai-jin-zhu-dong-chao-da-dan-qiang-du-yin-zi, gai-jin-hang-ye-yang-qun-xiao-ying-yin-zi, da-dan-ji-duan-tu-po-xiao-ying, ji-duan-qing-xu-dong-liang-yin-zi, xing-ye-lun-dong, yin-zi-qie-ge-lun]
sources: ["[202401281739]以大小单为核心构建年化收益20的行业轮动组合开源金工.md"]
---
# 大小单资金流行业轮动模型

[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源证券金融工程团队]]2024年提出的系统性行业轮动框架，将团队成熟的选股层大小单资金流因子体系扩展至行业配置维度。该模型以[[zong-he-zi-jin-liu-yin-zi|综合资金流因子]]为主体，辅以动量负向剔除和拥挤度过滤，构建了多维度[[xing-ye-lun-dong|行业轮动]]策略。

## 核心架构

### 方法论起点：自下而上聚合失败
报告首先验证了将选股因子聚合至行业层面的5种方法（均值、市值加权、分域赋值等），发现最高RankICIR仅0.81。这一[[zi-xia-er-shang-ju-he-shi-xiao-xian-xiang|自下而上聚合失效现象]]确立了必须从行业层面直接构建因子的方法论路径。

### 三层资金流因子体系

| 层次 | 因子 | 频率 | 核心逻辑 |
|------|------|------|----------|
| 超大单 | [[gai-jin-zhu-dong-chao-da-dan-qiang-du-yin-zi|改进主动超大单强度]] | 月频 | 大资金参与度高且不处于高位 |
| 小单 | [[gai-jin-hang-ye-yang-qun-xiao-ying-yin-zi|改进行业羊群效应]] | 月频 | 散户羊群效应低且未大幅增加 |
| 大单 | [[da-dan-ji-duan-tu-po-xiao-ying|大单极端突破效应]] | 周频 | 时序极端突破信号 |

其中月频超大单+羊群效应合成为IND_EX_S（RankIC 9.28%，RankICIR 1.62），周频大单+外资券商极端突破合成为IND_L_N，二者等权合成构成[[zong-he-zi-jin-liu-yin-zi|综合资金流因子]]（周频RankICIR 2.03）。

### 辅助维度
- **动量剔除**：[[ji-duan-qing-xu-dong-liang-yin-zi|极端情绪动量因子]]（RankICIR 0.88），基于[[yin-zi-qie-ge-lun|因子切割论]]的"极端切割"思路，剔除动量排序较低的10个行业
- **财务剔除**：[[kun-jing-fan-zhuan-yu-chao-yu-qi-jing-qi-lun-dong-mo-xing|困境反转与超预期景气轮动模型]]，经济上行用超预期景气、下行用困境反转，RankIC累计差值动态切换
- **拥挤度过滤**：[[yong-ji-du-heng-liang|拥挤度衡量]]中的赚钱效应（盈利水平90%分位以上剔除），效果优于交易热度

## 最终策略表现
- **周频调仓**，每期选取5个行业
- 扣除双边千一手续费后，组合年化收益**21.8%**
- 行业数量敏感性分析显示2~5个行业区间收益与波动比稳定
- 中证1000指增多空信息比率从1.55提升至1.98

## 选股-行业轮动统一框架
报告总结了团队在选股与行业轮动两层面的完整因子体系。选股因子合成后RankIC 6.71%、RankICIR 4.74；行业轮动因子以综合资金流为核心。两者结合可产生协同增强效果。

## 方法论意义
1. **验证因子切割论的普适性**："极端切割"从选股扩展至行业动量，思路一致且效果显著
2. **资金流因子需分层构建**：超大单/大单/小单在行业轮动上的有效形式各不相同，不可一概而论
3. **大单的行业间量级差异**是横向比较失真的根源，时序事件化是有效解决方案
4. **再次验证交易型资金信息优势**：外资券商极端突破与[[bei-xiang-zi-jin-hang-ye-lun-dong|北向资金行业轮动]]研究发现一致

## 局限与开放问题
- 月频与周频的取舍存在张力：羊群效应升频后ICIR下降（-1.03→-0.73），综合因子月频1.62→周频1.44，但最终策略仍选周频
- 回测区间起止日期未明确，实盘验证情况未知
- 2022年后多因子失效或波动加剧，是否存在共同结构性原因待研究
- 非主动小单"更能代表散户"的论断尚需严格验证