---
name: typescript-best-practices
description: "TypeScript 最佳实践。读或写任何 .ts / .tsx 文件时使用。"
---

# TypeScript 最佳实践

先应用 **type-system-discipline** 原则。

| 规则 | 要点 |
|------|---------|
| 可辨识联合 | 用 `kind` 字面量判别式建模各个变体，让不可能的状态无法表达。不要可选字段大杂袋。 |
| 品牌类型 | 给原始值加 `& { readonly __brand: "X" }` 品牌，免得互相混用。在创建处校验一次。品牌只能来自一个真正做验证的类型守卫（`input is AgentId`），绝不来自 `as`。 |
| 构造式建模 | 把形状建成非法值根本无法构造。非空用 `[T, ...T[]]`，偶数长度用 `[T, T][]`，区间用 `start` 加 `duration`。不是运行时护栏，也不是指望有 refinement 类型。 |
| 最简单的全函数类型 | 只要对它的所有操作都是全函数，就保持 `T[]`。只在松类型逼出 `!`、断言或「绝不该发生」的抛错时，才升级成 `NonEmpty<T>`。 |
| `unknown` 优于 `any` | 外部数据是 `unknown`。 |
| 先 schema 再守卫 | 手写逐属性类型守卫之前，先用仓库里的运行时 schema 库并从 schema 推导类型（例如 `z.infer`）。 |
| 不用 `as` 断言 | 每个 `as` 都是一次等待发生的运行时崩溃。只在校验之后才断言。 |
| 收窄的顺序 | 判别式 switch > `in` 运算符 > `typeof`/`instanceof` > 自定义类型守卫 > `as`。 |
| 类型守卫 | 必须真的核它声称的东西。说谎的守卫比 `as` 更糟，因为 bug 躲在一个自称安全的名字后面。命名用 `isX` 或 `hasX`。 |
| 穷尽性 | 在 default 分支里内联 `const _exhaustive: never = x;`，新增变体时编译器就会报错。 |
| `satisfies` 优于 `as` | 校验值但不把字面量类型放宽。 |
| 边界校验 | 数据流入处解析成有名字的领域类型。`Record<string, unknown>`（无论怎么写）只允许存在于解析之前。边界之内信任类型，见 **boundary-discipline**。 |
| 从 schema 派生类型 | 在声明新 interface 之前，先想 `Pick`/`Omit`/`Parameters`/`ReturnType`/`Awaited`/`typeof`。 |
| 对象参数 | 传对象而非位置参数，让参数顺序自解释。热路径（逐帧渲染、分词器、解析器）例外。 |
| 真测试 | 能真跑的东西不要 mock。优先用框架的真实测试原语，配泄漏与 disposable 检查；UI 在跑起来的构建里验。只 mock 本地跑不了的东西。 |
| 结构化遥测 | 优先用结构化日志器，带够让人凭一个 id 就能调试的上下文。交付代码里不留 `console.log`。 |

示例见 `references/patterns.md`。
