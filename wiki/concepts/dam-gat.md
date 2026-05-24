---
type: concept
title: "DAM-GAT：属性敏感的动态图注意力网络"
created: 2024-03-22
updated: 2024-03-22
tags: [深度学习, 图神经网络, 量化模型, 华安证券]
related: [dong-liang-yi-chu-xiao-ying, tu-shen-jing-wang-luo, shu-xing-min-gan-de-men-kong-ji-zhi, dong-tai-guan-lian-wang-luo, te-zheng-rong-he, pred5d-yin-zi]
sources: ["[202403221532]华安金工探索股价动态关联捕捉属性敏感的动量溢出量化研究系列报告之十六.md"]
---
# DAM-GAT：属性敏感的动态图注意力网络

## 定义

DAM-GAT（Dynamic Attribute-Mattered Graph Attention Network）是[[hua-an-jin-gong|华安证券金工团队]]提出的深度学习模型，旨在处理股票间属性敏感的[[dong-liang-yi-chu-xiao-ying|动量溢出效应]]，并通过主动学习建立公司间的[[dong-tai-guan-lian-wang-luo|动态关联网络]]。

## 模型架构

DAM-GAT由三大模块组成：

### 1. [[te-zheng-rong-he|特征融合]]模块
- 对不同类型输入特征（高频量价6维 + 传统因子7维）分别进行一维卷积（特征提取）
- 通过张量融合计算特征间的非线性交互作用（特征交互）
- 结合线性与非线性变换输出生成的"交互特征"
- 与原始特征拼接后作为后续模块输入

### 2. 序列嵌入模块
- 采用单层GRU（门控循环单元）处理时序依赖
- 预测未来5日收益时，输入过去30天的融合特征
- 相比LSTM参数更少、更易训练

### 3. 属性溢出图模块
- **[[shu-xing-min-gan-de-men-kong-ji-zhi|门控机制]]：** 通过tanh激活的单层前馈网络，为中心公司和邻居公司的属性组合生成门控值（取值[-1,1]），正负表示溢出方向，绝对值表示溢出程度
- **[[dong-tai-guan-lian-wang-luo|动态关系推断]]：** 采用无掩码注意力机制（LeakyReLU激活 + softmax归一化），自动学习任意两个公司间的连接强度（连续值[0,1]）
- **多头设置：** 6个独立注意力头，结果拼接

## 核心创新点

1. **属性敏感：** 传统GNN（GCN/GAT）只关注"邻居"层面，DAM-GAT深入到"邻居的每个属性"，为不同邻居的不同属性分配不同权重
2. **动态关系：** 不依赖预定义的静态关系矩阵，通过无掩码注意力从实时特征推断公司间潜在关系

## 训练配置

- **训练方式：** 季频滚动训练，训练集2年/验证集1季度/测试集1季度
- **硬件：** NVIDIA RTX 4090
- **优化器：** Adam，学习率1e-4~5e-4
- **防止过拟合：** L2正则化 + Dropout(0.2) + 早停机制
- **损失函数：** IC（回归任务）
- **单次训练耗时：** 约3-10小时（取决于股票数量和隐藏维度）
- **16个模型周期累计训练时间：** 至少3.3天

## 实证表现

详见[[pred5d-yin-zi|pred5d因子]]页面的完整回测结果。