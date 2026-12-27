# Day 10：Git 历史排查、REST API 鉴权与 lg2 工具边界

## 1. 今日踩坑与核心收获

### 1.1 Google AI Studio 新版 AQ. Key 鉴权
- **现象**：使用 `?key=...` URL 参数调用 `generativelanguage.googleapis.com` 返回 `HTTP 400 API_KEY_INVALID`。
- **根因**：AI Studio 新创建的密钥为 `AQ.` 前缀，需通过请求头 `x-goog-api-key: <KEY>` 鉴权。
- **解法**：
  - 在 GitHub Actions（`weekly-report.yml`）中改用 `x-goog-api-key` 请求头。
  - 调用前先通过 `ListModels` 动态过滤支持 `generateContent` 的文本模型（排除 `tts`、`image`、`audio`、`embedding` 等），再回退到 `gemini-2.5-flash` / `gemini-2.0-flash`。
  - 遇到 `HTTP 401` 时，优先核对仓库 **Settings -> Secrets and variables -> Actions -> GEMINI_API_KEY** 是否误存了旧 Key 或多余空格/换行。

### 1.2 a-shell 中 curl 调试技巧
- 多行粘贴命令容易在移动端被换行拆断，导致 `command not found` 或 `curl: (3) URL rejected`。
- 排查 API 时优先使用单行命令：
  `curl -sS -m 15 -w "\nHTTP:%{http_code}\n" -H "x-goog-api-key: 你的Key" "https://generativelanguage.googleapis.com/v1beta/models"`

### 1.3 lg2 边界与协作分工
- `a-shell` 内置的是精简版 `lg2`，没有原生 `git` 命令，也不支持 `show` 等部分子命令。
- 实用分工：
  - **本地 a-shell**：`lg2 log --oneline -n 15` 查历史、`lg2 status` 看状态、日常编辑与提交笔记。
  - **GitHub 网页 / Actions**：点开提交哈希看 Diff、做回滚（`revert`）、打 Tag、处理 PR 合并与冲突。

## 2. Git 历史清理与排错速查

### 2.1 revert vs reset
| 维度 | `git revert <hash>` | `git reset --soft / --mixed / --hard <hash>` |
| :--- | :--- | :--- |
| **做法** | 新增一笔提交抵消旧改动 | 移动分支指针 |
| **历史记录** | 完整保留（安全） | 改写/丢弃后续提交 |
| **已推送到 main** | **首选** | 慎用（通常需要强推） |

### 2.2 stash 与 rebase 冲突
- **临时暂存**：改到一半要拉代码或切分支，先 `git stash push -m "wip"` -> `git pull --rebase` -> `git stash pop`。
- **常见冲突报错**：
  - `CONFLICT (content)`：手动清理冲突标记后 `git add` 并 `--continue`。
  - `tip of your current branch is behind`：远端有新提交（如 Actions 自动更新），先 `git pull --rebase origin main` 再推。

## 3. 下一步计划
- 补全并核对 `notes/day10.md` 内容，确保与仓库索引和侧边栏同步。
- 确认 `reports/weekly-2026-W52.md` 的复盘已完整保留，并在 `weekly-report.yml` 中启用防覆盖判断。
<!-- pr template test -->
