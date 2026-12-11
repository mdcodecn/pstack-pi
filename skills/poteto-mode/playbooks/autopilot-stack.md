### Autopilot-stack（同上一栈但不合并）

跑 Autopilot-full，但不合并。

1. **用「停在已验证」顶替第 5 步。** 每个 PR 在当前 head 上验证通过且 CI 绿就停，把 PR 交给操作者。交接之后，没有操作者放行，谁都不许再推送。每一轮唤醒的提示词都点名这个文件，好让每一轮都看到「不许合并」这条规则。
2. **只有当一个 PR 建立在另一个 PR 之上时才叠栈。** 这是对第 3 步唯一的例外。按 `playbooks/opening-a-pr.md`，把它的基分支设成那个 PR 的分支而不是 trunk。顶替第 2 步的 rebase 到 trunk：每个 PR rebase 到父 PR 的分支，栈底那个 rebase 到 trunk。下层 PR 出现新 head 时，把它上面的 PR 重新叠一遍；`git patch-id` 在重叠后不变的 PR 保留它的判定。

**回复：** 列出每个 PR 及其判定，替掉「落了什么」。
