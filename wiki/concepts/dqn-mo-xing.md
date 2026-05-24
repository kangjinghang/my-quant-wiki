---
type: concept
title: DQN模型（Deep Q-Network）
created: 2023-11-19
updated: 2023-11-19
tags: [深度学习, 强化学习, DQN, 择时, 可转债]
related: [qiang-hua-xue-xi, pytorch, zhuan-zhai-ze-shi-zhi-biao-ti-xi, ke-jie-shi-xing-fen-xi]
sources: ["[202311191427]中金转债择时体系2强化学习的逐步实现.md"]
---
# DQN模型（Deep Q-Network）

## 定义

DQN（Deep Q-Network）是结合深度神经网络的Q-learning算法，用神经网络近似动作价值函数Q(s,a)。在可转债择时场景中，[[zhong-jin-gu-shou|中金固收]]团队实现了完整的DQN框架用于端到端的仓位决策。

## 网络结构

采用简洁的双层全连接网络：

| 层 | 类型 | 说明 |
|---|------|------|
| fc1 | `nn.Linear(input_size, hidden_size)` | 输入层→隐藏层 |
| 激活 | `nn.ReLU` | 非线性激活 |
| 正则 | `nn.Dropout(0.2)` | 控制过拟合 |
| fc2 | `nn.Linear(hidden_size, action_size)` | 隐藏层→输出层（2个动作） |

默认隐藏层大小为32个神经元。

## Q-learning更新规则

目标Q值的计算公式：

```
Q_target = reward + γ × max(Q(s_next, a'))
```

即当期奖励加上折扣后的下一状态最大Q值。其中`max`的含义是智能体在下一期仍会选择价值最大的动作。

训练使用MSELoss和Adam优化器，在计算`q_next`时关闭梯度计算以节省资源。

## Epsilon-贪婪探索

训练时以概率ε（默认0.1）随机选择动作而非最优动作，保证策略探索。这是平衡探索（Exploration）与利用（Exploitation）的经典机制。

关键训练技巧：**探索性步骤免收交易费**——当交易动作出自epsilon随机选择时，不收取交易成本，避免高昂手续费压制智能体探索策略的可能性。

## Agent类核心方法

1. **`get_action(state, action_space, epsilon)`**：根据状态选择动作，训练时含随机探索
2. **`update(state, action, reward, next_state)`**：根据奖励和下一状态更新网络参数

## 简化说明

为保持框架简洁，本实现**省去了**标准DQN中常见的以下组件：
- 经验回放（Experience Replay）
- 目标网络（Target Network）
- 双重DQN（Double DQN）

作者指出投资者"有很大的优化空间"来补全这些增强组件。

## 关联

- 是[[qiang-hua-xue-xi|强化学习]]在转债择时中的具体实现
- 使用[[pytorch|PyTorch]]框架构建
- 可通过[[captum]]进行[[ke-jie-shi-xing-fen-xi|可解释性分析]]