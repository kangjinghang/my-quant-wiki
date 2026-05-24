---
type: entity
title: PyTorch
created: 2022-08-07
updated: 2026-05-23
tags: ["工具", "深度学习框架", "机器学习", "Python", "深度学习", "框架"]
related: ["zhu-yi-li-ji-zhi-ding-jia-mo-xing", "python-bian-cheng-yu-yan", "sklearn", "zhuan-zhai-shu-xing-yu-ce-mo-xing", "lstm-mo-xing", "dqn-mo-xing", "qiang-hua-xue-xi", "captum", "dqn-qiang-hua-xue-xi-ze-shi-mo-xing", "yu-xun-lian-mo-xing-wei-tiao"]
sources: ["[202208071814", "[202302121428", "[202305210956", "[202311191427", "[202408032310"]", "[202408032310]"]
---

# PyTorch

PyTorch（import名称为`torch`）是由Meta AI（原Facebook AI Research）开发的开源深度学习框架，基于[[python-bian-cheng-yu-yan|Python]]编程语言，以动态计算图和张量（Tensor）运算为核心，以Python原生风格著称，广泛应用于学术研究和工业界的深度学习项目。

## 在量化投研中的应用

[[zhong-jin-gu-shou|中金固收]]团队在可转债量化研究中多次引入PyTorch，实现了从传统统计学习向深度学习的技术栈演进。

### 注意力机制定价模型（2022）

在[[zhu-yi-li-ji-zhi-ding-jia-mo-xing|可转债注意力机制定价模型]]中，PyTorch被用作核心算法的构建框架。新模型实际仅使用一层结构，核心为一个15维可训练权重参数（`nn.Parameter`），通过前向传播函数实现注意力加权距离计算与预测。模型结构极其轻量，单只转债推理仅需约6毫秒。

### 转债属性预测模型（2023）

在[[zhuan-zhai-shu-xing-yu-ce-mo-xing|转债属性预测模型]]中，PyTorch用于构建转债股债性得分预测的神经网络模型。模型结构为简单的5-5-1全连接网络：

- `nn.Linear(5, 5)` → `nn.ReLU6()` → `nn.Linear(5, 1)`
- 使用Adam优化器和MSE损失函数进行训练
- 能够处理转债属性与影响因素之间的非线性关系（如规模超过100亿元后属性趋于稳定的边际递减效应）

### 波动率预测模型（2023）

在波动率预测研究中，PyTorch被用于构建[[lstm-mo-xing|LSTM模型]]，具体实现为自定义`LSTMvol`网络类：

- `nn.LSTM`：构建2层LSTM结构（hidden_size=16）
- `nn.Linear`：全连接输出层
- `torch.optim.Adam`：Adam优化器，学习率0.001
- 支持CUDA GPU加速训练
- 输入维度为3（波动率、振幅、换手率），输出维度为1（未来21日波动率）
- 训练循环1000个epoch
- 模型参数设定放开，适应各类投资者自行训练

### 转债择时DQN模型（2023）

在转债择时研究中，PyTorch是[[dqn-mo-xing|DQN模型]]及[[qiang-hua-xue-xi|强化学习]]的核心实现工具。中金固收团队使用PyTorch构建了完整的DQN框架：

- `torch.nn`：构建DQN神经网络（`nn.Linear`线性层、`nn.ReLU`激活函数、`nn.Dropout`正则化）
- `torch.optim`：Adam优化器用于网络参数更新
- `nn.MSELoss`：均方误差损失函数，用于Q值更新
- `torch.no_grad()`：在计算下一期Q值时关闭梯度以节省计算资源
- `torch.argmax`：选择Q值最大的动作

核心代码结构如下：

```python
import torch
import torch.nn as nn
import torch.optim as optim

class DQN_InOne(nn.Module):
    def __init__(self, input_size, hidden_size, action_size):
        super(DQN_InOne, self).__init__()
        self.fc1 = nn.Linear(input_size, hidden_size)
        self.fc2 = nn.Linear(hidden_size, action_size)
        self.dropout = nn.Dropout(0.2)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = self.dropout(x)
        x = self.fc2(x)
        return x
```

### DQN强化学习择时模型（2024）

在2024年发布的转债择时体系报告中，PyTorch被用作[[dqn-qiang-hua-xue-xi-ze-shi-mo-xing|DQN强化学习择时模型]]的核心实现框架。报告提供了完整的Agent类实现，包含：

- `get_action`方法：ε-greedy策略选择动作
- `update`方法：基于Q-learning的参数更新

微调阶段通过`param.requires_grad = False`冻结不需要调整的参数，仅微调第一层全连接层，使用以下模块：

- **`torch.optim`**：SGD优化器用于微调阶段
- **`nn.CrossEntropyLoss`**：微调阶段的交叉熵损失函数（区别于训练阶段的MSE损失）

## 关键代码组件

### 模型构建

- `nn.Module`：作为基类构建自定义模型/网络结构（注意力机制定价模型、波动率LSTM模型、DQN模型等）
- `nn.Parameter`：定义可训练权重向量（注意力机制定价模型）
- `nn.Linear`：全连接层（转债属性预测模型、波动率LSTM模型、DQN模型）
- `nn.LSTM`：长短期记忆网络层（波动率预测模型）
- `nn.ReLU6()`：上有顶下有底的激活函数，匹配转债属性0–100%的数值边界特性
- `nn.ReLU`：标准ReLU激活函数（DQN模型）
- `nn.Dropout`：正则化层，防止过拟合（DQN模型）
- `nn.functional.softmax`：实现距离到权重的映射

### 数据处理

- `torch.tensor`：数据从DataFrame转为张量
- `Data.TensorDataset`与`Data.DataLoader`：构建批次训练数据

### 优化训练

- `torch.optim.Adam`：自适应学习率优化器，用于训练阶段
- `torch.optim.SGD`：随机梯度下降优化器，用于[[yu-xun-lian-mo-xing-wei-tiao|预训练模型微调]]阶段
- `nn.MSELoss`：均方误差损失函数，用于训练阶段Q值更新
- `nn.CrossEntropyLoss`：交叉熵损失函数，用于微调阶段

## 与sklearn的对比

本维基此前记录的量化研究主要使用[[sklearn|sklearn（scikit-learn）]]进行CL归因模型中的回归计算。PyTorch的引入标志着量化转债研究从传统机器学习（回归、分类）向深度学习（可微分编程、端到端训练）的升级。相较于sklearn，PyTorch在以下方面具有显著优势：

- 自定义模型架构的灵活性
- 梯度反向传播与端到端训练
- GPU加速支持（CUDA）
- 处理非线性关系的能力

## 关联

- [[captum]]是PyTorch生态中的可解释性库，基于PyTorch模型进行梯度归因分析
- 与[[python-bian-cheng-yu-yan|Python]]深度集成，是转债量化研究从传统统计方法向深度学习扩展的标志