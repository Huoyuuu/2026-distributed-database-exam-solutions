# 分布式数据库系统往年试题参考解析

分布式数据库课程往年期末试题的参考解析，题目选自 2004–2023 年的试卷。LaTeX 源码和编译好的 PDF 都在仓库里，下载 `分布式数据库_往年试题参考解析.pdf`，共 29 页，A4 黑白排版，方便打印。

欢迎提交 PR 补充或修正。
![正文示例：2023 年第一题（分片与查询优化）的参考答卷](images/preview.png)

## 内容

按知识点分为七部分。每部分先讲做法，再放真题原题和参考答卷。小节标题旁标着对应的课件页码。

1. 分片设计、分配设计与查询优化（2019、2020、2023 年第一题）
2. 代价计算：I/O 代价、执行场地、半连接
3. 分布式事务：子事务、进程模型、2PC 与故障处理
4. 并发控制：冲突、局部与全局可串行化、2PL
5. 故障恢复：日志、检查点、undo 与 redo
6. 数据复制与一致性协议：主从同步、Paxos、反熵、NWR
7. 概念题

PDF 开头有一张按题型查找的索引表和记号说明。

## 编译

需要 XeLaTeX 和这几种字体：Noto Serif CJK SC、Noto Sans CJK SC、DejaVu Sans Mono、Latin Modern Roman。装好后运行：

```bash
./compile.sh
```

脚本会连续编译两遍，第二遍补上页码引用。用 Overleaf 的话，把编译器改成 XeLaTeX。

## [2026 年课程打印资料](https://github.com/Huoyuuu/2026-llm-exam-solutions/blob/main/COURSES.md)

| 课程仓库 | 内容 | PDF 下载 |
| --- | --- | --- |
| [大模型技术深度解析](https://github.com/Huoyuuu/2026-llm-exam-solutions) | 八讲原理、推导、课堂作业与参考答案 | [讲义 · 35 页](https://github.com/Huoyuuu/2026-llm-exam-solutions/blob/main/大模型技术深度解析-开卷参考讲义.pdf?raw=true) · [速查表 · 2 页](https://github.com/Huoyuuu/2026-llm-exam-solutions/blob/main/大模型技术深度解析-全册速查表.pdf?raw=true) |
| [高性能计算机体系结构](https://github.com/Huoyuuu/2026-computer-architecture-exam-solutions) | 14 套试卷，含流水线、分支预测与 Cache 一致性 | [开卷黑白版 · 77 页](https://github.com/Huoyuuu/2026-computer-architecture-exam-solutions/blob/main/解析版/高性能计算机体系结构_历年真题详解_开卷黑白版.pdf?raw=true) |
| [分布式数据库系统](https://github.com/Huoyuuu/2026-distributed-database-exam-solutions) | 分片、查询优化、事务与恢复 | [参考解析 · 29 页](https://github.com/Huoyuuu/2026-distributed-database-exam-solutions/blob/master/分布式数据库_往年试题参考解析.pdf?raw=true) |
| [最优化方法](https://github.com/Huoyuuu/2026-optimization-exam-solutions) | 2009–2025 年期末题与预测题 | [分专题 · 51 页](https://github.com/Huoyuuu/2026-optimization-exam-solutions/blob/main/打印版/最优化方法_往年试题_参考解析_打印版.pdf?raw=true) · [按年份 · 39 页](https://github.com/Huoyuuu/2026-optimization-exam-solutions/blob/main/打印版/最优化方法_往年试题_按年解答_打印版.pdf?raw=true) |
