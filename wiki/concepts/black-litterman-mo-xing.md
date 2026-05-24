---
type: concept
title: Black-Litterman模型
created: 2023-06-14
updated: 2026-05-23
tags: ["资产配置", "贝叶斯框架", "Black-Litterman", "资产配置模型", "贝叶斯方法", "主观观点", "高盛", "贝叶斯理论", "均值-方差优化", "量化模型", "BL模型", "均衡模型", "投资者观点", "优化模型", "贝叶斯", "组合优化", "固收+"]
related: ["jun-zhi-fang-cha-mo-xing", "feng-xian-ping-jia-ce-lve", "rpbl-zi-chan-pei-zhi-mo-xing", "da-lei-zi-chan-pei-zhi", "feng-xian-ping-jia-yu-feng-xian-yu-suan-mo-xing", "ni-xiang-you-hua", "zhu-guan-guan-dian-ju-zhen", "pyportfolio-opt", "guo-jun-liang-hua-pei-zhi-tuan-dui", "hong-guan-yin-zi-zi-chan-pei-zhi-kuang-jia", "feng-xian-ping-jie-mo-xing", "feng-xian-ping-jia-mo-xing", "ji-yu-hong-guan-yin-zi-de-zi-chan-pei-zhi", "da-lei-zi-chan-pei-zhi-ce-lve-luo-di-fang-fa", "guo-jun-jin-gong-pei-zhi-tuan-dui", "jun-zhi-fang-chai-mo-xing", "gu-shou-jia-zhi-neng-ti", "mu-biao-bo-dong-lv-you-hua", "xie-fang-cha-ju-zhen-shou-suo-gu-ji", "mo-xing-zhi-xin-shui-ping", "gradient-boosting-regressor"]
sources: ["[201912031552", "[202303222159", "[202304061018", "[202306141653", "[202401151506", "[202412031037", "[202504131421]"]
---

# Black-Litterman模型

## 定义

Black-Litterman模型（BL模型）是通过贝叶斯方法将市场均衡先验收益率与投资者主观观点相结合，生成后验收益率以用于组合优化的资产配置模型。该模型由Fisher Black和Robert Litterman于1992年在高盛公司开发，在[[jun-zhi-fang-chai-mo-xing|均值方差模型]]基础上提出，旨在克服马科维茨均值-方差优化对输入值高度敏感的缺陷，属于配置模型发展的第一阶段（资产配置阶段）的改进版本。

BL模型使用贝叶斯统计方法，以市场均衡回报作为资产收益的先验分布，结合投资者主观观点后形成资产收益的后验分布，再以新的收益均值与协方差矩阵代入均值方差模型求解最优权重。

## 核心思想

BL模型提供了一种将市场均衡和投资者主观观点相结合的框架，可以形成更加个性化和信息丰富的投资决策。其核心创新包括：

- **引入主观观点**：将主观观点引入投资模型，有效解决了均值-方差模型对预期收益过于敏感的问题，实现了量化模型与主观观点的结合。
- **贝叶斯框架**：通过贝叶斯框架将隐含的市场均衡收益率与投资者的观点进行混合，生成调整后的预期收益率，进而优化资产配置权重。
- **改善极端权重**：从基本面和经济学角度改善了均值-方差模型对输入过于敏感和输出权重极端的问题。

## 核心流程（四步法）

### 第一步：先验收益率

以市场均衡假设为基础——即所有投资者已根据风险偏好完成最优配置，市场组合为各资产市值加权组合。通过[[yin-han-feng-xian-yan-e-xi-shu|隐含风险厌恶系数]]（Lambda）和CAPM框架反推各资产的预期超额收益。

$$\pi = \lambda \Sigma w_{mkt} + r_f$$

其中$\pi$为先验收益率向量，$\lambda$为隐含风险厌恶系数，$\Sigma$为资产协方差矩阵，$w_{mkt}$为市值权重。

### 第二步：观点矩阵与信心矩阵

投资者对特定资产收益率设定绝对或相对预期（Q矩阵），并量化置信水平（Omega矩阵）。绝对观点直接设定某资产收益预期；相对观点设定资产间的收益差异。

### 第三步：贝叶斯整合

通过贝叶斯定理将先验收益率与投资者观点结合，得到后验收益率向量。投资者观点使各资产权重偏离"市场均衡"配置——更看多某资产则其权重高于市值占比。

$$E[R] = [(\tau\Sigma)^{-1} + P'\Omega^{-1}P]^{-1}[(\tau\Sigma)^{-1}\pi + P'\Omega^{-1}Q]$$

### 第四步：组合优化

将后验收益率向量和协方差矩阵代入组合优化模型（如[[mu-biao-bo-dong-lv-you-hua|目标波动率优化]]），求得各资产的最优权重。

## 与其他模型的关系

BL模型与[[feng-xian-ping-jia-mo-xing|风险平价模型]]和[[ji-yu-hong-guan-yin-zi-de-zi-chan-pei-zhi|基于宏观因子的资产配置策略]]共同构成[[guo-jun-jin-gong-pei-zhi-tuan-dui|国君金工配置团队]]大类资产配置的三大基础模型。相比风险平价模型仅关注风险分配，BL模型额外融入了投资者对市场的主动判断。

## 在因子配置框架中的定位

[[hong-guan-yin-zi-zi-chan-pei-zhi-kuang-jia|宏观因子资产配置框架]]继承并发展了BL模型"融合主观观点"的核心理念，但实现了从"资产层面观点"到"因子层面观点"的跃迁：

- **BL模型**：投资者直接表达对**资产收益**的观点
- **因子配置框架**：投资者表达对**宏观因子**的观点，通过优化框架转化为资产配置权重

国泰君安配置团队指出，其最优化框架保持了开放性，可以与BL等其他配置模型进行融合。

## 实践应用

### 国君金工配置团队

[[guo-jun-jin-gong-pei-zhi-tuan-dui|国君金工配置团队]]开发了BL模型的两个变体：

- **BL模型1**：2021年至今落地方案年化收益4.86%，最大回撤2.43%；增强方案年化收益5.14%
- **BL模型2**：2021年至今落地方案年化收益4.76%，最大回撤1.76%；增强方案年化收益5.39%

两个变体的区别在于投资者观点的输入方式或置信度设置不同（具体细节因合规要求未公开）。

通过[[da-lei-zi-chan-pei-zhi-ce-lve-luo-di-fang-fa|场内基金指数拟合方法]]，BL模型的配置信号可转化为由ETF/LOF组成的可投资组合，2023年夏普比率均在1.5以上（扣除双边万分之五交易费率后）。

### 中金固收的本土化实践

[[zhong-jin-gu-shou|中金固收]]在[[gu-shou-jia-zhi-neng-ti|固收+智能体]]框架中对BL模型进行了多项实践适配：

1. **基准替换**：将"市场均衡"（市值加权）替换为固定"股一债九"基准，更符合公募固收+产品的实际需求
2. **协方差矩阵优化**：采用[[xie-fang-cha-ju-zhen-shou-suo-gu-ji|Ledoit-Wolf收缩估计]]（目标为恒定相关矩阵），提升输入稳定性
3. **仓位约束**：直接嵌入优化器（债券≥80%，权益≤20%）
4. **换仓约束**：通过成本项或权重变动阈值控制换手率
5. **杠杆调节**：优化输出后按目标波动率缩放仓位
6. **量化观点替代**：以[[gradient-boosting-regressor|GBR模型]]输出替代主观观点，[[mo-xing-zhi-xin-shui-ping|模型置信水平]]替代主观置信度

### 示例资产组合

中金固收以三类子资产构建BL组合示例：

- **股票**：[[hu-shen-300-zhi-shu|沪深300指数]]（2024年末市值约19.21万亿元）
- **转债**：[[zhong-zheng-zhuan-zhai-zhi-shu|中证转债指数]]（2024年末市值约0.85万亿元）
- **纯债**：[[zhong-zhai-zong-he-zhi-shu|中债综合指数]]（2024年末市值约141.34万亿元）

截至2024年末，隐含风险厌恶系数为50.3x，三类资产先验预期收益率分别为21.06%、9.42%和2.04%。

## 参考文献

- He, G., & Litterman, R. (2002). *The intuition behind Black-Litterman model portfolios.* Available at SSRN 334304.
- Thomas M. Idzorek, *A Step-by-Step Guide to the Black-Litterman Model.*