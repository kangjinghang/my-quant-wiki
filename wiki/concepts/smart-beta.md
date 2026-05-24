---
type: concept
title: Smart Beta
created: 2019-10-15
updated: 2026-05-22
tags: ["指数投资", "被动增强", "策略指数", "Smart Beta", "指数增强", "配置策略", "因子投资", "被动投资", "风格因子", "ETF"]
related: ["jia-zhi-zhi-shu-ji-jin", "jia-zhi-hui-bao-zhi-shu", "alpha-yu-beta-dui-li-tong-yi-kuang-jia", "xing-ye-lun-dong", "yin-zi-pei-zhi-mo-xing", "ji-yu-feng-ge-pei-zhi-de-zhi-shu-zeng-qiang-ce-lue", "guo-tai-jun-an-pei-zhi-tuan-dui"]
sources: ["[201910151430", "[202303151426", "[202310231622"]方正金工价值指数投资在A股的实践.md", "[202303151426]国君配置Alpha与Beta鱼与熊掌何以兼得主动配置研究思考系列.md", "[202310231622]国君配置基于风格配置战胜基准指数的方法解析何以战胜基准指数系列之一.md"]
---

# Smart Beta

Smart Beta（聪明贝塔，又称 Alternative Beta、Exotic Beta）是一类介于传统被动指数投资与主动管理之间的投资策略产品。它通过非市值加权或因子筛选的方式构建投资组合，以确定的规则对成份股进行筛选或对权重进行优化配置，在承担一定风险的前提下获取特定风险溢价，试图获得超越传统市场回报。其理论底层是经典的[[yin-zi-pei-zhi-mo-xing|因子配置模型]]。

区别于纯粹的市场Beta（被动指数收益）和纯粹的Alpha（个股超额收益），Smart Beta处于两者之间，核心目标是获取**超额Beta收益**。

## 在Alpha/Beta框架中的定位

[[guo-jun-pei-zhi-tuan-yi-dui|国君配置团队]]（即[[guo-tai-jun-an-pei-zhi-tuan-dui|国泰君安配置团队]]）指出一个关键洞察：

> **量化选股虽然看似追求个股Alpha收益，实则为Smart Beta策略。**

这一论断挑战了传统Alpha/Beta的简单二分法。因为量化选股通常持仓分散、换手率较高，对单个标的投入的精力和感情有限，更接近"在指数间进行有效轮动"的配置者行为模式。

## 两种设计方案

1. **基于风险因子的角度：** 主动调节组合在不同定价因子间的暴露程度（如价值因子、红利因子、波动率因子），提升对高性价比因子的暴露
2. **基于优化加权方案的角度：** 在市值加权以外采用等权加权、基本面加权等方案，例如将沪深300从市值加权改为等权加权以增加小市值因子暴露

## 核心投资特点

- 不主动择时
- 高透明性
- 严格纪律性
- 低费率（相比主动管理）

## 分类与市场结构

按照Fidelity（富达）的ETF分类体系，权益ETF可分为三类：

| 类型 | 说明 | 美国市场规模 | 占比 |
|------|------|-------------|------|
| 被动管理（Passively Managed） | 跟踪传统宽基指数 | 约2.2万亿美元 | 49.5%（数目） |
| **增强策略（Enhanced Strategy）** | **即Smart Beta，融入特定量化策略** | **8221亿美元** | **27.4%（规模）** |
| 主动管理（Actively Managed） | 基金经理主动决策 | — | 7.2%（数目） |

## 策略方向

Smart Beta策略主要集中在三个方向：

- **价值（Value）** — 占比24.3%
- **成长（Growth）** — 占比25%
- **红利（Dividend）** — 占比23.3%

三者合计占Smart Beta ETF市场的72.6%。

## A股市场中的长期有效因子

国内外实证表明，以下风格因子在A股市场具有长期风险溢价：

| 风格因子 | 代表指数 | 核心特征 |
|---------|---------|---------|
| 成长 | 中证800成长指数 | 高盈利增长 |
| 价值 | 中证800价值指数 | 低估值 |
| 质量 | 中证申万绩优策略指数 | 高盈利质量（蓝筹白马） |
| 红利 | 中证红利指数 | 高分红、高价值 |
| 低波 | 中证800行业中性低波指数 | 剔除行业因素后的低波动性 |
| GARP | 华证A股GARP50策略指数 | 合理价格成长（相对低估值） |

值得注意的是，A股价值选股策略表现整体优于成长选股策略（PB、PE选股效果优于净利润增长率等成长指标）。

## 实现方式

1. **指数增强**：在基准指数基础上通过因子选股获取超额收益
2. **指数间轮动**：在[[xing-ye-lun-dong|行业]]/风格/资产类别间动态切换
3. **仓位管理**：基于[[hong-guan-ze-shi|宏观择时]]的系统性风险控制

## 全球实践案例

最具代表性的实践是Andrew Ang（安虎）教授加盟BlackRock后，基于风格因子配置思路指导iShares系列ETF产品的开发，包括：

- **iShares MSCI USA Quality Factor ETF** — 质量因子（截至2023年10月管理规模314亿美元）
- **iShares MSCI USA Value Factor ETF** — 价值因子
- **iShares MSCI USA Momentum Factor ETF** — 动量因子
- **iShares U.S. Small-Cap Equity Factor ETF** — 市值因子
- **iShares MSCI USA Min Vol Factor ETF** — 低波动因子

## A股发展与现状

**起步阶段（截至2019年）：**

- 价值指数产品约6只，合计73亿元人民币
- 公募基金选择价值指数基金和红利基金作为Smart Beta的突破口
- 相较美国2000亿美元价值ETF市场，仍有巨大成长空间

**快速成长（2017—2023）：**

截至2023年10月，中国股票型ETF共计695只，管理规模约1.41万亿元。其中Smart Beta策略类ETF规模从2017年底的31亿元快速提升至2023年10月的413亿元，成为ETF市场中备受瞩目的增量品类。

## 在本维基中的应用

- [[guo-tai-jun-an-pei-zhi-tuan-dui|国泰君安配置团队]]提出的[[ji-yu-feng-ge-pei-zhi-de-zhi-shu-zeng-qiang-ce-lue|基于风格配置的指数增强策略]]以Smart Beta为核心工具，通过将宽基指数分解为底层Smart Beta因子暴露，再以跟踪误差最小化重新优化因子权重，实现对[[zhong-zheng-800-zhi-shu|中证800指数]]的增强
- 维基中已有的[[bei-xiang-zi-jin-hang-ye-lun-dong|北向资金行业轮动]]策略属于Smart Beta配置策略的具体实现——通过在外资券商（交易型）覆盖的行业间轮动获取超额Beta收益