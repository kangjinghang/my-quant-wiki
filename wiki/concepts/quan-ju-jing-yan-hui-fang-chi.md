---
type: concept
title: 全局经验回放池（GlobalReplayBuffer）
created: 2025-06-01
updated: 2025-06-01
tags: [强化学习, 经验回放, Python, 可转债, 训练优化]
related: [qiang-hua-xue-xi-zhuan-zhai-ze-shi-mo-xing, python-bian-cheng-yu-yan, zhong-jin-gu-shou]
sources: ["[202506011421]中金转债零与一之间Agent眼中的市场.md"]
---
# 全局经验回放池（GlobalReplayBuffer）

跨个券共享的强化学习训练缓冲池，由[[zhong-jin-gu-shou|中金固收]]在《零与一之间——Agent眼中的市场》（2025年）中提出。其核心目的是解决RL模型"过于重视最近训练结果"的偏差，提升模型泛化能力。

## 设计动机

强化学习的一个技术难点在于：模型倾向于过度拟合最近几轮训练的经验，导致：

- 样本内表现不佳
- 样本外（未见过数据）泛化能力严重不足
- 个券数据量级是整体市场的数百倍，问题更加突出

## 技术实现

全局经验回放池采用固定容量的循环缓冲区设计：

- **数据结构**：并行的NumPy数组存储状态（states）、动作（actions）、奖励（rewards）和下一状态（next_states）
- **循环写入**：当写入位置超过容量时自动回到起始位置，覆盖最早的数据
- **随机采样**：训练时从缓冲池中随机抽取批次数据，打破时间相关性
- **跨券共享**：所有个券的训练经验统一存入同一缓冲池，实现知识共享

## 计算资源需求

- 静态数据约占7GB内存
- 缓冲池与训练张量各占类似尺寸
- 总计约21GB内存（或内存+显存）

## 代码实现

文中给出了完整的[[python-bian-cheng-yu-yan|Python]]代码，使用NumPy实现高效的数组操作，类名为`GlobalReplayBuffer`，包含`add`（添加经验）和`sample`（随机采样）两个核心方法。

## 与其他RL技术的关联

全局经验回放池是经典DQN（Deep Q-Network）算法中经验回放机制的扩展应用。标准经验回放池通常针对单一任务，而GlobalReplayBuffer面向多个相关任务（多个转债个券），通过共享缓冲池实现更稳健的训练。