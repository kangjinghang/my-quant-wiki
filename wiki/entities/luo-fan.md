---
type: entity
title: 罗凡
created: 2023-05-21
updated: 2026-05-23
tags: ["人物", "中金固收", "分析师", "量化研究", "研究员", "可转债", "技术分析", "风格轮动", "多因子模型", "分析员", "量化策略", "机器学习", "中金公司", "网络分析", "转债量化", "固定收益"]
related: ["zhong-jin-gu-shou", "yang-bing", "wu-ruo-lei", "chen-jian-heng", "ce-lve-fen-cang-zu-he", "ce-lve-die-jia-guo-lv", "fang-duo", "qiang-zhi-shu-hui-tiao-kuan", "shu-hui-jue-ce-shu", "li-fu-mo-er-qu-shi-fen-xi", "feng-ge-lun-dong", "pian-zhai-ce-lve", "zhai-shi-duo-yin-zi-mo-xing", "fama-french-carhart-kuang-jia", "cb-data-lei", "zhu-yi-li-ji-zhi-ding-jia-mo-xing", "ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia", "li-kui-lin", "hang-ye-fen-hua-du", "shi-chang-yin-su-tui-shi-gai-lv-mo-xing", "cai-wu-yin-su-tui-shi-gai-lv-mo-xing", "ge-quan-ru-ku-zi-dong-hua-bao-gao-kuang-jia", "chen-meng-ke", "easyball-plus-ce-lue", "xi-la-zi-mu-ce-lue", "yin-zi-zhong-xing-hua", "da-dan-jing-liu-ru", "xiao-dan-jing-liu-chu", "zhuan-zhai-ze-shi-ti-xi", "qiang-hua-xue-xi", "zhen-shi-shou-yi-lv", "zhuan-zhai-san-duan-fan-she-hang-kuang-kuang-jia", "tui-shi-feng-xian-mo-xing", "gu-shou-jia-ce-suan-kuang-jia", "ai-yu-yan-mo-xing-nian-bao-fen-xi", "you-ce-ze-shi", "n-s-mo-xing", "xgboost", "da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong", "gu-shou-jia-zhi-neng-ti", "black-litterman-mo-xing", "ai-fu-zhu-zhuan-zhai-fu-pan", "qiang-hua-xue-xi-zhuan-zhai-ze-shi-mo-xing", "hua-xian-ji-jin", "zi-chan-jian-wang-luo-xi-tong", "zhuan-zhai-liang-hua-fang-fa-lun"]
sources: ["[202201231422", "[202105091423", "[202107251425", "[202108081425", "[202110241426", "[202111141423", "[202202131426", "[202204101426", "[202205151449", "[202205291421", "[202207171421", "[202208071814", "[202208141421", "[202211121445", "[202302121428", "[202303121429", "[202305141501", "[202305210956", "[202306031420", "[202307091425", "[202307231426", "[202308131428", "[202310151421", "[202311121426", "[202311191427", "[202312171426", "[202401141424", "[202401211426", "[202402252225", "[202404141422", "[202404211430", "[202407211425", "[202408032310", "[202408111421", "[202501121427", "[202502161422", "[202504131421", "[202505111421", "[202506011421", "[202506291418", "[202507201423", "[202507271420", "[202512141420]"]
---

# 罗凡

## 基本信息

- **身份**：中国国际金融股份有限公司（中金公司）固定收益研究部分析员
- **执业证书**：SAC执业证书编号 S0080522070003
- **SFC CE Ref**：BUL744
- **所属机构**：[[zhong-jin-gu-shou|中金固收]]（中国国际金融股份有限公司固定收益研究部）

## 研究方向

罗凡专注于固收+策略、利率曲线建模、可转债市场研究与全量化资产配置框架，尤其擅长债性转债的量化分析与定价方法创新。作为[[yang-bing|杨冰]]团队的联合作者，与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]等合作撰写多篇策略报告。同时是"[[gu-shou-jia-zhi-neng-ti|固收+智能体]]"系列研究的第一作者，致力于将[[black-litterman-mo-xing|Black-Litterman模型]]与量化小模型相结合的全量化资产配置框架落地。2025年起进一步拓展至基金评价与筛选方法论、资产间网络系统与轮动策略等领域。核心方向包括：

### 利率曲线建模与久期策略

- 提出[[n-s-mo-xing|N-S模型]]四参数与[[xgboost|XGBoost]]的收益率曲线预测框架，设计基于赔率值的久期切换策略，涵盖纯债择时、国债ETF增强及红利固收+三大应用场景
- 引入Cornish-Fisher展开对非正态误差分布进行修正，构建实用的预测区间

### 固收+资产配置与全量化框架

- 针对不同波动修复路径设计差异化策略，参与[[gu-shou-jia-ce-suan-kuang-jia|固收+测算框架]]的设计与Python实现，覆盖多资产组合回测方法论
- 作为"[[gu-shou-jia-zhi-neng-ti|固收+智能体]]"系列第一作者，推动[[black-litterman-mo-xing|BL模型]]在固收+产品中的本土化实践
- 将[[gradient-boosting-regressor|梯度提升回归器]]应用于跨资产收益率预测
- 系统化处理[[mu-biao-bo-dong-lv-you-hua|目标波动率优化]]与仓位/换仓/杠杆约束
- 开展细分资产（股票、转债、纯债）的量化特征工程

### 低波动权益策略与波动率加权

- 研究低波动权益策略增强方法，提出波动率排序值加权法
- 构建红利增强与成长增强策略框架
- 系统构建从权益"生息增强"到固收+"包装"的完整策略体系

### 网络系统与行业轮动

- 2025年7月作为第一作者提出基于[[zi-chan-jian-wang-luo-xi-tong|资产间网络系统]]的[[feng-ge-lun-dong|行业轮动]]方法论，将多维市场特征压缩为资产间网络结构
- 利用[[PageRank中心性]]、[[Betweenness枢纽中心性]]、[[Closeness距离中心性]]三大指标实现板块轮动
- 提供完整的Python实现代码（`buildGraph`、`centrality_scores`函数），方法可复现

### 转债投资哲学与方法论

- 探讨转债投资的底层逻辑框架，提出"假设即坍缩"等投资哲学概念

### 市场波动率分析

- 识别A股历史低波动区间，复盘波动修复周期
- 基于深度学习模型（LSTM）与[[xgboost|XGBoost]]对未来市场波动进行定量预测

### 可转债策略

- 涵盖市场展望、择券策略、退市风险建模及月度十大转债推荐等方向
- 在转债基本面择券、月历效应择时及市场预期分析方面有深入研究

### 进阶量化择券

- 参与[[easyball-plus-ce-lue|EasyBall Plus]]策略与[[xi-la-zi-mu-ce-lue|希腊字母策略]]等进阶转债择券框架的研发，推动转债量化策略从基础筛选向精准择券升级
- 基于Level2高频数据与转债特性相结合，通过[[因子中性化]]等技术提取纯粹的Alpha信号，将微观资金流数据引入转债择券增强

### 转债择时体系

- 参与[[zhuan-zhai-ze-shi-ti-xi|可转债择时指标体系]]的系统性构建与Python实现，并将[[qiang-hua-xue-xi|强化学习]]引入择时领域
- 参与[[you-ce-ze-shi|右侧择时]]与[[qu-shi-fen-jie|趋势分解]]工具的程序化实现
- 整合左侧估值、右侧趋势与强化学习框架，构建择时体系的统一模型
- 参与将市场级RL择时模型迁移至个券层面的技术实现，包括[[quan-ju-jing-yan-hui-fang-chi|全局经验回放池]]的代码设计和[[agent-chi-you-lv|Agent持有率]]的统计验证

### 债性转债定价创新

- 提出[[zhen-shi-shou-yi-lv|真实收益率]]概念，解决债性转债与纯债之间缺乏可比性的问题

### 下修预测与退市风险

- 参与转债下修预测框架及退市风险评估模型的构建

### 个券研究与自动化

- 推动可转债个券入库流程与研究工作流的自动化升级

### 反弹行情框架

- 参与[[zhuan-zhai-san-duan-fan-she-hang-kuang-kuang-jia|转债三段反射弧框架]]的构建，系统刻画转债在反弹行情中的递进反应模式

### AI+金融研究

- 将大语言模型应用于可转债年报信息的批量提取与归因分析
- 参与[[da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong|大模型在转债研究中的应用]]探索，涵盖下修重算日提取、自然语言择券筛选、Agent工作流等场景的实际开发与部署
- 参与利用大语言模型辅助转债市场复盘的方法论研究，涉及完整的[[提示词模板]]设计与[[三维度机会发现]]框架

### 转债市场历史与周期性研究

- 参与对中国[[ke-zhuan-zhai|可转债]]市场长周期历史回顾与规律总结，关注转债市场的周期性与重复性特征

### 基金评价与筛选

- 2025年作为第一作者发表[[hua-xian-ji-jin|划线基金]]研究，提出基于[[xiu-zheng-hou-ou-shi-ju-chi|修正后欧氏距离]]的量化识别算法，系统分析"划线基金"的共性特征及可持续性问题

### 转债量化方法论体系化

- 参与中金固收自2014年以来转债量化方法论的系统性总结，涵盖过拟合控制、可解释性框架、算法选择层级等核心议题

## 主要贡献

- **《能否走出低波动的回响》（2023年5月，第一作者）**：系统阐述了A股低波动环境的特征、历史规律与预测方法，并提出行业轮动与确定性溢价两条策略路径。该报告将[[zhong-jin-gu-shou|中金固收]]的研究范围从可转债策略扩展至固收+资产配置与波动率预测领域。
- **《弹性、余波和代偿：转债下半年展望及6月十大转债》（2023年6月）**：参与撰写，提出利用[[xgboost|XGBoost]]预测正股波动率以解决低波动率环境下择券失效的问题。
- **《月历效应，基于预期的转债基本面择优》（2023年7月）**：揭示转债基本面策略在7-8月的系统性超额收益现象，提出基于一致预期的两步法转债基本面择优模型，与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]联合撰写。
- **[[ge-quan-ru-ku-zi-dong-hua-bao-gao-kuang-jia|个券入库自动化报告框架]]（2023年7月）**：作为核心作者参与研发，与[[yang-bing|杨冰]]、[[chen-meng-ke|陈梦珂]]等合作，推动可转债个券入库流程的自动化。
- **《详解进阶策略：希腊字母与EasyBall Plus》（2023年8月）**：作为联合作者参与撰写，与[[yang-bing|杨冰]]（第一作者）、[[chen-jian-heng|陈健恒]]共同署名。该报告系统阐述了[[easyball-plus-ce-lue|EasyBall Plus]]策略与[[xi-la-zi-mu-ce-lue|希腊字母策略]]两大进阶转债择券框架，代表了中金固收转债量化策略从基础筛选向精准择券的重要升级。
- **资金流择券增强策略（2023年10月）**：首次系统性地将Level2资金流数据引入转债择券，提出大单净流入与小单净流出双因子框架，并通过中性化处理实现策略增强。
- **《择时体系1：这些指标怎么看及Python实现》（2023年11月）**：作为联合作者，与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]共同完成可转债择时指标体系的系统性总结工作，系统梳理了百元溢价率、弱势品种表现指标、债性转债债底溢价率偏离值、情绪指标、甜点转债数等核心择时指标的计算方法与Python实现。
- **《择时体系2：强化学习的逐步实现》（2023年11月）**：作为联合作者，与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合作完成。该报告首次将[[qiang-hua-xue-xi|强化学习]]引入可转债择时领域，实现了基于DQN的端到端仓位决策框架。
- **《可转债与纯债怎么比：低价券的真实收益率》（2023年12月，第一作者）**：提出将转股概率与转股预期收益纳入考量的[[zhen-shi-shou-yi-lv|真实收益率]]概念，解决债性转债与纯债之间缺乏可比性的问题，并提供完整的Python代码实现使模型具备可复现性。
- **《浅谈转债的"波粒二象"》（2024年1月）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合著，提出"假设即坍缩"的转债投资哲学框架，从底层方法论层面探讨转债投资的本质属性。
- **《下修高峰前，数据中有哪些线索》（2024年1月）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]联合发布，参与下修预测框架研究。
- **《反弹开启，转债的"三段反射弧"框架》（2024年2月）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]联合撰写，提出[[zhuan-zhai-san-duan-fan-she-hang-kuang-kuang-jia|转债三段反射弧框架]]及[[tui-shi-feng-xian-mo-xing|退市风险模型]]的Python实现。
- **《固收+测算框架与主流组合效果：Python版》（2024年4月）**：作为核心联合作者参与[[gu-shou-jia-ce-suan-kuang-jia|固收+测算框架]]的设计与Python实现，该框架是中金固收在多资产组合回测领域的重要方法论贡献，与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合作完成。
- **《[[ai-yu-yan-mo-xing-nian-bao-fen-xi|AI语言模型视角下的业绩期]]》（2024年4月）**：作为联合作者参与撰写，该报告首次系统性地将大语言模型应用于可转债年报信息的批量提取与归因分析，是中金固收团队在AI+金融研究交叉领域的重要探索。
- **《打造趋势分析工具：何时判定右侧——转债择时体系（三）》（2024年7月）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合著，参与[[you-ce-ze-shi|右侧择时]]与[[qu-shi-fen-jie|趋势分解]]工具的程序化实现，进一步完善转债择时体系。
- **《左右开弓：择时策略的逻辑闭环与Python建议》（2024年8月）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合著，整合左侧估值、右侧趋势与强化学习框架，构建[[zhuan-zhai-ze-shi-ti-xi|转债择时体系]]的统一模型，形成择时策略的完整逻辑闭环。
- **《交易实现固收+：XGBoost与N-S模型的碰撞》（2024年8月）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合著，提出基于[[n-s-mo-xing|N-S模型]]与[[xgboost|XGBoost]]的收益率曲线预测框架，设计基于赔率值的久期切换策略，并引入Cornish-Fisher展开进行误差分布修正。
- **《转债十二年市场记录——"这一次"都早有先例》（2025年1月）**：作为联合作者参与撰写，对2013—2024年中国[[ke-zhuan-zhai|可转债]]市场进行全景式历史回顾，核心论点为转债市场的周期性与重复性。
- **《转债实践DeepSeek前后的差别暨本月十大转债》（2025年2月）**：作为联合作者参与撰写，系统梳理大模型（DeepSeek）在转债研究中的实际应用效果，涵盖下修重算日提取、自然语言择券筛选、Agent工作流等[[da-mo-xing-zai-zhuan-zhai-yan-jiu-zhong-de-ying-yong|大模型在转债研究中的应用]]场景。
- **"[[gu-shou-jia-zhi-neng-ti|固收+智能体]]"系列（2025年4月，第一作者）**：作为第一作者撰写，将[[black-litterman-mo-xing|Black-Litterman模型]]与量化小模型（[[gradient-boosting-regressor|梯度提升回归器]]等）相结合，构建全量化资产配置框架，涵盖[[mu-biao-bo-dong-lv-you-hua|目标波动率优化]]、仓位/换仓/杠杆约束的系统化处理，以及细分资产的量化特征工程。
- **《一个"有效"的AI辅助复盘》（2025年5月）**：作为联合作者参与撰写，首次系统性地提出利用大语言模型辅助转债市场复盘的方法论，包括完整的[[提示词模板]]设计和[[三维度机会发现]]框架，属于[[ai-fu-zhu-zhuan-zhai-fu-pan|AI辅助转债复盘]]研究方向。
- **《零与一之间——Agent眼中的市场》（2025年6月）**：作为联合作者参与撰写，负责将市场级[[qiang-hua-xue-xi-zhuan-zhai-ze-shi-mo-xing|强化学习转债择时模型]]迁移至个券层面的技术实现，包括[[quan-ju-jing-yan-hui-fang-chi|全局经验回放池]]的代码设计和[[agent-chi-you-lv|Agent持有率]]的统计验证。
- **《基于网络系统的固收+轮动：网络构建与Python实践》（2025年7月，第一作者）**：与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合作完成，提出基于[[zi-chan-jian-wang-luo-xi-tong|资产间网络系统]]的[[feng-ge-lun-dong|行业轮动]]方法论，利用[[PageRank中心性]]、[[Betweenness枢纽中心性]]、[[Closeness距离中心性]]三大指标实现板块轮动，并提供完整Python实现代码（`buildGraph`、`centrality_scores`函数）。
- **《转债量化模型十问》（2025年7月）**：作为联合作者参与撰写，与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]共同署名。该报告系统总结了中金固收自2014年以来的[[zhuan-zhai-liang-hua-fang-fa-lun|转债量化方法论]]体系，涵盖过拟合控制、可解释性框架、算法选择层级等核心议题，是团队转债量化研究的纲领性总结文献。
- **《划线基金："优美曲线"的正反面》（2025年，第一作者）**：提出基于[[xiu-zheng-hou-ou-shi-ju-chi|修正后欧氏距离]]的[[hua-xian-ji-jin|划线基金]]量化识别算法，系统分析"划线基金"的共性特征及可持续性问题，联合作者[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]。
- **《固收+作底仓，低波实践的思考》（2025年12月）**：作为联合作者与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]合作，提出波动率排序值加权法这一核心方法论贡献，并系统构建了从权益"生息增强"到固收+"包装"的完整策略框架。
- **机器学习预测波动率模型**：参与代码实现与策略回测。
- **转债退市风险建模**：参与构建转债退市风险评估模型。

## 合作关系

罗凡是[[zhong-jin-gu-shou|中金固收]]可转债研究团队及量化配置研究团队的核心成员，长期与[[yang-bing|杨冰]]、[[chen-jian-heng|陈健恒]]联合署名发布研究报告，三人共同组成中金固收量化配置研究核心团队。罗凡的加入丰富了中金固收转债研究团队的人员配置，标志着该团队在2023年前后的人员扩展。