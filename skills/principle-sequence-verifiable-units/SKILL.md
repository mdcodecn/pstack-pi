---
name: principle-sequence-verifiable-units
description: "多步工作（清扫、迁移、一批同类编辑）以及怎么叠 commit 和 PR 时使用。把工作拆成每步都以可验证状态收尾的小单元，验完一个再开下一个，并安排交付顺序让这段工作自身能自证。"
disable-model-invocation: true
---

# 把工作排成可验证的单元（Sequence Work into Verifiable Units）

把工作排成一串小而各自以可检查状态收尾的单元，当前那个没绿就不往下走。

清扫、迁移或一批同类编辑里，每个单元都是一对括号：已知良好的状态、一次改动、跑检查、继续。即便改动是工具做的，每个单元的那道检查也照样跑。

按能证明工作的顺序交付：先失败的测试，再修复；先减法，再重塑；先基线，再实验。每个 commit 都能独立落地。
