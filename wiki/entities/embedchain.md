---
type: entity
title: Embedchain
created: 2024-05-08
updated: 2024-05-08
tags: [开源框架, RAG, AI工具]
related: [jian-suo-zeng-qiang-sheng-cheng, gpt-ru-hai]
sources: ["[202405081528]华泰金工GPT如海RAG与代码复现.md"]
---
# Embedchain

## 概述

用于实现[[jian-suo-zeng-qiang-sheng-cheng|RAG]]架构的轻量级开源框架，专注于快速搭建基于RAG的大模型问答系统。[[gpt-ru-hai|GPT如海]]系统的RAG模块基于此框架构建。

## 功能特性

- 集成数据加载、嵌入向量创建、向量数据库存储和相似度检索
- 支持多种非结构化数据：文本、PDF、网页、图像、视频等
- 无缝衔接主流大模型：OpenAI GPT系列、Meta Llama系列、Anthropic Claude系列
- 支持通过Streamlit和Gradio等框架进行部署

## 在"GPT如海"中的应用

作为RAG架构的实现层，负责将量化研究报告切分为文本块、创建向量索引、执行相似度检索，为大模型代码生成提供外部知识支持。