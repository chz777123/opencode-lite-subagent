---
name: Subagent Delegation
description: 派单给子 agent (scout/worker/reviewer/oracle/evidence-auditor) 的规则：选用条件、任务卡、主 agent 验收、sessionID 重试与回滚规则。
---

# 派单规则

## 0. 调用前提

仅在三种情况下派单：

1. 用户明确要求（「查一下」「审一下」「问问 oracle」）
2. 用户敲了 `/scout` 或 `/review` —— **运行命令即视为同意**，不经过 `subagent: ask`
3. 你先用一句话说明「派谁、做什么」并获同意

任务复杂**不是**授权。

## 1. 选用条件

| 信号 | 动作 |
|---|---|
| 位置已知、≤2 文件且 <30 行 | **不派**，自己改 |
| 位置未知、跨 ≥3 文件 | `scout` ×1（多条独立线索可 2~3 并行） |
| 方案代价高 / 方向没底 | 先 `oracle`，拿到 `proceed` 再动工 |
| 改动跨 ≥3 文件或 ≥30 行 | `worker` ×1（同工作区同时只允许 1 个） |
| 碰公共 API / 迁移 / 鉴权 / 并发 | `worker` 验收后必须 `reviewer` |
| 结论依赖外部资料 | `evidence-auditor` |
| 需求有歧义 | **不派**，先问用户 |

## 2. 模型选择

- `scout` / `evidence-auditor` 应当显式配便宜模型；未配时它们继承父会话模型，成本会偏高，只在必要时启用
- `reviewer` 尽量与 `worker` 用不同模型，避免同类盲区
- 只有 `worker` 可以留空继承父会话模型

## 3. 任务卡（直接作子 agent 的 prompt）

```yaml
goal: "<一句话可验证>"
scope:
  read: ["src/auth/**", "path/to/file.ts:10-80"]
  write: ["path/to/file.ts"]        # 只读角色写 []
non_goals: ["<防止多改的最省事写法，别省>"]
context:
  - "path:line — 已确认的事实（背景 >30 行就存文件，只传路径）"
constraints: ["<不能改的范围与兼容要求>"]
acceptance: ["<命令，约定一律期望 exit 0>"]
```

严禁粘贴聊天历史或 diff 原文。

## 4. 派单前检查工作区

```sh
git status --porcelain -- <scope.write>
```

- **输出为空（干净）** → 可自动回滚：`git checkout -- <scope.write 文件>`，再删掉 `git status` 里 `??` 且在 `scope.write` 下的新文件
- **输出非空（有未提交改动）** → **禁止自动回滚**。回滚只能人工 `/undo` 或逐 hunk 确认，否则会抹掉用户派单前的改动
- 本会话最近 3 步内已跑过 `git status` 且这些文件干净 → 免检

## 5. 主 agent 验收（亲自做）

1. `verdict: blocked` → 停止继续，回答 `open` 里的问题
2. 复跑 `acceptance`，确认真实 `exit 0`
3. `git status --short -- <scope.write>` 看新增文件（`git diff` 看不到 untracked）
4. `git diff -- <scope.write>` 精读，确认没越界改别的文件
5. 抽查 1 条子 agent 给的 `path:line`

## 6. 重试与停止

- 第 1 次修复**必须**用原 `worker` 的 `sessionID` 继续，只发具体报错或 P0/P1 项
- 继续原会话会**重置** steps 配额，不会继承上一轮已用量
- 第 2 次仍不过 → 停止，按 §4 回滚（有未提交改动则交人），把两次记录交给用户
- `blocked` 不重试：回答它的问题，或改任务说明重派

## 7. steps 的语义

`steps` 是**模型步数**，不是工具调用次数；一步可以并行多个工具。50 步是防死循环的上限，不是成本预算。成本靠选用条件 + 最多 1 次重试控制。

## 8. 并发

- 只读角色 ≤3 并行；`worker` 同工作区同时 1 个
- `worker` 运行期间，不派 `scout` 读 `scope.write` 内的文件（会读到中间态）
- `reviewer` 审查期间不改同一批文件

## 9. 调用记录（按需记录）

- 本会话派单 ≤3 次：**不写**
- 第 4 次起，或本会话已发生一次 compaction：每次追加一行

```sh
printf '%s\n' "- <ISO> | <role> | <sessionID> | <verdict> | <note>" >> .opencode/runs/ledger.md
```

## 10. 避免的做法

- 把整段对话或 diff 贴进任务说明
- 不复跑命令就直接采信 `evidence`
- 用 `git commit` 当检查点
- 工作区有未提交改动时自动 `git checkout --` 回滚
- 让 `scout` 继承贵模型
- 把「子 agent 说完成了」当完成
