---
name: principle-separate-before-serializing-shared-state
description: "并发参与者可能写同一个文件、分支、键或状态对象时使用。先消除共享；只有「只有一个写入者」确实是真实不变量时，才在结构上串行化。"
disable-model-invocation: true
---

# 先拆分共享，再谈串行（Separate Before Serializing Shared State）

并发参与者可能写同一个文件、分支、键或对象时，先问清楚：它们真的需要一个共享对象，还是各自发布互相独立的事实。默认给每个参与者自己的文件、键、分支或状态目录，只在读的地方合并。两个工作者各写自己的字段进同一个 `state.json`，仍然是共享改写。

只有当「一个共享写入目标」确实是真实不变量时，才在结构上串行访问（锁文件、单一写入者、顺序阶段、比较并交换）。文字指示不是并发控制，而「我们需要加锁」是一句先要去核实的坏味道。
