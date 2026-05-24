---
type: entity
title: 华泰固收（华泰证券固定收益研究团队）
created: 2025-05-14
updated: 2025-05-14
tags: [券商研究团队, 固定收益, 华泰证券, 量化研究]
related: [zhang-ji-qiang, ke-zhuan-zhai, ti-shi-ci-gong-cheng-prompt-engineering, duo-agent-xie-tong-xi-tong]
sources: ["[202505140721]华泰固收债市研究智能体Prompt与多Agent协同固收量化系列报告.md"]
---
# 华泰固收（华泰证券固定收益研究团队）

## 基本信息

华泰固收是华泰证券旗下固定收益研究团队，由首席研究员[[zhang-ji-qiang|张继强]]领衔，核心成员包括殷超、方翔宇、文晨昕、王晓宇等。团队覆盖利率债、信用债、[[ke-zhuan-zhai|可转债]]等固定收益全品类研究。

## 研究方向

华泰固收的研究特色在于将传统固收研究与前沿技术深度融合：

1. **AI赋能投研**：2025年发布"债市研究智能体"系列报告，系统提出[[ti-shi-ci-gong-cheng-prompt-engineering|提示词工程]]、[[duo-agent-xie-tong-xi-tong|多Agent协同]]、[[jian-suo-zeng-qiang-sheng-cheng-rag|RAG知识库]]三大技术路径在固收研究中的应用框架
2. **固收量化研究**：发布"固收量化系列报告"，探索量化技术在固定收益领域的应用
3. **转债研究**：关注转债正股基本面、转债策略量化等方向

## 核心贡献

- 提出固收研究专用的Prompt设计6条细节（角色、目标、可解释性、历史比较、输出格式、反馈限定）
- 设计了包含12个Agent的完整多智能体协同系统，含总控、研究、逻辑校验、风格润色、质量控制等模块
- 提供了城投平台与产业公司两套差异化的[[xin-yong-zi-zhi-fen-xi|信用资质分析]]Prompt框架
- 推荐使用[[lightrag|lightRAG]]等轻量化RAG框架降低部署门槛

## 与其他团队的关系

华泰固收与维基中已收录的[[zhong-jin-gu-shou|中金固收]]、[[dong-bei-gu-shou|东北固收]]、[[hua-chuang-jin-gong|华创金工]]等团队在可转债研究领域形成互补：中金固收侧重回测框架与Python工具，东北固收侧重定价模型，华创金工侧重技术形态与因子选股，华泰固收则开创性地将AI Agent技术引入固收研究流程。