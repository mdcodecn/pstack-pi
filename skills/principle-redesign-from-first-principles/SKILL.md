---
name: principle-redesign-from-first-principles
description: "把新需求并进一个已有设计时使用。"
disable-model-invocation: true
---

# 从第一性原理重新设计（Redesign From First Principles）

并入一次改动时，不要把它外挂到现有设计上。当成这个需求从一开始就是基础假设一样重新设计。

- 读完所有受影响的文件，理解现有设计
- 问：「如果今天从零开始、且一开始就带着这个需求，我们会建成什么样？」
- 把改动贯穿到每一处引用：类型、文档、示例、理由段落
- 先想清楚整个重设计，再分步交付它

这是在把改动并入现有设计时保住选择余地的方法。
