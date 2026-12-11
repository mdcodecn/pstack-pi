### Opening a PR

其他每个 playbook 结尾都会调它。

从 trunk 开一个 git worktree 干活，别把无关工作混进去。Rebase 成小而可独立落地的 commit。提交前跑 **no-comments** 和 **no-prose** 过一遍这份 diff。

标题：`type(scope): subject`，有真实符号承载这次改动时就在标题里写它。正文：40 行以内的一分钟简报，按此顺序放这些 `##` 段落，空的删掉：`## Why`、`## What changed`、`## Scope`（只写评审者不写就会追问的被否方案）、`## Blast Radius`、`## Verification`。

用基分支把后续项叠成栈。PR 一律开成可评审状态，本轮有专门的 PR 工具就用它并传 `draft: false`；没有就用 `gh pr create`（不加 `--draft`），或 Origin 的 CLI 能解析仓库时用 `origin pr create --status open`。开 PR 不等于开始盯 PR。
