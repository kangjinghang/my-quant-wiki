---
type: concept
title: Transformer架构
created: 2022-12-18
updated: 2026-05-23
tags:
  - NLP
  - 深度学习
  - Transformer
  - Self-Attention
  - 神经网络
  - 自注意力
  - 量化投资
  - 自然语言处理
  - 神经网络架构
related:
  - yu-xun-lian-yu-yan-mo-xing
  - bert-mo-xing
  - openai
  - google-ai
  - zi-zhu-yi-li-ji-zhi
  - liang-jie-shen-du-xue-xi-xuan-gu
  - guang-fa-jin-rong-gong-cheng-yan-jiu
  - da-yu-yan-mo-xing
  - zhu-yi-li-ji-zhi
  - bert
  - chatgpt-gpt-xi-lie
sources: ["[202212181100", "[202306011130", "[202311161714]"]
---

# Transformer架构

Vaswani等人于2017年在论文《Attention is All You Need》中提出的完全基于[[zi-zhu-yi-li-ji-zhi|自注意力机制]]的并行化深度学习架构，摒弃RNN/CNN的循环结构，支持高度并行化计算，是现代NLP和[[da-yu-yan-mo-xing|大语言模型]]的基石。GPT/BERT/XLNet及ChatGPT等大语言模型均基于其构建。

## 核心组件

### Self-Attention（自注意力机制）

Query/Key/Value均来自输入词向量的[[zhu-yi-li-ji-zhi|注意力机制]]，将输入序列中的每个元素同时视为查询（query）、键（key）和值（value），通过计算Query向量与Key向量的相关性来对Value矩阵进行加权平均，从而捕捉序列内部各位置之间的依赖关系。

**核心优势：**
- 每个位置的注意力计算相互独立，可充分利用GPU/TPU并行计算能力
- 有效捕捉序列内部长距离依赖关系

**与Soft Attention的区别：** Soft Attention中Key=Value，Query来自Decoder隐藏层；Self-Attention中Q/K/V均来自输入。

### 缩放点积注意力（Scaled Dot-Product Attention）

Self-Attention的具体评分函数，将query与key的点积除以 $\sqrt{d_k}$ 后经softmax归一化，再与value加权求和。使用点积可实现更高的计算效率。

**计算步骤：**
1. 将输入词向量分别乘以 $W_Q$、$W_K$、$W_V$ 矩阵，得到Query、Key、Value
2. 计算Attention得分：$\text{Score} = QK^T / \sqrt{d_k}$
3. Softmax归一化得到注意力权重
4. 输出 = 权重 × V

### Multi-Head Attention（多头注意力）

将Q/K/V分别线性投影 $h$ 次到不同子空间，送入多个并行注意力头，各子空间独立计算Self-Attention后拼接，经线性投影产生最终结果。增强模型从不同表示子空间提取信息的能力，使模型能同时捕捉不同范围和类型的依赖关系，进一步提高模型训练效率和表征能力。

### 位置编码（Positional Encoding）

由于Transformer不含RNN的序列结构，自注意力机制本身并行处理整个序列、不具备时序信息，需额外注入位置信息。原始Transformer使用正弦和余弦函数编码输入序列中各元素的位置信息，与词嵌入相加后作为输入。位置编码既表示绝对位置信息，也表示相对位置信息。

### 残差连接与层归一化（Residual Connection & Layer Normalization）

借鉴ResNet的残差连接，将输入直接与输出相加，缓解深层网络的梯度消失问题，使Transformer可以构建更深层的网络结构。每个子层输出均为 $\text{LayerNorm}(x + \text{Sublayer}(x))$。

### 基于位置的前馈神经网络（Position-wise Feed-Forward Network）

每个block包含的全连接网络，对每个位置的元素分别应用相同变换（但层间参数不同），捕获不同位置的局部特征。

## 整体架构

Transformer采用编码器-解码器架构，由编码器和解码器两部分组成。

### Encoder（编码器）模块

将序列中各位置之间的关系信息进行编码并输出，由多头自注意力和前馈网络的block堆叠而成。

**数据流：** 输入 → Multi-Head Attention → 残差连接 + LayerNorm → 全连接层(ReLU) → 残差连接 + LayerNorm → 输出

### Decoder（解码器）模块

使用编码器输出的序列信息，逐个预测输出结果。在编码器基础上增加编码器-解码器注意力层，并采用掩蔽自注意力保持自回归属性。

**数据流：** 输入 → Masked Multi-Head Attention → 残差连接 + LayerNorm → Encoder-Decoder Multi-Head Attention（Q来自上层，K/V来自Encoder）→ 残差连接 + LayerNorm → 全连接层 → 输出

### 关键训练机制

- **Masked机制：** 下三角掩码矩阵确保预测第 $t+1$ 个词时仅能看到前 $t$ 个词，防止信息泄露。
- **Teacher-Forcing训练：** 训练时使用Ground Truth而非模型自身输出作为Decoder输入，提高收敛速度。

## 与RNN/LSTM的对比

相较于RNN、LSTM等传统时序神经网络，Transformer具备以下优势：

| 特性 | RNN/LSTM | Transformer |
|------|----------|-------------|
| 并行性 | 低（序列依赖） | 高（完全并行） |
| 长程依赖 | 梯度消失/爆炸 | 自注意力机制可直接建模序列中任意距离的依赖关系 |
| 训练速度 | 慢 | 快 |
| 特征提取 | LSTM能力有限 | 更强 |
| 变长输入 | 受限 | 天然支持不同长度的输入数据 |
| 预训练范式 | 不适用 | 可通过预训练-微调范式在大量数据上学习通用表征后迁移至特定任务 |

## 历史影响

### 对NLP的影响

Transformer是第三阶段所有核心模型的共同基础，标志着自然语言处理领域的革命性突破：

- **GPT：** 使用Transformer Decoder（Masked Multi-Head Attention），单向表征
- **BERT：** 使用Transformer Encoder，深度双向表征
- **XLNet：** 使用Transformer-XL（循环机制+相对位置编码），双向自回归

直接催生了GPT（基于解码器）和[[bert|BERT]]（基于编码器）两大预训练模型路线。

### 跨领域扩展

Transformer架构已扩展到计算机视觉（ViT）、视频处理（TimeSformer）等领域，成为深度学习领域的通用架构。

## 在量化投资中的应用

[[guang-fa-jin-rong-gong-cheng-yan-jiu|广发金融工程研究]]团队于2023年首次将Transformer架构系统性地应用于A股[[liang-jie-shen-du-xue-xi-xuan-gu|量价深度学习选股]]策略。以个股日涨跌幅和换手率作为时序输入，利用Transformer的长序列记忆能力捕捉价量时序中的隐含模式，输出股票未来涨跌概率。

## 与传统量化方法的方法论张力

维基中已收录的量化选股方法——如[[hua-chuang-jin-gong|华创金工]]的[[dao-bei-zi-xing-tai|形态识别量化参数]]、[[kai-yuan-zheng-quan-jin-gong-tuan-dui|开源金工]]的[[cong-ming-qian-yin-zi|聪明钱因子]]和[[apm-yin-zi-mo-xing|APM因子模型]]——均属于**可解释的线性/规则化因子体系**。Transformer作为典型的**非线性黑盒模型**，代表了量化研究从"逻辑驱动"向"数据驱动"的范式转变。