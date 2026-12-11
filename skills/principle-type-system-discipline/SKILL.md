---
name: principle-type-system-discipline
description: "设计类型、评审函数签名，或在任何静态类型语言里写代码时使用。让非法状态不可表达、给语义原始值加品牌、在边界处解析外部数据、穷尽分支、从权威 schema 派生。"
disable-model-invocation: true
---

# 类型系统的纪律（Type System Discipline）

让编译器拒绝不可能的状态、错配的同类型原语、以及没处理的分支。

- **给语义原语加品牌。** 两个参数同是 `string` 或 `number` 但含义不同，就各给一个类型。在创建处校验一次。
- **外部数据在解析之前是无类型的。** JSON、RPC 载荷、命令行参数、配置、环境变量、数据库行，都在边界处经一个解析函数返回类型化模型。
- **从权威 schema 派生类型。** 某个 schema 文件拥有这个形状时，从它派生类型，不要手搓一份平行的。

TypeScript 的具体写法见 **typescript-best-practices**。
