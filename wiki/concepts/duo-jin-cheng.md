---
type: concept
title: 多进程
created: 2024-04-16
updated: 2024-04-16
tags: [CPU并行, 并行计算, 操作系统]
related: [bing-xing-ji-suan, duo-xian-cheng, pandarallel, python-bian-cheng-yu-yan, jin-cheng-shu-san-jie-duan-xiao-ying]
sources: ["[202404161705]专题报告并行计算在金融上的应用.md"]
---
# 多进程

**多进程**（Multiprocessing）是操作系统层面的[[bing-xing-ji-suan|并行计算]]方式，通过创建多个独立进程实现并行执行。每个进程拥有独立的内存空间和代码空间，是系统分配资源的基本单位。

## 核心特点

- **进程独立性**：每个子进程在内存中开辟独立计算空间，子进程崩溃不影响主进程稳定性
- **绕过GIL**：对于CPython中存在全局解释器锁（GIL）的编程语言，多进程是实现真正并行的唯一途径
- **高内存占用**：每个进程都需要独立的内存空间，资源消耗较大
- **编程简单**：相比多线程，多进程的编程和调试更加直观

## 适用场景

- 计算密集型任务（CPU-bound）
- 对资源管理和保护要求高的任务
- 不限制开销和效率的并行需求

## Python实现工具

- **Multiprocessing**：Python标准库，通过子进程绕过GIL，支持队列、管道、共享内存等进程间通信方式
- **[[pandarallel|Pandarallel]]**：Pandas API的多进程加速封装
- **Joblib**：另一常用的Python多进程加速库

## 效率规律

多进程加速效率遵循[[jin-cheng-shu-san-jie-duan-xiao-ying|进程数三阶段效应]]：进程数较少时计算机资源充裕，效率快速提升；进程数接近CPU核心数时效率提升停滞；进程数继续增加后，线程资源互相竞争导致效率逐渐下降。用户应根据CPU核心数选择合适的多进程数量。