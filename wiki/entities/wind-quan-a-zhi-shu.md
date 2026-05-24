---
type: entity
title: Wind全A指数
created: 2022-02-13
updated: 2026-05-23
tags: [指数, 宽基基准, 择时标的, 股票指数, A股, 全市场指数, 金融指数, 市场基准, 万得, 基准, 市场指数]
related: [hong-guan-ze-shi-kuang-jia-huo-bi-jing-ji-zhou-qi, hong-guan-ze-shi-lun-pan, gu-zhai-lun-dong-feng-xian-yu-suan, cn-hong-guan-you-hao-du, heng-sheng-zhi-shu, kua-shi-chang-zi-chan-pei-zhi, hu-shen-300-zhi-shu, zhong-zheng-500-zhi-shu, zhong-zheng-800-zhi-shu, wan-de, hong-guan-ze-shi, dai-wei-si-shuang-sha, nan-hua-shang-pin-zhi-shu, cheng-jiao-e-zhan-bi-zhi-biao]
sources: ["[202202131712", "[202302031143", "[202305151619", "[202306112017", "[202601201310"]宏观择时20轮盘重构与应用升级开源金工.md", "[202601201310]广发金工交易热度监控体系探讨.md"]
---
# Wind全A指数（万得全A）

万得（Wind）编制的A股全市场综合指数，覆盖沪深两市所有A股股票，是衡量A股整体表现的核心宽基指数。

## 基本信息

- **代码：** 881001.WI
- **类型：** A股全市场综合指数
- **编制机构：** [[wan-de|万得（Wind）]]
- **覆盖范围：** 沪深两市全部A股上市公司

## 用途与市场角色

Wind全A指数在量化投资研究中广泛用作A股市场的整体业绩基准，具体应用场景包括：

- **宏观择时研究：** 作为开源金工[[hong-guan-ze-shi-kuang-jia-huo-bi-jing-ji-zhou-qi|宏观择时框架（货币-经济周期）]]和[[hong-guan-ze-shi|宏观择时]]2.0框架的核心择时标的
- **行业配置研究：** 在国君配置团队的行业配置ETF落地研究中，被用作QIA策略和各类ETF组合的业绩比较基准
- **跨市场轮动：** 作为[[kua-shi-chang-zi-chan-pei-zhi|跨市场资产配置]]框架中A股端的代表指数
- **大类资产配置：** 在股债商大类资产配置中代表股票资产类别，与[[nan-hua-shang-pin-zhi-shu|南华商品指数]]、[[zhong-zhai-xin-zong-he-cai-fu-zhi-shu|中债新综合财富指数]]共同构成三类配置资产
- **交易热度监控：** 在[[jiao-yi-re-du-jian-kong-ti-xi|交易热度监控体系]]中，Wind全A指数的成交额被用作计算各板块[[cheng-jiao-e-zhan-bi-zhi-biao|成交额占比指标]]的分母基准，反映单一板块相对全市场的交易集中度

## 在宏观择时研究中的应用

Wind全A指数在开源金工[[宏观择时：多维度结合下的新视角]]报告中作为贯穿全报告的绩效基准和择时标的：

- **纯多头策略：** 年化收益20.48%
- **多空对冲策略：** 年化收益28.19%
- **月度胜率：** 65.14%

该指数的EP（盈利/价格）与十年期国债利率的差值被用作[[隐含变量精细切割]]中的风险溢价代理变量。

在宏观择时2.0框架中，Wind全A指数被选为A股择时的核心基准指数。报告以Wind全A下月收益和胜率作为不同宏观状态下择时效果的统计对象，并通过规避[[dai-wei-si-shuang-sha|戴维斯双杀]]情景实现对主要下跌段的规避。

## 在跨市场轮动中的角色

万得全A指数的表现由[[cn-hong-guan-you-hao-du|CN宏观友好度评分]]解释，两者12个月滚动收益率相关性达0.66。

### 与港股的阶段性差异

尽管A股长期跑赢，但港股存在阶段性超额收益机会（如2008年、2013年、2016—2018年），为跨市场轮动配置提供了现实基础。

## 与其他指数的关系

- 区别于[[hu-shen-300-zhi-shu|沪深300指数]]（大盘股代表）和[[zhong-zheng-500-zhi-shu|中证500指数]]（中盘股代表），提供全市场的收益基准参考
- 在跨市场比较中，常与[[heng-sheng-zhi-shu|恒生指数]]对照
- 在大类资产配置中，与[[nan-hua-shang-pin-zhi-shu|南华商品指数]]、[[zhong-zhai-xin-zong-he-cai-fu-zhi-shu|中债新综合财富指数]]共同构成股债商三类资产

## 历史表现（2005—2022年）

- 累计涨幅超6倍，远优于[[heng-sheng-zhi-shu|恒生指数]]的47%涨幅
- 平均年化波动率约29%，平均年化收益率约16%，夏普比0.56
- 大陆资本市场展现出比港股市场更强的长期成长能力