# pstack for pi

把 pstack（Lauren Tan 的 Cursor 插件，v0.15.51）里能跨宿主成立的工程工作流搬到 pi：正文改写成中文，宿主机制换成 pi 的等价物。

根目录的 `SKILL.md` 既写 SkillHub 要求的 `slug/displayName/version/summary/license`，也写 Agent Skills 要求的 `name/description`（平台会校验后两者）。pi 安装时按 `package.json` 只扫 `skills/`，这个根文件当索引用，`pi --skill ./SKILL.md` 也能直接加载。

## 结构

```
SKILL.md              # 包级索引：SkillHub 字段加 name/description，仅 /skill:pstack-pi 可用
package.json          # pi package 清单，pi.skills = ./skills
skills/               # 48 个 skill
  poteto-mode/        # 入口：不可让步项、24 条原则索引、子代理规则、22 个 playbook
    playbooks/
    references/
    scripts/          # watch-pr（盯 GitHub PR）与 worktree-audit.sh
    worker.md         # 子代理开工第一行要读的操作者规则
  principle-*/        # 24 个原则叶子
  architect/ arena/ swarm/ interrogate/ no-comments/  # 委派与评审
  unslop/ technical-writing/ no-prose/ ...            # 表达与纪律
agents/               # pi 子代理定义：poteto、poteto-quick、comment-sicko
LICENSE.md            # 上游 pstack 的 MIT 声明
```

## 源与许可

上游是 Lauren Tan（poteto）的 pstack v0.15.51，https://github.com/cursor/plugins/tree/main/pstack 。本包是它的衍生作品，沿用上游 MIT 许可，版权声明见 `LICENSE.md`。中文改写、pi 机制适配、以及删掉的那 12 个 skill 的取舍判断由本仓库作出。

## 装到 pi

从 GitHub 装（一次装完全局可用，靠仓库根 `package.json` 的 `pi.skills` 发现）：

```bash
pi install git:github.com/mdcodecn/pstack-pi
pi list            # 确认已配置
```

本地改完直接验，不用先提交：

```bash
pi install ./pstack-pi            # 本地目录当包加载
pi --skill ./pstack-pi/skills/poteto-mode    # 只试一个
```

不想用包机制，就复制到 pi 的发现目录：`~/.pi/agent/skills/`、项目的 `.pi/skills/`，以及 Agent Skills 规范的 `~/.agents/skills/` 和 `.agents/skills/`。

```bash
cp -R skills/* ~/.pi/agent/skills/
```

**子代理定义必须单独安装。** pi 的 package 只代理 extensions、skills、prompts、themes 四类资源；项目级 agent 又只在从当前目录向上找到的 `.pi/agents/` 里发现，本仓库把它们放在顶层 `agents/` 就是为了让它们能正常进版本库和发布包。不装它，任何 `subagent(agent: "poteto")` 都会直接报 `Unknown agent`：

```bash
cp "$PWD"/agents/*.md ~/.pi/agent/agents/
```

验证：在能发现它们的目录里跑 `pi --verbose`，看启动诊断有无告警，再 `/skill:poteto-mode` 试一次。改过 skill 后会话里 `/reload`。

## 谁会被 pi 自动加载

pstack 上游给每个 skill 都写了 `disable-model-invocation: true`，目的是不在宿主的 `/` 菜单里堆杂物。pi 里这个字段的含义不同：置 true 后，skill 的名字和描述就不会进入系统提示，模型根本不知道它存在。照搬会让整包 48 个 skill 全部隐身，只剩用户手动敲 `/skill:name`。

所以按下面的规则拆开，现在是 20 个可调、28 个隐藏：

- 保持隐藏：`poteto-mode`（入口，和上游一样要你主动启动）、`figure-it-out`、`show-me-your-work`、`no-prose`（都由 poteto-mode 按相对路径读取），以及 24 个 `principle-*` 叶子（同上，进提示词不划算）。
- 放开自动加载：情景类与工具类共 20 个（unslop、technical-writing、how、why、architect、arena、swarm、interrogate、no-comments、blast-radius、benchmark-checklist、tdd、teach、correct、bro、sharpen、reframe、in-your-own-words、reflect、typescript-best-practices）。它们的 description 本身就写了何时适用，不会误触发。

20 条描述合计约 4.4KB 系统提示开销。嫌大就把用得少的那几个改回 `disable-model-invocation: true`。

`typescript-best-practices` 原来靠 Cursor 的 `paths: ["**/*.ts"]` 自动附带，pi 不支持这个字段，改成开放自动加载后由 description 里的「读或写任何 .ts / .tsx 文件时使用」承担同样的路由。

## Cursor 到 pi 的机制替换

| pstack 原样 | 这里改成 |
|---|---|
| `Task` 工具 + `subagent_type: "poteto-agent"` | `subagent(agent: "poteto", agentScope: "both")`，agent 定义在仓库顶层 `agents/` |
| 一次消息里 `run_in_background: true` 扇出 | 一次 `subagent` 调用带 `tasks: [{agent, task}]` 并行 |
| Cursor cloud agent、`environment: "cloud"`、`cloud_base_branch` | 本机子代理 + 各自 git worktree（swarm 靠拆掉共享目标做隔离，不靠云端） |
| `~/.cursor/rules/pstack-models.mdc` 的角色模型表 | agent 定义文件的 `model` 字段，`provider/model:thinking` 格式，留空即继承父会话 |
| 写死的 `claude-opus-5-5-xhigh-fast` 等 slug（散在 10 个文件） | 全部删除，只在一处（agent 文件）设模型；skill 正文不出现模型名 |
| Cursor 内置 `/loop` | 阻塞式观察脚本（`bun scripts/watch-pr/watch-pr.ts` 自带轮询）、shell 轮询，或同一轮里按待办连续推进 |
| `/deslop`、`control-ui`、`control-cli`（cursor-team-kit） | 删除硬引用：提交前用 **unslop** + **no-prose** + **no-comments**；界面取证改为「用本环境可用的驱动手段，缺证据就明说」 |
| `~/.cursor/projects/*/agent-transcripts` | `~/.pi/agent/sessions/--<工作目录路径，斜杠换横线>--/*.jsonl`，可被 `--session-dir`/`sessionDir` 覆盖 |
| `AskQuestion` 工具 | 只在不可逆动作时提问；pi 侧对应 `ask_user_question` |
| Cursor 内置 `/create-skill` | 直接按 Agent Skills 规范写目录与 frontmatter，用 pi 启动诊断校验 |
| Bugbot 分诊 | 泛化成「机器人评审评论分诊」，见 `skills/poteto-mode/references/review-comment-triage.md` |
| `.cursor/skills/`、`.cursor/rules/**` | `~/.pi/agent/skills/`、`.pi/skills/`、`AGENTS.md`、`SYSTEM.md` |

## 没有搬的 12 个

按「在 pi 里跑不通就不带」处理，各自原因：

- `setup-pstack`：写 `~/.cursor/rules/pstack-models.mdc`。pi 里对应的是 agent 文件的 `model` 和 `~/.pi/agent/settings.json`，没有可自动化的表单流程，改成 README 一句话。
- `poteto-help`：整页是 Cursor 菜单、Custom Modes、插件安装说明。
- `make-bot-ui`：整个是 Cursor Automations 的封装（`api2.cursor.sh` webhook、`update_state` routine）。
- `recall`、`automate-me`：数据源是 Cursor transcript 目录结构；pi 的会话格式不同，要做成等价能力得单独设计，不属于搬运。
- `ketchup`、`ketchup-video`：依赖 `/visualize` 与宿主的通知/渲染通道；autopilot 流程里那点作用已并进 playbook，写成「给操作者补一次进度」。
- `statechart`（4.6MB，TLA+/Lean 4 工具链，钉死 Lean v4.34.1）、`create-formal-verification-skill`、`maintain-formal-verification-skill`、`create-verification-skill`、`maintain-verification-skill`：属于形式化验证这一组，依赖 mise 下载工具链和网络，与本包的主线工作流正交。需要时单独搬。
- 上游的 `agents/poteto-agent.md`、`agents/comment-sicko.md` 改写成顶层 `agents/` 下的 pi agent，需要用户复制到 `~/.pi/agent/agents/` 才生效。

## 已知遗留

- 仓库故意不设 `.gitignore`。首次跑 `bun skills/poteto-mode/scripts/watch-pr/watch-pr.ts` 会在 `skills/poteto-mode/scripts/` 下生成 `node_modules` 和 `bun.lock`，两者都不要提交（后者也是 SkillHub 拒收的类型），所以提交时用 `git add <路径>` 点名，别用 `-A`。
- `skills/poteto-mode/scripts/package.json` 的包名仍是 `@cursor-skill/poteto-mode-tools`，是内部目录的 npm 清单名，`private: true`，不影响运行。
- `scripts/watch-pr/` 里的 GitHub 侧代码仍按作者名识别 Bugbot 与自动化评论（`github.ts`），那是 GitHub 数据的过滤条件，不是宿主 API，因此保留。
- pstack 上游的几个原则叶子本身就写得极简（`principle-guard-the-context-window`、`principle-laziness-protocol`、`principle-exhaust-the-design-space` 各只有两三行），移植时按原样翻译，没有补写内容。
