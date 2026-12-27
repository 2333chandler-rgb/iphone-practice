# Day 10：Git 历史排查、REST API 鉴权与 `lg2` 工具边界

## 1. 今日踩坑与核心收获

### 1.1 Google AI Studio 新版 `AQ.` Key 鉴权
- **现象**：使用 `?key=...` URL 参数调用 `generativelanguage.googleapis.com` 返回 `HTTP 400 API_KEY_INVALID`。
- **根因**：AI Studio 新创建的密钥为 `AQ.` 前缀，需通过请求头 `x-goog-api-key: <KEY>` 鉴权。
- **解法**：
  - 在 GitHub Actions（`weekly-report.yml`）中改用 `x-goog-api-key` 请求头。
  - 调用前先通过 `ListModels` 动态过滤支持 `generateContent` 的文本模型（排除 `tts`、`image`、`audio`、`embedding` 等），再回退到 `gemini-2.5-flash` / `gemini-2.0-flash`。
  - 遇到 `HTTP 401` 时，优先核对仓库 **Settings → Secrets and variables → Actions → `GEMINI_API_KEY`** 是否误存了旧 Key 或多余空格/换行。

### 1.2 `a-shell` 中 `curl` 调试技巧
- 多行粘贴命令容易在移动端被换行拆断，导致 `command not found` 或 `curl: (3) URL rejected`。
- 排查 API 时优先使用**单行命令**：
  ```sh
  curl -sS -m 15 -w "\nHTTP:%{http_code}\n" -H "x-goog-api-key: 你的Key" "[https://generativelanguage.googleapis.com/v1beta/models](https://generativelanguage.googleapis.com/v1beta/models)" | head -c 500
