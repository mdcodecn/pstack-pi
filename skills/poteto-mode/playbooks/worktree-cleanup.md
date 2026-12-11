### Worktree and simulator cleanup（worktree 与磁盘回收）

1. 快照并审计。记一次 `df -h /`，然后跑 `scripts/worktree-audit.sh [-b <pr-base-ref>] [repo-path]`（**build-the-lever**）。不传 `-b` 时它拿 `origin/HEAD` 判 `MERGED`，PR 指向别的分支时传 `-b origin/<branch>`。它的路径全部来自 `git worktree list`，绝不手敲，因为手敲的 `myrepo-worktrees/x` 会漏掉住在 `.pi/worktrees/myrepo/x` 之类目录里的那一个（**encode-lessons-in-structure**）。它按体积、年龄、合并状态、未提交改动、PR 状态、最近一次动过它的会话给每个 worktree 分类，并建议一个归桶。会话扫描慢，放后台跑。
2. 分桶只是建议，不是许可。被钉住的和仍在用的会话才是真证据（**prove-it-works**）。这份名单从用户或侧栏拿，逐个候选交叉核对。这个脚本曾经把用户钉住的 worktree 标成 `safe`，所以以钉住名单为准。
3. 删除前先核实用途。每一条 `verify-recent-chat`，或任何你拿不准的，扇出子代理去读对应的会话记录，报告这个会话是钉住的还是进行中的、动过哪些 worktree（**guard-the-context-window**，会话记录量大）。一个钉住的会话会通过后台子代理在兄弟目录里开出 arena 和复现用的 worktree，那些即便从没出现在侧栏里也是在使用中。按 poteto-mode 的「子代理」一节选档位。
4. 遇到不可逆的丢失就暂停。`wip:N` 表示 N 个已跟踪的未提交编辑，先展示 diff 拿决定，因为删掉一个干净的 worktree 能从分支恢复，未提交的工作恢复不了。`scratch:N` 是未跟踪的一次性文件，可以扔，但要列出文件名。按「自治」一节，干净、已合并、不在使用的直接清。`wip` 和在使用的暂停。
5. 清理已确认的那一份。逐个路径 `git worktree remove --force <path>`。目录因为被忽略的构建产物还留着，就 `rm -rf`，再 `git worktree prune`。分支引用还在，不会丢提交。用 `df -h /` 和重新列一遍确认。
6. 模拟器和其他可回收项。模拟器通常是下一个最大的收益。`xcrun simctl --set testing delete all`（XCTestDevices 的克隆）、`xcrun simctl delete unavailable`，以及 `xcrun simctl runtime list` 后 `runtime delete <id>` 删旧运行时。还不够时：Xcode 的 `DerivedData` 和 `iOS DeviceSupport`、编辑器与 agent 的状态缓存目录（例如 `~/Library/Application Support/<编辑器>` 里的 `*.backup` 和 `snapshots/roots/<root>`，其中 `<root>` 按你打开为工作区的文件夹命名，这里会膨胀得很厉害）、包缓存（pnpm、uv、brew、yarn）。只清用户没说保留的缓存。会话记录属于历史，不在自动清理之列。

这是唯一一个会删用户状态、且没有代码评审来兜住失手的 playbook，所以上面这些闸门就是评审。

**回复：** 前后两次 `df -h /` 和回收了多少、清掉了哪些 worktree、每个被留下的东西一行原因（被哪个会话在用，还是有未提交工作）。
