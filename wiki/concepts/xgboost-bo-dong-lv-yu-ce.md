---
type: concept
title: XGBoost波动率预测
created: 2023-07-09
updated: 2026-05-22
tags: [可转债, 波动率, 机器学习, XGBoost, 中金固收, 波动率预测]
related: [xgboost, ge-quan-ru-ku-zi-dong-hua-bao-gao-kuang-jia, ke-zhuan-zhai, zhong-jin-gu-shou, xi-la-zi-mu-ce-lue, black-scholes-mo-xing]
sources: ["[202307091425", "[202308131428"]中金可转债个券入库机器能帮我们做到哪一步.md", "[202308131428]中金固收可转债详解进阶策略希腊字母与EasyBallPlus.md"]
---
# XGBoost波动率预测

## 定义

结合长/中/短期历史波动率、换手率、市值及机构化程度等多维特征，利用[[xgboost|XGBoost]]梯度提升树模型预测可转债正股未来实际波动率的机器学习方法。由[[zhong-jin-gu-shou|中金固收]]团队在《弹性、余波和代偿：转债下半年展望及6月十大转债》中首次提出。

该方法也是[[xi-la-zi-mu-ce-lue|希腊字母策略]]的核心技术组件，替代传统的隐含波动率进入转债希腊字母（尤其是Gamma）的计算。

## 理论基础

在[[black-scholes-mo-xing|Black-Scholes模型]]的偏微分方程框架下：

- 若正股波动率 = 隐含波动率 → 转债回报 = 无风险收益率（无超额收益）
- 若正股预测波动率 > 隐含波动率 → 产生超额回报机会

因此，准确预测正股未来波动率是识别Alpha的关键。传统方法使用隐含波动率（市场定价的反推），而XGBoost方法通过历史特征学习来预测未来实际波动率。

## 核心动机

波动率是[[ke-zhuan-zhai|可转债]]投资价值的关键变量，直接影响期权价值和盈亏比。传统方法取过去180日波动率存在明显缺陷：

- **近因偏差**：可能高估近期的股价波动
- **信息损失**：忽视波动率的长期性质和其他影响因素

## 模型设计

- **模型类型**：`XGBRegressor`（XGBoost回归器）
- **模型文件**：`xgb40Days.json`（预测未来40天波动率）
- **输入特征**：
  - 长期历史波动率
  - 中期历史波动率
  - 短期历史波动率
  - 换手率
  - 市值
  - 机构化程度
- **输出**：未来40天波动率预测值

## 实现方式

```python
def predictStockVol(code, date):
    model = xgb.XGBRegressor()
    model.load_model("xgb40Days.json")
    dfTheX = getDataForPredict([code], date)
    ret = predictVol(dfTheX, model)
    return ret[0]
```

## 应用场景

### 个券入库自动化报告框架

作为[[ge-quan-ru-ku-zi-dong-hua-bao-gao-kuang-jia|个券入库自动化报告框架]]中"正股基本情况小结"模块的核心组件，为股权信息分析中的"正股弹性"评价提供定量基础。

### 希腊字母策略

XGBoost波动率预测是希腊字母策略与简单BS公式应用的**核心差异点**：

1. **传统做法**：用BS公式计算理论价格与市场价格之差
2. **希腊字母策略**：用XGBoost预测波动率替换Gamma计算中的波动率输入，使"高波动"因子定量表达在择券框架上

## 局限性

- **过拟合风险**：机器学习模型在金融时间序列上的过拟合是常见挑战（作者在风险提示中明确指出）
- **透明度不足**：模型的具体特征工程、训练数据范围、超参数配置均未充分披露
- **缺乏对比验证**：文中未与GARCH等传统波动率模型进行对比
- **样本外表现未知**：模型训练细节和样本外表现未披露
- **风格偏倚**：以波动率为核心预测变量天然倾向高波动小盘品种