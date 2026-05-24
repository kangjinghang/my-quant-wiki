---
type: concept
title: 可转债策略回测框架
created: 2019-05-19
updated: 2026-05-22
tags: ["可转债", "策略回测", "量化框架", "Python", "回测框架", "量化策略"]
related: [ke-zhuan-zhai, ke-zhuan-zhai-ding-jia-mo-xing, han-shu-shi-bian-cheng-jie-kou, zi-ding-yi-zhi-shu-bian-zhi, xian-jin-shou-yi-lv, zhong-jin-gu-shou, easy-ball-ce-lve-shuang-pai-ming-fa, ce-lve-he-cheng, shu-hui-chu-li-ji-zhi]
sources: ["[201905191753]中金固收可转债简易的转债策略测试框架以及python实现方法201905.md", "[202208141421]中金转债量化策略框架20与Python实现.md"]
---
# 可转债策略回测框架

## 定义

可转债策略回测框架是[[zhong-jin-gu-shou|中金固收]]团队开发的模块化Python回测代码结构，用于验证[[ke-zhuan-zhai|可转债]]交易策略的有效性。框架以`frameStrategy`为核心函数，接受择券函数为参数，默认等权、月频换仓。整体包含初始化、循环调仓和净值计算三个主要模块。

## 版本演进

### 1.0版本（2019年5月）

- 核心架构：初始化、循环调仓、净值计算三大模块
- 设计哲学：[[han-shu-shi-bian-cheng-jie-kou|函数式编程接口]]，将选券和加权逻辑作为函数参数传入
- 功能：自定义指数编制、现金收益率设置
- 文献：《简易的转债策略测试框架》

### 2.0版本（2022年8月）

- 新增**[[ce-lve-he-cheng|策略合成]]（synthesis类）**：支持顺序过滤和取交集两种模式，将转债因子策略与正股因子策略程序化组合
- 新增**[[shu-hui-chu-li-ji-zhi|赎回处理]]（_checkCall函数）**：每日检查赎回公告，自动剔除已公告赎回品种并再平衡仓位
- 核心函数`frameStrategy`新增赎回处理与策略合成能力
- 文献：《转债量化策略框架2.0与Python实现》

## 核心流程

```
初始化 → 进入循环 { 计算净值 → 判断调仓日 → 选券 → 分配权重 } → 返回结果
```

### 核心函数接口

```python
cb.frameStrategy(data, selMethod=easyBall, roundMethod=42)
```

- `data`：数据库变量
- `selMethod`：择券函数（如easyBall）
- `roundMethod`：换仓频率（交易日数），默认为月频

### 模块分解

| 模块函数 | 职责 | 可定制性 |
|----------|------|----------|
| `getStartLoc` | 定位起始日期在数据库中的索引位置 | 低 |
| `defineCodes` | 定义转债代码范围（含/不含EB、特殊品种） | 支持[[han-shu-shi-bian-cheng-jie-kou|自定义函数]] |
| `selectCodes` | 核心择券逻辑 + 流动性过滤 | 高，通过`selMethod`参数传入 |
| `getWeight` | 权重分配策略 | 高，通过`weightMethod`参数传入 |
| `checkBook` | 每日账簿处理与净值计算 | 低 |
| `roundOfAdjust` | 调仓周期控制（每日/固定间隔） | 中 |

### 择券函数标准接口

```python
def 择券函数(data, allCodes, date, codes, dfAsset):
    # data: 数据库变量（常用）
    # date: 假设的日期（常用）
    # codes: 当日可用的转债代码（常用）
    # allCodes: 全部历史转债代码（不常用）
    # dfAsset: 账户情况（不常用）
    return 选出的转债代码列表
```

## 关键设计要素

### 流动性过滤

选券时必须满足两项基本门槛：
- 前5个交易日最小成交额 > 10万元
- 存量不低于3000万元

这是转债回测区别于股票回测的关键所在——转债市场流动性远低于股票市场，不设流动性门槛将导致回测结果严重失真。

### 权重分配方案

框架预设三种权重方法：
1. **等权（`average`）** — 每只个券权重相同
2. **发行额加权（`fakeEv`）** — 模拟中证转债指数编制方法
3. **市值加权（`Ev`）** — 按实际存量×市价加权

### 现金管理

采用固定[[xian-jin-shou-yi-lv|现金收益率]]（默认年化3%）对闲置现金计息，仓位不满或超仓时分别计算现金成本与收益。

## 策略实例

- **低价策略：** 买入价格低于均价的品种
- **低溢价率策略：** 买入溢价率低于均值的品种
- **自定义指数编制：** 如"低价品种等权指数"

## 关联工具

- [[zheng-gu-yin-zi-ying-she|st.factor函数]]：正股因子映射的辅助函数
- [[wan-de|万得（Wind）]]：数据来源，通过w.wss接口调用

## 与可转债定价模型的关系

本框架专注于交易策略的**历史回测验证**，而[[ke-zhuan-zhai-ding-jia-mo-xing|可转债定价模型]]（蒙特卡洛模拟、下修概率等）专注于**理论定价**。两者共同覆盖了可转债量化研究的"定价"与"交易"两大核心环节。

## 局限性

- 未纳入滑点、交易手续费等实际交易摩擦
- 现金收益率固定为3%，未考虑实际资金成本波动
- 数据库对象`obj`的具体结构未完全公开
- 净值计算基于成本价和权重，简化处理了分红等复杂事件