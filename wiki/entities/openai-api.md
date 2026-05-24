---
type: entity
title: OpenAI API
created: 2025-11-02
updated: 2025-11-02
tags: [API, 大语言模型, 编程接口]
related: [ai-jiao-yi-mo-ni, ti-shi-ci-gong-cheng, deepseek, python-bian-cheng-yu-yan]
sources: ["[202511021436]中金转债如何实现AI交易模拟.md"]
---
# OpenAI API

## 概述

OpenAI API是大语言模型调用的标准化编程接口，支持通过HTTP请求将文本提示词发送给大模型并获取响应。在金融量化领域，该接口被用于构建[[ai-jiao-yi-mo-ni|AI交易代理]]系统。

## 在AI交易模拟中的应用

[[zhong-jin-gu-shou|中金固收]]的`EnhancedAITrader`类中，通过以下方式使用OpenAI API：

1. **初始化客户端**：配置`api_key`和`base_url`（兼容[[deepseek|DeepSeek]]等第三方模型）
2. **调用接口**：使用`chat.completions.create`方法，传入系统提示词和用户提示词
3. **参数设置**：`temperature=0`（确定性输出）、`max_tokens=1000`、`response_format={'type':'json_object'}`（强制JSON格式输出）
4. **返回解析**：从响应中提取JSON决策数据，解析为交易指令列表

## 代码架构

```python
self.client = OpenAI(
    api_key=config.api_key,
    base_url=config.api_base_url
)
response = self.client.chat.completions.create(
    model=self.config.model,
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": prompt}
    ],
    temperature=0,
    response_format={'type':'json_object'}
)
```

## 技术特点

- 兼容多种大模型（OpenAI GPT系列、[[deepseek|DeepSeek]]等）
- 支持[[ti-shi-ci-gong-cheng|提示词工程]]的系统/用户消息分离
- JSON格式约束输出便于程序化解析
- Token消耗与上下文长度正相关，大规模回测需注意成本控制