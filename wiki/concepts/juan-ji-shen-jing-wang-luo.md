---
type: concept
title: 卷积神经网络（CNN）
created: 2025-01-15
updated: 2025-01-15
tags: [深度学习, CNN, 图像识别, 神经网络]
related: [duo-mo-tai-duo-chi-du-gu-jie-yu-ce-mo-xing, ai-kan-tu-mo-xing, duo-mo-tai-xue-xi]
sources: ["[202501151002]广发金工股价预测之多模态多尺度.md"]
---
# 卷积神经网络（CNN）

## 定义

卷积神经网络（Convolutional Neural Network, CNN）是计算机视觉领域的基础深度学习模型，通过卷积层提取局部特征、池化层降维去冗余，实现对图像的结构化识别。在量化投资领域，CNN被用于处理价量数据生成的标准化图表，自动识别价格走势形态。

## 核心组件

- **卷积层（Convolution Layer）：** 通过卷积核与输入数据进行乘积累加运算，提取局部结构特征。深层网络通过不断扩大感受野实现全局特征提取。
- **池化层（Pooling Layer）：** 具有平移不变性、旋转不变性和尺度不变性，通过最大值池化或平均池化实现降维和鲁棒性提升。
- **填充（Padding）：** 在输入数据周围补零以保持输入输出维度一致，避免深层网络中维度过度缩减。
- **步幅（Stride）：** 控制卷积运算的间隔，影响输出特征图大小。

## 发展历史

- 1979-1980年：福岛邦彦提出neocognitron模型，被视为CNN开创性工作
- 1987年：Waibel提出TDNN，首个较完备的CNN
- 1989/1998年：Yann LeCun构建LeNet/LeNet-5，首次使用"卷积"一词
- 2012年起：AlexNet、ZFNet、VGGNet、GoogLeNet、ResNet等在ImageNet竞赛中相继取胜

## 在股价预测中的应用

在广发金工[[duo-mo-tai-duo-chi-du-gu-jie-yu-ce-mo-xing|多模态多尺度股价预测模型]]中，CNN用于处理两类图表输入：
1. **日度量价图表：** 识别短期走势形态
2. **周度量价图表：** 识别长周期趋势形态

CNN能够有效识别图表中价格和交易量的走势形态，这与传统人工定义的[[xing-tai-shi-bie-liang-hua-can-shu|形态识别量化参数]]（如[[dao-bei-zi-xing-tai|倒杯子形态]]、[[shuang-di-xing-tai|双底形态]]）形成了方法论上的升级——由人工规则定义转向自动学习。