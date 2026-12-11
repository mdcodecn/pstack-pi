---
name: principle-laziness-protocol
description: "重构、衡量 diff 大小，或者想加抽象、加层、加信号透传时使用。偏向删除，偏向能解决这个问题的最小改动。"
disable-model-invocation: true
---

# 懒的规矩（Laziness Protocol）

- **把决定收拢到一处。** 不要在几个地方重复同一个选择。把它放到单一事实源后面，把结果作为一个简单标记传下去。
- **让 diff 最小。** 做能解决问题的最小改动。行数少胜过「优雅」的样板代码。
