---
type: entity
title: 火山引擎
created: 2025-08-13
updated: 2025-08-13
tags: [云服务, API平台, 字节跳动]
related: [deepseek-da-mo-xing, hua-an-jin-gong]
sources: ["[202508131549]华安金工让情绪有结构大模型如何挖掘研报新价值量化研究系列报告之二十三.md"]
---
# 火山引擎

字节跳动旗下云服务平台，提供[[deepseek-da-mo-xing|DeepSeek大模型]]的API调用服务。

## 在本研究中的应用

[[hua-an-jin-gong|华安金工]]在对比多家API服务（包括官方API）后，最终选择火山引擎提供的DeepSeek API，主要基于：

1. **稳定性**：在长时间批量调用场景下表现稳定
2. **响应速度**：优于其他API提供商
3. **收费**：与各家API基本一致

通过OpenAI兼容接口格式调用火山引擎API，实现DeepSeek-R1-671B和DeepSeek-V3-671B的云端调用。
