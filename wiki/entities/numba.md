---
type: entity
title: Numba
created: 2024-04-16
updated: 2024-04-16
tags: [GPU, JIT编译, Python库, 并行计算]
related: [cuda, gpu-bing-xing-ji-suan, python-bian-cheng-yu-yan, bing-xing-ji-suan]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# Numba

**Numba**是一个适用于[[python-bian-cheng-yu-yan|Python]]代码的开源即时（JIT）编译器，可将Python字节代码通过LLVM编译器转换为高效机器代码，支持在CPU和GPU上加速数值计算函数。

## 工作原理

Numba的编译流程：
1. 通过`@jit`装饰器修饰Python函数
2. 将Python函数转换为二进制代码
3. 进入LLVM虚拟机编码优化
4. 生成最终机器语言执行

## 核心特点

- **极简使用**：只需在Python函数上添加`@jit`装饰器即可自动优化
- **GPU自动回退**：若GPU加速报错，自动回退到CPU运算
- **无需新语法**：不需要替换Python解释器或安装C/C++编译器
- **使用LLVM替代CPython编译器**，从根本上提升执行速度

## 局限性

- 仅支持Python原生函数和NumPy函数
- 对Python的类（class）和其他第三方库支持有限
- GPU计算仍受数据传输开销约束（数据量少时CPU更快）
- GPU计算对Thread数量设置和核函数写法有较高优化要求

## 在量化金融中的定位

华创金工报告将Numba定位为"首选GPU加速方案"，建议投资者优先使用Numba装饰器进行加速，而非手写[[cuda|CUDA]]核函数。对于无特殊定制化需求的场景，Numba在易用性和性能之间取得了最佳平衡。