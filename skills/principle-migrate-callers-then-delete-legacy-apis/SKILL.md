---
name: principle-migrate-callers-then-delete-legacy-apis
description: "引入新的内部 API 而旧调用方还在时使用。一批迁完调用方并删掉旧 API，不要保留兼容层。"
disable-model-invocation: true
---

# 先迁调用方，再删旧 API（Migrate Callers Then Delete Legacy APIs）

- 把测试更新成断言新契约，删掉只为旧实现细节护航的测试

**什么时候适用：**

- 没有外部使用者依赖向后兼容
- 项目能承受一次协同的破坏性改动
- 新 API 属于一次简化或重构行动
