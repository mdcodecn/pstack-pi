### Authoring or modifying a skill（写或改 skill）

**这个 skill 的声音归你负责。**

1. 直接按 Agent Skills 规范写：一个目录放 `SKILL.md`，附带文件放 `references/`、`scripts/`、`playbooks/`。frontmatter 只需要 `name`、`description`，只该被显式调用就再加 `disable-model-invocation: true`。`name` 用 `[a-z0-9-]`，和目录名保持一致。
2. 验证这个 skill：frontmatter 有 `name` 和 `description`；正文引用的文件存在；跨 skill 的链接能解析。然后让 pi 发现它（放在已配置的 skill 目录里，或 `pi --skill <path>`），看启动诊断有没有告警，再用 `/skill:<name>` 确认能加载。会话中改过就 `/reload`。
3. 内容是结构性的就补测试用例，主观的就跳过。
4. 跑 **Opening a PR**。

拿不准就删。只保留会改变某个决策的文字。让它直接做那件事，不解释理由。只在规则没有例子就看不懂时才解释。语气和范围匹配。指向结构性事实源（类型、README、配置），见 **encode-lessons-in-structure**。委派其他 skill 时给路径，不复述它们的内容。反复撞上却没被任何 skill 记录下来的流程 → 提议新建一个 skill。

**回复：** 这个 skill 的概述、关键设计决定、验证说明。
