### Shipping（整栈落地）

**落地什么由你负责。每个 PR 独立验证，只从栈底开始落连续通过的那一段，然后手离开这个栈。**

1. **先确定 forge，再在每个 PR 落地前独立验证它。** 默认 GitHub CLI（`gh`）。`command -v origin` 成功且 Origin 能解析这个仓库时，所有 PR 操作走 `origin pr`。否则留在 `gh` 并记下这个回退。绝不要求 Graphite（`gt`）。每个 PR 配一个验证者，用 `poteto-quick` 子代理，像用户那样用驱动真实界面的手段跑这个改动，对父分支和 head 各跑一次，在那个 PR 上贴 `PASS`、`PASS+NOTES` 或 `FAIL`。只有没写过这份代码的代理给出的判定才算数，因为作者只会去验它当初想建的东西。CI 变绿和机器人点赞都不是判定，因为它们都不像用户那样跑这份改动。
2. **只落从栈底开始的连续通过段。** 从最底下的未合并 PR 往上走，停在第一个没有 `PASS` 或 `PASS+NOTES` 的。它自己就是封顶，它下面那些都是这一段。验证过的 PR 压在未验证的上面时要等，因为它没有下面的代码就落不了。某个 PR 的分支既不依赖也不需要那段代码时，它可以改基到 trunk 上独立落地，但需要先拿一份新判定，因为它旧的那份是在下面有代码的情况下跑的，而 trunk 没有。
3. **重新确认判定仍然对应当前代码。** 一个判定覆盖的是一个 patch，而整链 rebase 会把上面每个 PR 推到新 SHA，且不触发任何检查失败。相信旧判定之前，把判定 SHA 上的 `git patch-id` 和当前 head 比。差异只在测试、文档或 lint 配置时，只要该通道在两个 SHA 上构建出来的东西除噪声外相同，结果就仍然成立。噪声指同一 SHA 构建两次也会出现、或只是内嵌 commit SHA 的差异。每种噪声都要连着文件报出来，让读者能核对。改动本身仍要跑新检查和评审，因为旧判定没见过它。没有构建输出的通道（例如开发服务器）证明不了这一点，就重跑它；其他判定漂移过的 PR 一并重验。
4. **自底向上，一次落一个 PR。** 永远先落这一段里最底下的未合并 PR，用 `origin pr merge <pr>` 或 `gh pr merge <pr> --squash`。Origin 上这条命令会把它下面所有 PR 一起落；GitHub 上基分支还是父分支的 PR 会落进那个分支而不是 trunk。落完把 PR 读回来确认结果（`origin pr view <pr>` 或 `gh pr view <pr> --json state,mergedAt,baseRefName`），因为合并命令在只是进了合并队列时也会报成功，而设置了自动合并不等于已合并。真正落地的 PR 读出来应该是 merged 且基分支为 trunk，不是它的父分支。只在判定覆盖当前 head 的 PR 上开 `--auto`（Origin 的 merge-when-ready 或 GitHub 的 auto-merge），因为它落的是当时就绪的那个 head。一个 PR 落地后，把基分支指向它的那个 PR 重新指向 trunk（`origin pr edit <pr> --base <trunk>` 或 `gh pr edit <pr> --base <trunk>`），把 patch 移到合并结果上，用 `--force-with-lease` 推。判定覆盖的是 patch 不是 commit，所以第 3 步的 patch-id 规则决定判定是否存活。它的检查通过且判定存活后就落。
5. **落地期间不要碰这个栈。** 第 4 步对下一个 PR 的移动是唯一允许的分支或基分支改动，因为一次合并落的是那一刻它的分支和基分支里有的东西，不管有没有判定。GitHub 上用 `bun scripts/watch-pr/watch-pr.ts --queued-stack` 盯这一轮，它会自己按间隔轮询，直到在封顶 PR 上报 `COMPLETE`。用 `--stack-prs` 传这一轮自底向上的 PR 编号，每次重启观察脚本都传同一份列表。Origin 上每次 `origin pr checks <pr> --watch` 返回后，用 `origin pr view <pr> --checks` 重读当前 PR，直到封顶读为 merged。父分支合并后基分支移到 trunk 是预期行为，不是需要修的损坏。合并卡住时，先搞清原因再改任何东西。
6. **停在封顶。** 想延长这一段需要新判定，也就是一次全新的第 1 步。

**回复：** 这一段通过验证的连续范围和封顶，每个 PR 的判定与出具者，落了什么以及你怎么确认的，下一个缺口需要什么。
