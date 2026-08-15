# 自动重命名配置 / Auto-Rename

> 中文在前，English below.

---

## 中文

在 **「自动规范重命名」** 板块配置。所有网盘的原生增量事件和手动任务共用同一套 TMDB 规则。

### 基本配置

1. 打开 `启用自动规范重命名`。
2. 填 `TMDB API Key`（必填，去 TMDB 官网申请）。
3. `TMDB 语言` 默认 `zh-CN`。
4. 勾选要处理的类型：`电影`、`电视剧`（默认都勾）；需要时勾 `同时规范媒体文件名`。
5. 点 `保存重命名配置`。

> 所有密钥类字段（TMDB Key / AI Key 等）**留空表示保留已保存值**，不会清空。

### TMDB 网络（国内常用）

- `TMDB 反代地址（仅 TMDB API）`：填你的反代域名，**需带 `/3` 版本段**，如 `https://你的域名/3`。
- `TMDB 代理服务器（仅 TMDB API）`：走代理出网。注意容器内 `127.0.0.1` 指容器自身，**要填宿主机局域网 IP**。
- 也可配合 [TMDB 直连优选](TMDB-Network) 一起用。

### 监听范围

- **增量监听路径**：默认监听整个网盘根目录。如只想监听某些目录，点 `去文件浏览选择` 指定；点 `清空` 恢复监听整个根。

### 进阶选项

- `自动集号映射最小视频数`（默认 30）：目录内视频数达到该值才启用自动集号识别；少于阈值按特典 / 番外处理。**手动映射规则不受此限制**。
- `最低匹配分`（默认 0.45）、`真实媒体最小大小 MB`（默认 100）、`防抖秒数`（默认 30）。

### AI 辅助识别（可选）

折叠面板「AI 辅助识别」：开 `启用 AI 辅助识别文件名`，选 `AI 提供商`（DeepSeek / OpenAI / Google AI / 小米 MiMo），填模型、Endpoint、API Key。可再开 `启用第二 AI 同时辅助`。点 `测试 AI 连通性` 验证。

### 名称映射（内置识别不准时才用）

折叠面板「名称映射」，内置识别优先，只有认不出 / 认错时才用，模糊匹配、保存即生效：

- `① 剧名映射`：`脏名1|脏名2|… → 标准名`，多个剧用逗号隔开。
- `② 季映射`（命中即第一季）、`③ 特典映射`（命中即 S00）、`④ 集映射`（命中即第一集）。
- 各类可独立 `启用`，支持 `导出 JSON` / `导入 JSON`。

---

## English

Configure under the **"Auto Rename"** section. All drives' native incremental events and manual tasks share one TMDB ruleset.

### Basic setup

1. Turn on `Enable auto rename`.
2. Enter `TMDB API Key` (required — get one from the TMDB website).
3. `TMDB language` defaults to `zh-CN`.
4. Check the types to process: `Movies`, `TV` (both on by default); optionally `Also normalize media file names`.
5. Click `Save rename settings`.

> All secret fields (TMDB Key / AI Key, etc.) **keep the saved value when left blank** — they are not cleared.

### TMDB network (common in China)

- `TMDB reverse-proxy URL (TMDB API only)`: your reverse-proxy domain, **must include the `/3` version segment**, e.g. `https://your.domain/3`.
- `TMDB proxy server (TMDB API only)`: route via proxy. Note that `127.0.0.1` inside the container means the container itself — **use the host LAN IP**.
- Can be combined with [TMDB direct-connect optimization](TMDB-Network).

### Watch scope

- **Incremental watch paths**: defaults to the whole drive root. To watch only specific folders, click `Pick from file browser`; click `Clear` to go back to watching the whole root.

### Advanced

- `Min videos for auto episode mapping` (default 30): auto episode detection kicks in only when a folder has at least this many videos; fewer are treated as specials/extras. **Manual mapping rules are exempt.**
- `Min match score` (0.45), `Min real media size MB` (100), `Debounce seconds` (30).

### AI-assisted recognition (optional)

In the "AI assist" panel: enable `AI-assisted filename recognition`, pick a `Provider` (DeepSeek / OpenAI / Google AI / Xiaomi MiMo), enter model, endpoint, API Key. You can also enable a second AI. Click `Test AI connectivity`.

### Name mappings (only when built-in detection is off)

In the "Name mappings" panel — built-in detection takes priority, use these only when it misses; fuzzy match, effective immediately on save:

- `① Title mapping`: `dirty1|dirty2|… → standard name`, separate multiple shows with commas.
- `② Season mapping` (→ Season 1), `③ Special mapping` (→ S00), `④ Episode mapping` (→ Episode 1).
- Each toggles independently; supports `Export JSON` / `Import JSON`.