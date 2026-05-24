---
type: concept
title: DQN强化学习择时模型
created: 2024-08-03
updated: 2024-08-03
tags: [强化学习, DQN, 深度学习, 择时策略, 可转债]
related: [zhuan-zhai-ze-shi-ti-xi, pytorch, yu-xun-lian-mo-xing-wei-tiao, zhuan-zhai-gu-zhi-jing-jian-san-yin-zi]
sources: ["[202408032310]中金转债左右开弓择时策略的逻辑闭环与Python建议.md"]
---
# DQN强化学习择时模型

使用深度Q网络（Deep Q-Network, DQN）的强化学习架构，应用于[[ke-zhuan-zhai|可转债]]择时决策。该模型直接输出买卖信号（"应对建议"）而非收益率预测值，是[[zhuan-zhai-ze-shi-ti-xi|转债择时体系]]的核心决策层。

## 模型架构

### Agent类设计

```
Agent
├── DQN_InOne网络（input_size → hidden_size → action_size）
├── Adam优化器（lr=0.001, weight_decay=0.0005）
├── 折扣因子 gamma = 0.9
└── MSELoss损失函数
```

### 核心方法

- **`get_action(state, action_space, epsilon=0.1)`**：ε-greedy策略，以ε概率随机探索，否则选择Q值最大的动作
- **`update(state, action, reward, next_state)`**：Q-learning参数更新，目标值 = reward + γ × max(Q(next_state))

## 输入输出

| 维度 | 变量 | 来源 |
|------|------|------|
| 输入1 | 价格中位数 | [[zhuan-zhai-gu-zhi-jing-jian-san-yin-zi|左侧估值]] |
| 输入2 | 隐含波动率中位数 | 左侧估值 |
| 输入3 | 债底溢价率20日偏离度 | 左侧估值 |
| 输入4 | 趋势模型值 | 右侧趋势 |
| **输出** | 买卖信号 | 强化学习决策 |

## 设计理念：应对建议而非收益预测

报告明确提出不做"收益率预测"而做"应对建议"：
- **回归模型问题**：倾向于输出接近零的值（类似最小二乘拟合），缺乏实用性
- **RL优势**：直接输出买卖动作，买入依据是"盈利空间大"而非"收益预期高"
- **闭环逻辑**：卖出信号由同一模型在合适时机触发，确保买入与卖出的逻辑一致性

## 训练策略

- **排除2015年**：转债个数一度仅2-4只，统计数据有效性严重受损
- **训练集**：2010-2014 + 2016-2019
- **样本外**：2020年后
- **训练次数**：3000次迭代

## 实证表现

- 超额回报主要来自2021年后的样本外期间（震荡市中择时效果显著）
- 2018-2020年单边上行期，模型保持多头，择券比择时更重要
- 2020-2023年模型输出接近0.5时出现犹豫不定，信号频繁切换

## 技术实现

使用[[pytorch|PyTorch]]框架实现，核心模块：
- `torch.nn`：网络结构
- `torch.optim`：Adam（训练）+ SGD（微调）
- `nn.MSELoss`：训练损失
- `nn.CrossEntropyLoss`：微调损失
