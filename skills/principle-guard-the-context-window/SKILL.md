---
name: principle-guard-the-context-window
description: "上下文快满时使用：大输出、长文件、重复读取、扇出规划。把批量工作交给子代理，主线程只留摘要，不留原始载荷。"
disable-model-invocation: true
---

# 守住上下文窗口（Guard the Context Window）

**为什么：** 上下文溢出会降低推理质量、制造压缩残影、让进度停下。

**做法：**

- **给阶段定规模、给范围设上限。** 限制每个阶段的文件数，设定轮次预算，把机制本身的开销算进去。
