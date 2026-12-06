---
name: relay
description: 接力开发：两个或三个 coding agent（Claude subagent、Codex、agy 的任意模型）按顺序轮流，每轮都是全新会话，只靠一份 TASK.md 和真实代码库交接，主会话只负责发牌、提交、验收和记账。适合长时间的优化或重构，避免一个会话钻牛角尖。触发于："用 relay 跑"、"接力"、"几个 agent 轮流做"、"换着模型做这个任务"。
---

# relay：几个 agent 轮流接力

主会话是发牌的：自己不写任务代码，只启动每一轮、提交、验收、记账、决定停不停。
每一轮的 agent 都是全新会话，不继承任何人的结论；它读 TASK.md，再看真实代码库，自己判断现在走到哪了、下一步做什么。

```
              TASK.md（人和主会话一起写，跑起来以后只有人能改目标）
                 │
  第1轮 A(新) ──读 TASK.md + 代码──> 改代码 ──┐
  第2轮 B(新) ──读 TASK.md + 代码──> 改代码 ──┼─> 每轮之后：主会话提交 → 验收 → 留下或退回 → 记事实
  第3轮 C(新) ──读 TASK.md + 代码──> 改代码 ──┘
  第4轮 A(新) ...
```

## 1. 启动前必须先问人（一次问清，用 AskUserQuestion）

1. 轮流的 agent 和顺序，2 到 3 个。可选：`claude:<模型>`（主会话用 Agent 工具派一个全新 subagent，模型是 opus、fable、sonnet、haiku 之一，可再指定 effort）、`codex`（用 ~/.codex/config.toml 里的默认模型）或 `codex:<模型>`、`agy`（Antigravity，用 ~/.gemini/antigravity-cli/settings.json 里的默认模型）或 `agy:<模型>`（模型名用 `agy models` 列出的 id，如 `gemini-4-neon-high`）。同一家不同模型也可以算两个。`codex` 和 `agy` 由脚本直接调本机命令行，不依赖别的 skill；启动前先对要用的那个各跑一次 `--help` 确认装了、能用。
2. 每轮预算：单轮最长多少分钟（到点强制结束，改了一半的代码留给验收判）。
3. 总预算：最多几轮，或最长多少小时，先到先停。
4. 验收怎么跑：命令是什么，在本机还是机器池（机器池要先和人定好机器与槽位，见 curryflow），怎样算通过、怎样算变好（数字、方向、噪声阈值）。
5. 在哪个目录、哪个分支跑。默认新建分支 `relay/<名字>`。如果这个工作区里还有别的会话在写，必须换一个单独的 worktree，否则两边会互相改文件。
6. 连着几轮没变好就停下来问人（默认 3）。

问完把答案写进 TASK.md 的「怎么跑」一节，然后和人一起写好 TASK.md 的其余部分（模板见 [TASK.template.md](TASK.template.md)），人确认后才开始第 1 轮。

TASK.md 要短：只写目标、怎么验收、硬约束、怎么跑。不写现状、不写设计、不写步骤，这些让每一轮的 agent 自己读代码去判断。如果人已经有了一份分步骤的设计，说明这是按计划推进的活，改用 rlcr，不要用 relay。

## 2. 每一轮主会话做什么

1. 确认工作树干净，记下当前提交 BASE。
2. 生成本轮提示词（见第 3 节），启动这一轮。每轮的输出目录建在仓库外（例如 scratchpad 下 `relay/<名字>/turn-NN/`）。
   - Claude：用 Agent 工具派一个全新 subagent：`subagent_type` 用 general-purpose（不许用 fork，fork 会继承主会话的上下文，就不是新会话了），`model` 和 `effort` 按人选的填，`prompt` 就是本轮提示词。Agent 工具会把它放到后台跑，返回一个 agentId，跑完时主会话会收到通知，它最后的回答由主会话写进输出目录的 `answer.md`。单轮预算到点还没收到通知，就用 TaskStop（task_id 填 agentId）把它停掉，算作超时，跟 Codex、agy 一样硬切。
   - Codex 和 agy：用脚本，到点硬切断：
     ```sh
     ~/.claude/skills/relay/turn <codex|codex:模型|agy|agy:模型> <仓库目录> <秒数> <提示词文件> <本轮输出目录>
     ```
     输出目录里有 `answer.md`（agent 最后的话）、日志和 `turn.json`。退出码 124 表示超时被切断。
3. 读 `answer.md` 和 `git diff`。不对照代码就转述 agent 的话是不行的：它说做了什么，要以 diff 为准。明显违反 TASK.md 约束或项目规矩（AGENTS.md / CLAUDE.md）的地方，记下来，不替它改。
4. 没有改动：记一行事实，进入下一轮。
5. 有改动：`git add -A && git commit -m "relay turn NN (<agent>): <一句话>"`，再跑验收。
   - 通过且按 TASK.md 的标准算变好（或 TASK.md 说只要通过即可）：留下。
   - 否则：`git branch relay/<名字>-turn-NN` 存档（不能用 `relay/<名字>/turn-NN`：当前分支 `relay/<名字>` 已经占了这个名字，git 会拒绝），再 `git reset --hard BASE` 退回，然后确认 `git rev-parse HEAD` 等于 BASE；不等就停下报给人。存档分支不删，以后能看。
6. 往 TASK.md 末尾的「已测事实」表追加一行：轮次、agent、提交、验收结果与数字、留下或退回、是否超时。只写测出来的事实，不写建议和猜测，下一轮的 agent 要自己读代码下判断。
7. 检查停止条件：总预算到了、连着 N 轮没变好、或者 agent 报告 TASK.md 与代码库对不上而且它自己处理不了，就停下来，把「已测事实」和需要人判断的事一次报告给人。

整个过程中主会话不写任务代码，不改 TASK.md 的目标和约束；只有人能改它们。人中途改了 TASK.md，从下一轮生效。

## 3. 每轮的提示词

照下面写，不要加上一轮 agent 的结论或主会话自己的看法（「已测事实」已经在 TASK.md 里）：

```text
你是一个接力开发流程中第 {N} 轮的 agent，这是一个全新会话，你不知道之前的人想过什么，也不需要知道。
工作目录：{仓库目录}，分支 {分支}。

1. 先读 TASK.md，再读真实代码和 git log，自己判断：TASK.md 说的目标、约束和代码库实际情况是否一致。不一致的地方写进最后的回答。
2. 选一件你认为最该做的事做完。做小做实，宁可一轮只做一件。
3. 遵守 TASK.md 的约束和仓库里的 AGENTS.md / CLAUDE.md。
4. 不要提交 git，不要改 TASK.md，不要跑 TASK.md 没允许的构建、测试或长任务；验收由主会话做。
5. 你有大约 {分钟} 分钟，到点会被直接切断，没写完的改动会被验收判掉，所以先保证改动是完整的。

最后用中文回答，只写这四段：
做了什么：
为什么选这件：
期望验收看到什么（哪个数字往哪边变）：
TASK.md 与代码库不一致的地方（没有就写"无"）：
```

## 4. 注意

- Claude subagent 继承主会话的权限设置。Codex 和 agy 以跳过审批的方式跑：Codex 用 workspace-write 沙箱，agy 用 --sandbox 加自动批准（agy 的放行规则匹配不了 `git status; ls` 这种连在一起的命令，只放行几条只读命令时它第一步就被拒、直接放弃，所以改用沙箱）。Codex 和 agy 在仓库里能跑命令，不构建只靠提示词约束。只在人指定的仓库里跑。
- 每轮都是新会话，会重新读代码，这是有意的：每个读者自己下判断。
- agent 的会话日志照常写进各家的目录，Claude 的会话会出现在 curryPlan 的 Agent Trace 工具里。
- 这个流程不发布、不推送、不合并到 main。跑完把分支和「已测事实」交给人决定。
