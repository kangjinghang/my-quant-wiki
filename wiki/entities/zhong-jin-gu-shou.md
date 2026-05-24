---
type: entity
title: 中金固收
created: 2019-05-19
updated: 2024-07-21
tags: ["研究团队", "中金公司", "固定收益", "可转债", "量化", "量化研究", "机构", "券商研究团队", "组织"]
related: ["yang-bing", "fang-duo", "ji-jiang-fan", "ke-zhuan-zhai-ding-jia-mo-xing", "dong-bei-gu-shou", "hua-chuang-jin-gong", "ke-zhuan-zhai", "ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia", "wu-ruo-lei", "chen-jian-heng", "xin-quan-ding-wei-fang-fa", "luo-fan", "zhang-yi-chi", "dong-xu", "fan-yang-yang", "guo-zhai-qi-huo-ding-dan-liu-jiao-yi-ce-lue"]
sources: ["[201811221706", "[201905191753"]中金固收可转债简易的转债策略测试框架以及python实现方法201905.md", "[201907291729]中金固收可转债转债基金择时择券能力如何区分及Python实现方法2019.md", "[202407211425]中金固收打造趋势分析工具何时判定右侧转债择时体系三.md"]
---
# 中金固收

**中金固收**是中国国际金融股份有限公司（中金公司）旗下的固定收益研究团队，专注于可转债交易策略回测框架、基金归因分析、趋势择时工具开发及Python量化实现。

## 研究方向

### 可转债策略回测框架
提供模块化Python代码结构，含初始化、循环调仓和净值计算三大模块，支持[[ke-zhuan-zhai-ce-lve-hui-ce-kuang-jia|自定义指数编制]]和[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]。

### 转债基金归因分析
运用[[cl-gui-yin-mo-xing|CL模型]]对转债基金进行[[ze-shi-neng-li|择时能力]]与[[ze-juan-neng-li|择券能力]]的拆分分析。

### 转债择时体系（2024年新增）
构建[[qu-shi-fen-jie|趋势分解]]工具链，论证[[you-ce-ze-shi|右侧择时]]对转债投资者的不可替代性，提供从K线预处理到交互可视化的完整程序化方案，并探索简易神经网络辅助趋势判断。

## 核心团队成员

- [[yang-bing|杨冰]] — 分析员，转债策略回测框架、基金归因分析及趋势择时工具的核心研究者
- [[fang-duo|房铎]] — 联系人，策略回测框架联合作者
- [[ji-jiang-fan|姬江帆]] — 分析员，策略回测框架联合作者
- [[wu-ruo-lei|吴若磊]] — 联系人，基金归因分析联合作者
- [[chen-jian-heng|陈健恒]] — 分析员，基金归因分析及趋势择时联合作者
- [[luo-fan|罗凡]] — 分析员，趋势择时体系联合作者

## 数据与工具

数据主要来源于[[wan-de|万得（Wind）]]终端，代码实现全部基于[[python-bian-cheng-yu-yan|Python]]，使用包括pandas、scikit-learn、PyTorch、pyecharts等工具库。