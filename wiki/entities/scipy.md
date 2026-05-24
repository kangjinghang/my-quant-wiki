---
type: entity
title: scipy（Python科学计算库）
created: 2020-11-08
updated: 2026-05-21
tags: [Python, 科学计算, 量化工具]
related: ["dai-yue-shu-xian-xing-hui-gui", "zhuan-zhai-ji-jin-feng-ge-fen-jie", "sklearn", "python-bian-cheng-yu-yan", "fen-bu-guo-lv-ce-suan"]
sources: ["[202011081425", "[202103071445"]中金固收固收转债基金的风格分解与Python实现201108.md"]
---

# scipy（Python科学计算库）

**scipy**是[[python-bian-cheng-yu-yan|Python]]生态中最核心的科学计算库之一，构建于 NumPy 之上，提供数值优化、插值、积分、线性代数、统计等高级数值计算功能模块。

## 核心模块

- **scipy.optimize**：非线性最小二乘优化（`leastsq`、`minimize`），是带约束回归的实现基础
- **scipy.stats**：统计分布与假设检验
- **scipy.linalg**：高级线性代数运算

## 在量化研究中的应用

### 转债基金风格分解

在[[zhong-jin-gu-shou|中金固收]]的转债基金风格分解研究中，scipy的`scipy.optimize.leastsq`函数被用于实现[[dai-yue-shu-xian-xing-hui-gui|带约束线性回归]]——将基金超额收益分解为风格暴露收益和纯择券Alpha。

#### 具体用法
- `leastsq`是最小二乘优化函数，通过自定义残差函数和约束条件，求解基金在四大风格指数（Big/LP/LPrem/EQ）上的最优beta暴露
- 约束条件通过残差函数中的惩罚项实现：beta≥0、总beta≤140%、股票beta≤20%

### 分步过滤测算

在[[zhong-jin-gu-shou|中金固收]]的[[fen-bu-guo-lv-ce-suan|分步过滤测算]]框架中，`scipy.optimize.leastsq`被用于实现[[dai-yue-shu-duo-yuan-hui-gui|带约束的多元回归]]。由于[[sklearn|sklearn]]的`LinearRegression`不原生支持系数约束，中金固收团队通过`leastsq`手动构建误差函数，在目标函数中加入惩罚项（系数小于0时施加极大惩罚），确保回归系数具有经济学意义（非负的风格权重）。

## 与sklearn的关系与对比

[[sklearn|sklearn]]与scipy在基金风格归因流程中分工明确、配合使用：

| 工具 | 适用场景 | 在风格归因中的角色 |
|------|---------|------------------|
| sklearn | 标准回归任务，无系数约束 | 第一步一元回归和指数提纯；在[[cl-gui-yin-mo-xing|CL模型]]中用于普通线性回归 |
| scipy | 需要自定义约束或非标准优化的场景 | 最终的带约束多元回归（系数非负、总暴露上限等） |

scipy的`leastsq`支持更灵活的约束优化，适用于需要限制参数范围的回归场景，弥补了sklearn在约束回归方面的不足。